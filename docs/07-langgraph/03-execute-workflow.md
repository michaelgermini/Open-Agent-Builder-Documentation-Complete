# Chapitre 3 : Exécuter un workflow avec LangGraph

> Lancez l'exécution d'un workflow et suivez sa progression.

## 🚀 Mutation Convex d'exécution

```typescript
// convex/workflows/execute.ts
import { mutation } from '../_generated/server';
import { v } from 'convex/values';
import { convertWorkflowToLangGraph } from '../lib/convert-to-langgraph';

export const executeWorkflow = mutation({
  args: {
    workflowId: v.id('workflows'),
    input: v.any()
  },
  handler: async (ctx, args) => {
    // 1. Récupérer le workflow
    const workflow = await ctx.db.get(args.workflowId);
    if (!workflow) throw new Error('Workflow not found');
    
    // 2. Créer l'exécution
    const executionId = await ctx.db.insert('executions', {
      workflowId: args.workflowId,
      status: 'running',
      startedAt: Date.now(),
      input: args.input,
      logs: []
    });
    
    try {
      // 3. Convertir en LangGraph
      const graph = convertWorkflowToLangGraph(workflow.nodes, workflow.edges);
      const app = graph.compile();
      
      // 4. Exécuter
      const result = await app.invoke({
        input: args.input,
        results: {},
        executionId,
        ctx  // Passer le contexte Convex
      });
      
      // 5. Mettre à jour l'exécution
      await ctx.db.patch(executionId, {
        status: 'completed',
        completedAt: Date.now(),
        output: result.results
      });
      
      return { executionId, result };
      
    } catch (error) {
      // Gérer l'erreur
      await ctx.db.patch(executionId, {
        status: 'failed',
        completedAt: Date.now(),
        error: error.message
      });
      
      throw error;
    }
  }
});
```

## 📊 Schema des exécutions

```typescript
// convex/schema.ts
export const executions = defineTable({
  workflowId: v.id('workflows'),
  status: v.union(
    v.literal('running'),
    v.literal('completed'),
    v.literal('failed'),
    v.literal('paused')
  ),
  input: v.any(),
  output: v.optional(v.any()),
  error: v.optional(v.string()),
  startedAt: v.number(),
  completedAt: v.optional(v.number()),
  logs: v.array(v.object({
    nodeId: v.string(),
    timestamp: v.number(),
    level: v.union(v.literal('info'), v.literal('error')),
    message: v.string(),
    data: v.optional(v.any())
  }))
})
  .index('by_workflow', ['workflowId'])
  .index('by_status', ['status']);
```

## 🎨 UI d'exécution

```typescript
// components/workflow/run-workflow-button.tsx
export function RunWorkflowButton({ workflowId }: Props) {
  const execute = useMutation(api.workflows.executeWorkflow);
  const [isRunning, setIsRunning] = useState(false);
  const [executionId, setExecutionId] = useState<Id<'executions'> | null>(null);
  
  const handleRun = async () => {
    setIsRunning(true);
    try {
      const result = await execute({
        workflowId,
        input: { /* input from form */ }
      });
      
      setExecutionId(result.executionId);
      toast.success('Workflow started!');
    } catch (error) {
      toast.error(`Execution failed: ${error.message}`);
    } finally {
      setIsRunning(false);
    }
  };
  
  return (
    <>
      <Button onClick={handleRun} disabled={isRunning}>
        {isRunning ? (
          <>
            <Loader2 className="w-4 h-4 mr-2 animate-spin" />
            Running...
          </>
        ) : (
          <>
            <Play className="w-4 h-4 mr-2" />
            Run Workflow
          </>
        )}
      </Button>
      
      {executionId && (
        <ExecutionMonitor executionId={executionId} />
      )}
    </>
  );
}
```

## 📡 Suivre la progression en temps réel

```typescript
// components/workflow/execution-monitor.tsx
export function ExecutionMonitor({ executionId }: Props) {
  const execution = useQuery(api.executions.get, { executionId });
  
  if (!execution) return <div>Loading...</div>;
  
  return (
    <Card className="mt-4">
      <CardHeader>
        <CardTitle className="flex items-center gap-2">
          Execution Status:
          <StatusBadge status={execution.status} />
        </CardTitle>
      </CardHeader>
      
      <CardContent>
        {/* Timeline des logs */}
        <div className="space-y-2">
          {execution.logs.map((log, i) => (
            <div key={i} className="flex items-start gap-2 text-sm">
              <span className="text-gray-500">
                {new Date(log.timestamp).toLocaleTimeString()}
              </span>
              <span className={cn(
                log.level === 'error' ? 'text-red-600' : 'text-gray-700'
              )}>
                {log.message}
              </span>
            </div>
          ))}
        </div>
        
        {/* Résultat final */}
        {execution.status === 'completed' && (
          <div className="mt-4 p-4 bg-green-50 rounded">
            <h4 className="font-semibold mb-2">Output:</h4>
            <pre className="text-sm">
              {JSON.stringify(execution.output, null, 2)}
            </pre>
          </div>
        )}
        
        {/* Erreur */}
        {execution.status === 'failed' && (
          <div className="mt-4 p-4 bg-red-50 rounded text-red-900">
            <h4 className="font-semibold mb-2">Error:</h4>
            <p>{execution.error}</p>
          </div>
        )}
      </CardContent>
    </Card>
  );
}
```

## 📝 Logger pendant l'exécution

```typescript
// convex/lib/logger.ts
export async function logExecution(
  ctx: MutationCtx,
  executionId: Id<'executions'>,
  log: {
    nodeId: string;
    level: 'info' | 'error';
    message: string;
    data?: any;
  }
) {
  const execution = await ctx.db.get(executionId);
  if (!execution) return;
  
  await ctx.db.patch(executionId, {
    logs: [
      ...execution.logs,
      {
        ...log,
        timestamp: Date.now()
      }
    ]
  });
}

// Utilisation dans les nodes
async function executeAgentNode(node, state) {
  await logExecution(state.ctx, state.executionId, {
    nodeId: node.id,
    level: 'info',
    message: `Starting agent node: ${node.data.label}`
  });
  
  try {
    const result = await callLLM(node.data.config);
    
    await logExecution(state.ctx, state.executionId, {
      nodeId: node.id,
      level: 'info',
      message: `Agent completed successfully`,
      data: { tokens: result.usage.totalTokens }
    });
    
    return { ...state, results: { ...state.results, [node.id]: result } };
  } catch (error) {
    await logExecution(state.ctx, state.executionId, {
      nodeId: node.id,
      level: 'error',
      message: error.message
    });
    throw error;
  }
}
```

## 🔑 Points clés

1. ✅ **executeWorkflow** mutation pour lancer
2. ✅ **Execution tracking** dans Convex
3. ✅ **Logs en temps réel** pendant l'exécution
4. ✅ **UI de monitoring** pour suivre

## ➡️ Prochaine étape

**[Chapitre 4 : Streaming et SSE →](04-streaming-sse.md)**

---

<div align="center">

**[← Chapitre précédent](02-mapping-reactflow-langgraph.md)** | **[Sommaire](README.md)** | **[Suivant →](04-streaming-sse.md)**

</div>

