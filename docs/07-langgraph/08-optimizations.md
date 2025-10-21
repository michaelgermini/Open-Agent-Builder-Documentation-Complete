# Chapitre 8 : Optimisations et performances

> Rendez vos workflows plus rapides et efficaces.

## ⚡ Exécution parallèle de nodes

```typescript
// Détecter les nodes qui peuvent s'exécuter en parallèle
function getParallelizableNodes(nodes: Node[], edges: Edge[]): Node[][] {
  const batches: Node[][] = [];
  const visited = new Set<string>();
  
  // Nodes sans dépendances = batch 0
  const noDeps = nodes.filter(node =>
    !edges.some(e => e.target === node.id)
  );
  
  batches.push(noDeps);
  noDeps.forEach(n => visited.add(n.id));
  
  // Itérer jusqu'à avoir traité tous les nodes
  while (visited.size < nodes.length) {
    const nextBatch = nodes.filter(node => {
      if (visited.has(node.id)) return false;
      
      // Toutes les dépendances sont visitées ?
      const deps = edges.filter(e => e.target === node.id);
      return deps.every(d => visited.has(d.source));
    });
    
    if (nextBatch.length === 0) break;  // Cycle détecté
    
    batches.push(nextBatch);
    nextBatch.forEach(n => visited.add(n.id));
  }
  
  return batches;
}

// Exécution par batch
export async function executeWorkflowParallel(
  ctx: MutationCtx,
  workflow: Workflow,
  input: any
) {
  const batches = getParallelizableNodes(workflow.nodes, workflow.edges);
  let state: WorkflowState = { input, results: {} };
  
  for (const batch of batches) {
    // Exécuter tous les nodes du batch en parallèle
    const results = await Promise.all(
      batch.map(node => executeNode(ctx, node, state))
    );
    
    // Merger les résultats
    state = results.reduce((acc, result) => ({
      ...acc,
      results: { ...acc.results, ...result.results }
    }), state);
  }
  
  return state;
}
```

## 🎯 Caching des résultats

```typescript
// convex/schema.ts
export const nodeCache = defineTable({
  nodeId: v.string(),
  inputHash: v.string(),  // Hash des inputs
  result: v.any(),
  timestamp: v.number(),
  expiresAt: v.number()
})
  .index('by_node_and_hash', ['nodeId', 'inputHash']);

// Utilisation du cache
async function executeNodeWithCache(
  ctx: MutationCtx,
  node: Node,
  state: WorkflowState
) {
  // 1. Générer hash des inputs
  const inputHash = hashObject({
    type: node.type,
    config: node.data.config,
    input: state.input
  });
  
  // 2. Chercher dans le cache
  const cached = await ctx.db
    .query('nodeCache')
    .withIndex('by_node_and_hash', q =>
      q.eq('nodeId', node.id).eq('inputHash', inputHash)
    )
    .first();
  
  if (cached && cached.expiresAt > Date.now()) {
    console.log(`Cache hit for node ${node.id}`);
    return {
      ...state,
      results: { ...state.results, [node.id]: cached.result }
    };
  }
  
  // 3. Exécuter et mettre en cache
  const result = await executeNode(ctx, node, state);
  
  await ctx.db.insert('nodeCache', {
    nodeId: node.id,
    inputHash,
    result: result.results[node.id],
    timestamp: Date.now(),
    expiresAt: Date.now() + 3600000  // 1 heure
  });
  
  return result;
}
```

## 🔄 Connection pooling pour APIs

```typescript
// lib/api-pool.ts
class APIConnectionPool {
  private pools = new Map<string, Queue>();
  
  async execute<T>(
    apiName: string,
    maxConcurrent: number,
    fn: () => Promise<T>
  ): Promise<T> {
    if (!this.pools.has(apiName)) {
      this.pools.set(apiName, new PQueue({ concurrency: maxConcurrent }));
    }
    
    const pool = this.pools.get(apiName)!;
    return pool.add(fn);
  }
}

const apiPool = new APIConnectionPool();

// Utilisation
async function callLLM(config: AgentConfig) {
  // Max 5 appels simultanés à Claude
  return apiPool.execute('claude', 5, async () => {
    return await anthropic.messages.create(config);
  });
}
```

## 📦 Lazy loading des nodes

```typescript
// Ne charger que les nodes nécessaires
export async function executeWorkflowLazy(
  ctx: QueryCtx,
  workflowId: Id<'workflows'>,
  input: any
) {
  const workflow = await ctx.db.get(workflowId);
  
  // Ne charger que les nodes qui seront exécutés
  const executionPath = await predictExecutionPath(
    workflow.nodes,
    workflow.edges,
    input
  );
  
  const requiredNodes = workflow.nodes.filter(n =>
    executionPath.includes(n.id)
  );
  
  // Exécuter seulement ces nodes
  return executeNodes(ctx, requiredNodes, workflow.edges, input);
}
```

## 📊 Metrics et monitoring

```typescript
// convex/schema.ts
export const metrics = defineTable({
  workflowId: v.id('workflows'),
  executionId: v.id('executions'),
  nodeId: v.string(),
  metric: v.string(),
  value: v.number(),
  timestamp: v.number()
})
  .index('by_workflow', ['workflowId'])
  .index('by_node', ['nodeId']);

// Logger des metrics
async function logMetric(
  ctx: MutationCtx,
  data: {
    workflowId: Id<'workflows'>;
    executionId: Id<'executions'>;
    nodeId: string;
    metric: string;
    value: number;
  }
) {
  await ctx.db.insert('metrics', {
    ...data,
    timestamp: Date.now()
  });
}

// Utilisation
await logMetric(ctx, {
  workflowId,
  executionId,
  nodeId: node.id,
  metric: 'execution_time_ms',
  value: duration
});

await logMetric(ctx, {
  workflowId,
  executionId,
  nodeId: node.id,
  metric: 'llm_tokens',
  value: result.usage.totalTokens
});
```

## 🎨 Dashboard de performances

```typescript
// components/analytics/performance-dashboard.tsx
export function PerformanceDashboard({ workflowId }: Props) {
  const metrics = useQuery(api.metrics.getByWorkflow, { workflowId });
  
  // Agréger les métriques
  const avgExecutionTime = metrics
    ?.filter(m => m.metric === 'execution_time_ms')
    .reduce((sum, m) => sum + m.value, 0) / metrics.length;
  
  const totalTokens = metrics
    ?.filter(m => m.metric === 'llm_tokens')
    .reduce((sum, m) => sum + m.value, 0);
  
  return (
    <div className="grid grid-cols-3 gap-4">
      <StatCard
        title="Avg Execution Time"
        value={`${avgExecutionTime?.toFixed(0)}ms`}
        icon={Clock}
      />
      
      <StatCard
        title="Total Tokens"
        value={totalTokens?.toLocaleString()}
        icon={Zap}
      />
      
      <StatCard
        title="Cache Hit Rate"
        value={`${calculateCacheHitRate(metrics)}%`}
        icon={Database}
      />
    </div>
  );
}
```

## 🔑 Points clés

1. ✅ **Exécution parallèle** pour nodes indépendants
2. ✅ **Caching** pour éviter recalculs
3. ✅ **Connection pooling** pour limiter concurrence
4. ✅ **Metrics** pour monitorer performances
5. ✅ **Dashboard** pour visualiser

## 🎉 Félicitations !

Vous maîtrisez maintenant LangGraph et l'exécution des workflows !

**[→ Partie 8 : Tutoriels pratiques](../08-tutoriels/README.md)**

---

<div align="center">

**[← Chapitre précédent](07-debugging-logs.md)** | **[Sommaire](README.md)**

**🎊 Vous avez terminé la Partie 7 ! 🎊**

</div>

