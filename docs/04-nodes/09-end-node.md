# Chapitre 9 : End Node

> Le point de sortie du workflow - finalisation et sauvegarde des résultats.

## 🎯 Rôle de l'End Node

Le **End Node** marque la **fin de l'exécution** du workflow :
- ✅ Finaliser l'exécution
- 💾 Sauvegarder les résultats
- 📊 Logger les métriques
- 🔔 Notifier la completion

## 🏗️ Structure

```typescript
{
  id: "end-node-1",
  type: "end",
  position: { x: 900, y: 450 },
  data: {
    label: "End",
    config: {
      // Optionnel : Sauvegarder le résultat
      saveResult: boolean,
      
      // Optionnel : Notifications
      notifyOnComplete: boolean,
      notificationChannels: ["email", "webhook"],
      
      // Optionnel : Nettoyage
      cleanup: boolean
    }
  }
}
```

## 🎨 Apparence visuelle

```
┌────────────────────┐
│                    │
│        END         │  ← Rouge/Vert selon succès
│         ✓          │  ← Checkmark
│                    │
└────────────────────┘
     (Pas d'output)
```

### Style CSS

```tsx
const EndNode = ({ data }: NodeProps) => {
  return (
    <div className={cn(
      "px-6 py-4 rounded-lg shadow-lg",
      "bg-green-500 text-white",  // Vert si succès
      "border-2 border-green-600",
      "min-w-[150px]"
    )}>
      <div className="flex items-center gap-2">
        <CheckCircle className="w-5 h-5" />
        <span className="font-semibold">{data.label}</span>
      </div>
      
      {/* Input handle uniquement */}
      <Handle
        type="target"
        position={Position.Left}
        className="w-3 h-3 bg-green-700"
      />
    </div>
  );
};
```

## 🔄 Exécution

```typescript
async function executeEndNode(
  node: EndNode,
  input: any,
  context: ExecutionContext
): Promise<NodeExecutionResult> {
  
  const config = node.data.config;
  const endTime = Date.now();
  const duration = endTime - context.startTime;
  
  // 1. Préparer le résultat final
  const finalResult = {
    success: true,
    output: input,
    executionId: context.executionId,
    workflowId: context.workflowId,
    startTime: context.startTime,
    endTime,
    duration,
    nodesExecuted: context.executedNodes.length
  };
  
  // 2. Sauvegarder le résultat
  if (config.saveResult !== false) {
    await ctx.db.patch(context.executionId, {
      status: "completed",
      result: finalResult,
      completedAt: endTime,
      duration
    });
  }
  
  // 3. Logger les métriques
  console.log('[End Node] Workflow completed', {
    executionId: context.executionId,
    duration: `${duration}ms`,
    nodesExecuted: context.executedNodes.length
  });
  
  // 4. Notifications
  if (config.notifyOnComplete) {
    await sendCompletionNotifications(
      context,
      finalResult,
      config.notificationChannels
    );
  }
  
  // 5. Nettoyage optionnel
  if (config.cleanup) {
    await cleanupTemporaryData(context);
  }
  
  return finalResult;
}
```

## 📊 Métriques collectées

```typescript
// Métriques automatiques à la fin
{
  executionId: "exec-abc123",
  workflowId: "workflow-xyz",
  status: "completed",
  
  // Timing
  startTime: 1705847234567,
  endTime: 1705847244567,
  duration: 10000,  // ms
  
  // Nodes
  nodesExecuted: [
    { id: "start-1", duration: 1 },
    { id: "scrape-2", duration: 2345 },
    { id: "agent-3", duration: 6789 },
    { id: "end-4", duration: 1 }
  ],
  
  // Résultat
  result: { ... },
  
  // Coûts (si applicable)
  costs: {
    firecrawl: { credits: 1, cost: 0 },
    claude: { tokens: 1500, cost: 0.0225 },
    total: 0.0225
  }
}
```

## 🔔 Notifications de complétion

### Email

```html
Subject: Workflow Completed - Product Scraper

Hi User,

Your workflow "Product Scraper" has completed successfully.

Execution ID: exec-abc123
Duration: 10 seconds
Nodes Executed: 4

Results:
- Product: iPhone 15
- Price: $999
- Sentiment: Positive

[View Details]
```

### Webhook

```json
POST https://your-app.com/webhooks/workflow-complete
{
  "event": "workflow.completed",
  "executionId": "exec-abc123",
  "workflowId": "workflow-xyz",
  "status": "completed",
  "duration": 10000,
  "result": { ... },
  "timestamp": 1705847244567
}
```

## 🔗 Règles de connection

### Validation

```typescript
function validateEndNodeConnection(edge: Edge): boolean {
  const { source, target } = edge;
  
  // ✅ End peut UNIQUEMENT recevoir des inputs
  if (source === endNode.id) {
    return false; // ❌ End ne peut pas avoir d'output
  }
  
  // ✅ End doit être le dernier node
  return true;
}
```

### Workflows valides

```
✅ VALIDE:
[Start] → [Process] → [End]

✅ VALIDE (multiple paths):
[Start] → [If/Else]
           ├─ TRUE  → [Action A] → [End]
           └─ FALSE → [Action B] → [End]

❌ INVALIDE:
[Start] → [End] → [Something]
                  ↑ End ne peut pas avoir d'output

⚠️ ATTENTION (multiple End nodes):
[Start] → [If/Else]
           ├─ TRUE  → [End A]  ← OK mais déconseillé
           └─ FALSE → [End B]  ← Mieux: 1 seul End
```

## 🧹 Nettoyage (cleanup)

```typescript
async function cleanupTemporaryData(context: ExecutionContext) {
  // 1. Supprimer les fichiers temporaires
  await deleteTemporaryFiles(context.executionId);
  
  // 2. Nettoyer le cache
  await clearCache(context.executionId);
  
  // 3. Libérer les ressources
  await releaseResources(context);
  
  console.log('[End Node] Cleanup completed');
}
```

## 📊 Dashboard Convex

```
Execution Details:
┌────────────────────────────────────────┐
│ Execution ID: exec-abc123              │
│ Status: ✓ Completed                   │
│ Duration: 10.0s                        │
│                                        │
│ Timeline:                              │
│  0.0s  ✓ Start                        │
│  0.1s  ✓ Scrape (2.3s)                │
│  2.4s  ✓ Agent (6.8s)                 │
│  9.2s  ✓ Transform (0.8s)             │
│ 10.0s  ✓ End                          │
│                                        │
│ Result:                                │
│  { product: "iPhone 15", ... }         │
│                                        │
│ Cost: $0.02                            │
└────────────────────────────────────────┘
```

## 🎓 Best practices

### 1. Un End Node par branche principale

```typescript
// ✅ BON
[Start] → [If/Else]
           ├─ TRUE  → [Action] ──┐
           └─ FALSE → [Other]  ──┤
                                 ↓
                               [End]

// ⚠️ Acceptable mais moins clean
[Start] → [If/Else]
           ├─ TRUE  → [End A]
           └─ FALSE → [End B]
```

### 2. Sauvegarder les résultats importants

```typescript
data: {
  config: {
    saveResult: true,  // Important pour historique
    notifyOnComplete: true  // Notifier l'utilisateur
  }
}
```

### 3. Logger les métriques

```typescript
// Logs automatiques:
console.log('[End Node]', {
  executionId,
  duration,
  nodesExecuted,
  success: true
});
```

## 🔑 Points clés à retenir

1. ✅ L'End Node **finalise** l'exécution
2. ✅ **Sauvegarde** automatique des résultats
3. ✅ **Logger** métriques et timing
4. ✅ **Notifications** optionnelles
5. ✅ **Ne peut pas avoir d'output** (dernier node)
6. ✅ **Cleanup** optionnel des ressources temporaires

## ➡️ Prochaine étape

Maintenant que vous connaissez tous les types de nodes, découvrez comment ils sont **représentés dans Convex**.

**[Chapitre 10 : Représentation dans Convex →](10-convex-representation.md)**

---

<div align="center">

**[← Chapitre précédent](08-user-approval-node.md)** | **[Sommaire](README.md)** | **[Suivant →](10-convex-representation.md)**

</div>

