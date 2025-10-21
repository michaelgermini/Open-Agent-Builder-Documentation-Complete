# Chapitre 6 : Gestion des erreurs et retry automatique

> Rendez vos workflows robustes face aux erreurs.

## 🚨 Stratégies de gestion d'erreur

### 1. Par node

```typescript
{
  id: 'agent1',
  type: 'agent',
  data: {
    config: { model: 'claude' },
    onError: 'retry',  // 'retry' | 'continue' | 'stop'
    retryConfig: {
      maxRetries: 3,
      backoff: 'exponential',
      delay: 1000
    }
  }
}
```

### 2. Retry avec backoff exponentiel

```typescript
// convex/lib/retry.ts
export async function executeWithRetry<T>(
  fn: () => Promise<T>,
  config: RetryConfig
): Promise<T> {
  const { maxRetries = 3, backoff = 'exponential', delay = 1000 } = config;
  
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error) {
      // Dernière tentative
      if (attempt === maxRetries) throw error;
      
      // Calculer le délai
      const waitTime = backoff === 'exponential'
        ? delay * Math.pow(2, attempt - 1)
        : delay;
      
      console.log(`Retry ${attempt}/${maxRetries} after ${waitTime}ms`);
      
      await new Promise(resolve => setTimeout(resolve, waitTime));
    }
  }
  
  throw new Error('Max retries exceeded');
}

// Utilisation
async function executeAgentNode(node, state) {
  if (node.data.onError === 'retry') {
    return await executeWithRetry(
      () => callLLM(node.data.config),
      node.data.retryConfig
    );
  } else {
    return await callLLM(node.data.config);
  }
}
```

## 🔀 Fallback branches

```typescript
// Node avec fallback
{
  id: 'agent1',
  type: 'agent',
  data: {
    config: { model: 'claude-3-5-sonnet' },
    fallback: {
      enabled: true,
      fallbackNodeId: 'agent-fallback'
    }
  }
}

// Node fallback (modèle moins cher)
{
  id: 'agent-fallback',
  type: 'agent',
  data: {
    config: { model: 'claude-3-haiku' }
  }
}

// Edge conditionnel
graph.addConditionalEdge(
  'agent1',
  (state) => {
    return state.errors?.agent1 ? 'fallback' : 'success';
  },
  {
    success: 'next-node',
    fallback: 'agent-fallback'
  }
);
```

## 🛡️ Try/Catch global

```typescript
// convex/lib/execute-node.ts
export async function executeNode(
  ctx: MutationCtx,
  node: Node,
  state: WorkflowState
): Promise<WorkflowState> {
  const { executionId } = state;
  
  try {
    // Logger début
    await logExecution(ctx, executionId, {
      nodeId: node.id,
      level: 'info',
      message: `Starting node: ${node.data.label}`
    });
    
    // Exécuter
    const newState = await executeNodeByType(node, state);
    
    // Logger succès
    await logExecution(ctx, executionId, {
      nodeId: node.id,
      level: 'info',
      message: `Node completed successfully`
    });
    
    return newState;
    
  } catch (error) {
    // Logger erreur
    await logExecution(ctx, executionId, {
      nodeId: node.id,
      level: 'error',
      message: error.message
    });
    
    // Gérer selon la stratégie
    switch (node.data.onError) {
      case 'retry':
        // Retry déjà géré dans executeWithRetry
        throw error;
      
      case 'continue':
        // Continuer avec erreur dans l'état
        return {
          ...state,
          errors: {
            ...state.errors,
            [node.id]: error.message
          }
        };
      
      case 'stop':
      default:
        // Arrêter l'exécution
        throw error;
    }
  }
}
```

## 📊 Error tracking

```typescript
// convex/schema.ts
export const errors = defineTable({
  executionId: v.id('executions'),
  nodeId: v.string(),
  error: v.string(),
  stack: v.optional(v.string()),
  timestamp: v.number(),
  retryAttempt: v.optional(v.number())
})
  .index('by_execution', ['executionId'])
  .index('by_node', ['nodeId']);

// Logger les erreurs
export async function logError(
  ctx: MutationCtx,
  data: {
    executionId: Id<'executions'>;
    nodeId: string;
    error: Error;
    retryAttempt?: number;
  }
) {
  await ctx.db.insert('errors', {
    ...data,
    error: data.error.message,
    stack: data.error.stack,
    timestamp: Date.now()
  });
}
```

## 🎨 UI d'erreur

```typescript
// components/executions/error-details.tsx
export function ErrorDetails({ executionId }: Props) {
  const errors = useQuery(api.errors.listByExecution, { executionId });
  
  if (!errors?.length) return null;
  
  return (
    <Card className="border-red-500">
      <CardHeader>
        <CardTitle className="flex items-center gap-2 text-red-600">
          <AlertCircle className="w-5 h-5" />
          Errors ({errors.length})
        </CardTitle>
      </CardHeader>
      
      <CardContent>
        <Accordion type="single" collapsible>
          {errors.map((error, i) => (
            <AccordionItem key={i} value={`error-${i}`}>
              <AccordionTrigger>
                <div className="flex items-center gap-2">
                  <span className="font-mono text-sm">{error.nodeId}</span>
                  <span className="text-gray-600">-</span>
                  <span className="text-sm">{error.error}</span>
                </div>
              </AccordionTrigger>
              
              <AccordionContent>
                <div className="space-y-2">
                  <div className="text-sm text-gray-600">
                    {new Date(error.timestamp).toLocaleString()}
                  </div>
                  
                  {error.retryAttempt && (
                    <Badge variant="outline">
                      Retry attempt: {error.retryAttempt}
                    </Badge>
                  )}
                  
                  {error.stack && (
                    <pre className="p-4 bg-gray-50 rounded text-xs overflow-auto">
                      {error.stack}
                    </pre>
                  )}
                </div>
              </AccordionContent>
            </AccordionItem>
          ))}
        </Accordion>
      </CardContent>
    </Card>
  );
}
```

## 🔑 Points clés

1. ✅ **Retry** avec backoff exponentiel
2. ✅ **Fallback** vers nodes alternatifs
3. ✅ **Stratégies** : retry, continue, stop
4. ✅ **Error tracking** centralisé
5. ✅ **UI** pour afficher les erreurs

## ➡️ Prochaine étape

**[Chapitre 7 : Debugging et logs →](07-debugging-logs.md)**

---

<div align="center">

**[← Chapitre précédent](05-human-in-loop.md)** | **[Sommaire](README.md)** | **[Suivant →](07-debugging-logs.md)**

</div>

