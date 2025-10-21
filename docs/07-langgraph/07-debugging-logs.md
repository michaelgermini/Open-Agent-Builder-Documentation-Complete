# Chapitre 7 : Debugging et logs détaillés

> Outils et techniques pour débugger vos workflows.

## 📝 Niveaux de logs

```typescript
type LogLevel = 'debug' | 'info' | 'warn' | 'error';

interface ExecutionLog {
  nodeId: string;
  level: LogLevel;
  message: string;
  data?: any;
  timestamp: number;
  duration?: number;
}
```

## 🎯 Logger détaillé

```typescript
// convex/lib/logger.ts
export class WorkflowLogger {
  constructor(
    private ctx: MutationCtx,
    private executionId: Id<'executions'>
  ) {}
  
  async debug(nodeId: string, message: string, data?: any) {
    await this.log('debug', nodeId, message, data);
  }
  
  async info(nodeId: string, message: string, data?: any) {
    await this.log('info', nodeId, message, data);
  }
  
  async warn(nodeId: string, message: string, data?: any) {
    await this.log('warn', nodeId, message, data);
  }
  
  async error(nodeId: string, message: string, data?: any) {
    await this.log('error', nodeId, message, data);
  }
  
  private async log(
    level: LogLevel,
    nodeId: string,
    message: string,
    data?: any
  ) {
    const execution = await this.ctx.db.get(this.executionId);
    if (!execution) return;
    
    await this.ctx.db.patch(this.executionId, {
      logs: [
        ...execution.logs,
        {
          nodeId,
          level,
          message,
          data,
          timestamp: Date.now()
        }
      ]
    });
  }
}

// Utilisation
async function executeAgentNode(node, state) {
  const logger = new WorkflowLogger(state.ctx, state.executionId);
  
  await logger.info(node.id, 'Starting agent execution');
  await logger.debug(node.id, 'Agent config', node.data.config);
  
  const startTime = Date.now();
  const result = await callLLM(node.data.config);
  const duration = Date.now() - startTime;
  
  await logger.info(node.id, `Agent completed in ${duration}ms`, {
    tokens: result.usage.totalTokens
  });
  
  return { ...state, results: { ...state.results, [node.id]: result } };
}
```

## 🔍 Logs UI avec filtres

```typescript
// components/executions/logs-viewer.tsx
export function LogsViewer({ executionId }: Props) {
  const execution = useQuery(api.executions.get, { executionId });
  const [levelFilter, setLevelFilter] = useState<LogLevel | 'all'>('all');
  const [nodeFilter, setNodeFilter] = useState<string>('all');
  
  const filteredLogs = execution?.logs.filter(log => {
    const levelMatch = levelFilter === 'all' || log.level === levelFilter;
    const nodeMatch = nodeFilter === 'all' || log.nodeId === nodeFilter;
    return levelMatch && nodeMatch;
  });
  
  const nodes = Array.from(new Set(execution?.logs.map(l => l.nodeId)));
  
  return (
    <Card>
      <CardHeader>
        <CardTitle>Execution Logs</CardTitle>
        
        {/* Filtres */}
        <div className="flex gap-2 mt-2">
          <Select value={levelFilter} onValueChange={setLevelFilter}>
            <SelectItem value="all">All Levels</SelectItem>
            <SelectItem value="debug">Debug</SelectItem>
            <SelectItem value="info">Info</SelectItem>
            <SelectItem value="warn">Warning</SelectItem>
            <SelectItem value="error">Error</SelectItem>
          </Select>
          
          <Select value={nodeFilter} onValueChange={setNodeFilter}>
            <SelectItem value="all">All Nodes</SelectItem>
            {nodes.map(nodeId => (
              <SelectItem key={nodeId} value={nodeId}>{nodeId}</SelectItem>
            ))}
          </Select>
        </div>
      </CardHeader>
      
      <CardContent>
        <div className="space-y-1 font-mono text-sm">
          {filteredLogs?.map((log, i) => (
            <LogLine key={i} log={log} />
          ))}
        </div>
      </CardContent>
    </Card>
  );
}

function LogLine({ log }: { log: ExecutionLog }) {
  const levelColors = {
    debug: 'text-gray-500',
    info: 'text-blue-600',
    warn: 'text-orange-600',
    error: 'text-red-600'
  };
  
  return (
    <div className="flex items-start gap-2 hover:bg-gray-50 p-1 rounded">
      <span className="text-gray-400 text-xs">
        {new Date(log.timestamp).toLocaleTimeString()}
      </span>
      
      <Badge variant="outline" className="text-xs">
        {log.nodeId}
      </Badge>
      
      <span className={cn('uppercase text-xs font-semibold', levelColors[log.level])}>
        [{log.level}]
      </span>
      
      <span className="flex-1">{log.message}</span>
      
      {log.data && (
        <details className="text-xs">
          <summary className="cursor-pointer">Data</summary>
          <pre className="mt-1 p-2 bg-gray-100 rounded">
            {JSON.stringify(log.data, null, 2)}
          </pre>
        </details>
      )}
    </div>
  );
}
```

## 🔍 Debug mode

```typescript
// Activer le debug mode
export const executeWorkflow = mutation({
  args: {
    workflowId: v.id('workflows'),
    input: v.any(),
    debug: v.optional(v.boolean())
  },
  handler: async (ctx, args) => {
    const debug = args.debug ?? false;
    
    // Logger plus de détails en debug mode
    if (debug) {
      await logger.debug('system', 'Debug mode enabled');
      await logger.debug('system', 'Input', args.input);
    }
    
    // ...
  }
});
```

## 📊 Performance profiling

```typescript
// convex/lib/profiler.ts
export class PerformanceProfiler {
  private timings: Map<string, number> = new Map();
  
  start(label: string) {
    this.timings.set(label, Date.now());
  }
  
  end(label: string): number {
    const startTime = this.timings.get(label);
    if (!startTime) throw new Error(`No timing for ${label}`);
    
    const duration = Date.now() - startTime;
    this.timings.delete(label);
    return duration;
  }
  
  async logTiming(
    logger: WorkflowLogger,
    nodeId: string,
    label: string
  ) {
    const duration = this.end(label);
    await logger.info(nodeId, `${label}: ${duration}ms`);
    return duration;
  }
}

// Utilisation
const profiler = new PerformanceProfiler();

profiler.start('agent-call');
const result = await callLLM(config);
await profiler.logTiming(logger, node.id, 'agent-call');
```

## 🔑 Points clés

1. ✅ **Niveaux de logs** : debug, info, warn, error
2. ✅ **UI** avec filtres
3. ✅ **Debug mode** pour plus de détails
4. ✅ **Performance profiling** pour optimiser

## ➡️ Prochaine étape

**[Chapitre 8 : Optimisations et performances →](08-optimizations.md)**

---

<div align="center">

**[← Chapitre précédent](06-errors-retry.md)** | **[Sommaire](README.md)** | **[Suivant →](08-optimizations.md)**

</div>

