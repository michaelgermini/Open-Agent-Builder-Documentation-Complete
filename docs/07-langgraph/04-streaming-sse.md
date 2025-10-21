# Chapitre 4 : Streaming et Server-Sent Events (SSE)

> Recevez les résultats en temps réel pendant l'exécution.

## 🌊 Streaming avec LangGraph

```typescript
// convex/workflows/stream-execute.ts
export const streamExecuteWorkflow = mutation({
  args: {
    workflowId: v.id('workflows'),
    input: v.any()
  },
  handler: async (ctx, args) => {
    const workflow = await ctx.db.get(args.workflowId);
    const graph = convertWorkflowToLangGraph(workflow.nodes, workflow.edges);
    const app = graph.compile();
    
    // Stream l'exécution
    for await (const event of app.stream({ input: args.input })) {
      // Publier l'événement
      await ctx.db.insert('executionEvents', {
        workflowId: args.workflowId,
        type: event.type,
        nodeId: event.nodeId,
        data: event.data,
        timestamp: Date.now()
      });
    }
  }
});
```

## 📡 SSE avec Next.js Route Handler

```typescript
// app/api/workflows/[id]/execute/route.ts
import { NextRequest } from 'next/server';

export async function GET(
  req: NextRequest,
  { params }: { params: { id: string } }
) {
  const encoder = new TextEncoder();
  
  const stream = new ReadableStream({
    async start(controller) {
      try {
        // Se connecter à Convex
        const convex = new ConvexHttpClient(process.env.NEXT_PUBLIC_CONVEX_URL!);
        
        // Lancer l'exécution
        const executionId = await convex.mutation(
          api.workflows.executeWorkflow,
          { workflowId: params.id as Id<'workflows'>, input: {} }
        );
        
        // Écouter les événements
        const unsub = convex.onUpdate(
          api.executions.get,
          { executionId },
          (execution) => {
            // Envoyer chaque log
            execution.logs.forEach(log => {
              const data = `data: ${JSON.stringify(log)}\n\n`;
              controller.enqueue(encoder.encode(data));
            });
            
            // Terminer si completed ou failed
            if (execution.status === 'completed' || execution.status === 'failed') {
              controller.close();
              unsub();
            }
          }
        );
        
      } catch (error) {
        controller.error(error);
      }
    }
  });
  
  return new Response(stream, {
    headers: {
      'Content-Type': 'text/event-stream',
      'Cache-Control': 'no-cache',
      'Connection': 'keep-alive'
    }
  });
}
```

## 🎨 Client SSE React

```typescript
// hooks/use-workflow-stream.ts
import { useEffect, useState } from 'react';

export function useWorkflowStream(workflowId: string) {
  const [logs, setLogs] = useState<Log[]>([]);
  const [status, setStatus] = useState<'idle' | 'running' | 'completed' | 'failed'>('idle');
  
  useEffect(() => {
    const eventSource = new EventSource(`/api/workflows/${workflowId}/execute`);
    
    eventSource.onmessage = (event) => {
      const log = JSON.parse(event.data);
      setLogs(prev => [...prev, log]);
      
      if (log.message.includes('completed')) {
        setStatus('completed');
        eventSource.close();
      }
    };
    
    eventSource.onerror = () => {
      setStatus('failed');
      eventSource.close();
    };
    
    setStatus('running');
    
    return () => eventSource.close();
  }, [workflowId]);
  
  return { logs, status };
}

// Utilisation
export function WorkflowStreamViewer({ workflowId }: Props) {
  const { logs, status } = useWorkflowStream(workflowId);
  
  return (
    <div className="space-y-2">
      <StatusBadge status={status} />
      
      <div className="space-y-1">
        {logs.map((log, i) => (
          <div key={i} className="text-sm">
            [{new Date(log.timestamp).toLocaleTimeString()}] {log.message}
          </div>
        ))}
      </div>
    </div>
  );
}
```

## 🎭 Animation visuelle pendant l'exécution

```typescript
// components/workflow/animated-execution.tsx
export function AnimatedExecution({ executionId }: Props) {
  const execution = useQuery(api.executions.get, { executionId });
  const [activeNodeId, setActiveNodeId] = useState<string | null>(null);
  
  useEffect(() => {
    if (!execution?.logs.length) return;
    
    // Dernier node actif
    const lastLog = execution.logs[execution.logs.length - 1];
    setActiveNodeId(lastLog.nodeId);
  }, [execution?.logs]);
  
  return (
    <ReactFlow
      nodes={nodes.map(node => ({
        ...node,
        className: cn(
          node.id === activeNodeId && 'ring-4 ring-blue-500 animate-pulse'
        )
      }))}
      edges={edges}
    />
  );
}
```

## 🔑 Points clés

1. ✅ **Streaming** avec LangGraph
2. ✅ **SSE** pour temps réel
3. ✅ **Animation** visuelle des nodes actifs
4. ✅ **Logs** en direct

## ➡️ Prochaine étape

**[Chapitre 5 : Human-in-the-loop avec User Approval →](05-human-in-loop.md)**

---

<div align="center">

**[← Chapitre précédent](03-execute-workflow.md)** | **[Sommaire](README.md)** | **[Suivant →](05-human-in-loop.md)**

</div>

