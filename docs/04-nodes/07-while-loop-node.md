# Chapitre 7 : While Loop Node

> Créez des boucles itératives pour répéter des actions.

## 🎯 Rôle

Le **While Loop Node** permet de **répéter** des actions :
- 🔄 Itérer sur des éléments
- ♻️ Retry jusqu'au succès
- 📊 Traiter des lots de données
- 🔁 Polling d'une API

## 🏗️ Structure

```typescript
{
  id: "while-loop-xyz",
  type: "while_loop",
  position: { x: 700, y: 350 },
  data: {
    label: "Retry Until Success",
    config: {
      condition: "iteration < maxRetries && !success",
      maxIterations: 10,  // IMPORTANT: Limite de sécurité
      timeout: 300000,    // 5 min max
      delay?: number      // Délai entre itérations (ms)
    }
  }
}
```

## 🎨 Apparence

```
        ┌─────────────┐
        │ WHILE LOOP  │  ← Cyan
    ┌──→│  Max: 10x   │──┐
    │   └─────────────┘  │
    │         ↓          │
    │     [Action]       │
    │         ↓          │
    └─── Continue? ─────┘
            ↓
          EXIT
```

## 🔄 Exécution

```typescript
async function executeWhileLoopNode(
  node: WhileLoopNode,
  input: any,
  context: ExecutionContext
): Promise<NodeExecutionResult> {
  
  const config = node.data.config;
  const results = [];
  let iteration = 0;
  let loopContext = { ...input, iteration };
  
  while (iteration < config.maxIterations) {
    // Évaluer la condition
    const shouldContinue = evaluateCondition(
      config.condition,
      loopContext
    );
    
    if (!shouldContinue) break;
    
    // Exécuter les nodes dans la boucle
    const result = await executeLoopBody(node, loopContext, context);
    results.push(result);
    
    // Mettre à jour le contexte
    iteration++;
    loopContext = {
      ...result.output,
      iteration,
      previousResults: results
    };
    
    // Délai optionnel
    if (config.delay && iteration < config.maxIterations) {
      await delay(config.delay);
    }
  }
  
  return {
    success: true,
    output: {
      results,
      iterations: iteration,
      completed: iteration < config.maxIterations
    }
  };
}
```

## 📝 Exemples

### 1. Retry avec backoff

```typescript
{
  type: "while_loop",
  data: {
    config: {
      condition: "!success && iteration < 5",
      maxIterations: 5,
      delay: "Math.pow(2, iteration) * 1000"  // Exponential backoff
    }
  }
}

// Workflow:
[While Loop]
  ↓
[Try Scrape]
  ↓
[Check: success?]
  ├─ OUI → Exit loop
  └─ NON → Continue (wait 2^n seconds)
```

### 2. Traiter un tableau

```typescript
{
  condition: "index < items.length",
  maxIterations: 100
}

// Dans Transform node avant la boucle:
return {
  items: input.products,
  index: 0,
  processed: []
};

// Dans la boucle:
const currentItem = items[index];
// Process currentItem...
return {
  ...input,
  index: index + 1,
  processed: [...processed, result]
};
```

### 3. Polling d'API

```typescript
{
  condition: "status !== 'completed' && iteration < 60",
  maxIterations: 60,
  delay: 5000  // Check toutes les 5 secondes
}

// Workflow:
[While Loop]
  ↓
[Check Job Status via API]
  ↓
[status === 'completed'?]
  ├─ OUI → Exit
  └─ NON → Wait 5s, continue
```

## ⚠️ Sécurité

### Limite obligatoire

```typescript
// ✅ BON - Limite explicite
maxIterations: 100

// ❌ DANGEREUX - Pas de limite
maxIterations: Infinity  // Interdit !
```

### Timeout global

```typescript
// Timeout automatique après 5 min
const startTime = Date.now();

while (shouldContinue && iteration < maxIterations) {
  if (Date.now() - startTime > config.timeout) {
    throw new Error('While loop timeout');
  }
  // ...
}
```

## 🔑 Points clés

1. ✅ Boucle **while** avec condition
2. ✅ **maxIterations** obligatoire (sécurité)
3. ✅ **Delay** optionnel entre itérations
4. ✅ **Timeout** global de 5 min
5. ✅ Contexte de boucle avec `iteration` et `previousResults`

## ➡️ Prochaine étape

**[Chapitre 8 : User Approval Node →](08-user-approval-node.md)**

---

<div align="center">

**[← Chapitre précédent](06-if-else-node.md)** | **[Sommaire](README.md)** | **[Suivant →](08-user-approval-node.md)**

</div>

