# Chapitre 8 : User Approval Node

> Implémentez human-in-the-loop pour valider des actions critiques.

## 🎯 Rôle

Le **User Approval Node** **pause le workflow** en attente d'une validation humaine :
- 👤 Valider des actions critiques
- ✅ Approuver ou rejeter
- 📝 Ajouter des commentaires
- 🔒 Sécurité pour actions sensibles

## 🏗️ Structure

```typescript
{
  id: "approval-xyz",
  type: "user_approval",
  position: { x: 800, y: 400 },
  data: {
    label: "Approve Purchase",
    config: {
      message: "Approve this purchase?",
      details: "{{input.summary}}",
      approvers: ["user-123", "user-456"],  // User IDs autorisés
      timeout: 86400000,  // 24h
      requiredApprovals: 1,  // Nombre d'approbations requises
      notifyVia: ["email", "slack"]
    }
  }
}
```

## 🎨 Apparence

```
┌────────────────────────┐
│   USER APPROVAL        │  ← Rose
│        👤              │
│                        │
│  Waiting for approval  │
│  Approver: John Doe    │
│  Timeout: 24h          │
│                        │
└────────────────────────┘
```

## 🔄 Exécution

```typescript
async function executeUserApprovalNode(
  node: UserApprovalNode,
  input: any,
  context: ExecutionContext
): Promise<NodeExecutionResult> {
  
  const config = node.data.config;
  
  // 1. Créer une demande d'approbation
  const approvalRequest = await ctx.db.insert("approval_requests", {
    workflowExecutionId: context.executionId,
    nodeId: node.id,
    message: resolveTemplate(config.message, { input, context }),
    details: resolveTemplate(config.details, { input, context }),
    approvers: config.approvers,
    requiredApprovals: config.requiredApprovals,
    status: "pending",
    createdAt: Date.now(),
    expiresAt: Date.now() + config.timeout
  });
  
  // 2. Notifier les approvers
  await notifyApprovers(config.approvers, approvalRequest, config.notifyVia);
  
  // 3. PAUSE l'exécution du workflow
  return {
    success: true,
    status: "waiting_approval",
    approvalRequestId: approvalRequest._id,
    // L'exécution reprendra quand approuvé/rejeté
  };
}
```

### Reprise après approbation

```typescript
// API endpoint pour approuver
POST /api/approvals/{approvalId}/approve
{
  "userId": "user-123",
  "comment": "Looks good",
  "approved": true
}

// Handler
async function handleApproval(approvalId, decision) {
  const approval = await getApproval(approvalId);
  
  // Mettre à jour l'approbation
  await updateApproval(approvalId, {
    status: decision.approved ? "approved" : "rejected",
    approvedBy: decision.userId,
    comment: decision.comment,
    approvedAt: Date.now()
  });
  
  // Reprendre le workflow
  if (decision.approved) {
    await resumeWorkflowExecution(approval.workflowExecutionId, {
      output: {
        ...previousOutput,
        approved: true,
        approvedBy: decision.userId,
        comment: decision.comment
      }
    });
  } else {
    // Arrêter le workflow
    await cancelWorkflowExecution(approval.workflowExecutionId, {
      reason: "Rejected by user",
      rejectedBy: decision.userId
    });
  }
}
```

## 📧 Notifications

### Email

```html
Subject: Approval Required - Workflow Execution

Hi John,

A workflow requires your approval:

Message: Approve this purchase?
Details: Product: iPhone 15, Price: $999

[Approve] [Reject]

Expires in 24 hours.
```

### Slack

```
🔔 Approval Required

Workflow: Product Purchase
Message: Approve this purchase?
Details: iPhone 15 - $999

✅ Approve | ❌ Reject

Timeout: 24h
```

## 🎨 Interface utilisateur

### Dashboard d'approbations

```
┌────────────────────────────────────────┐
│  Pending Approvals (3)                 │
├────────────────────────────────────────┤
│                                        │
│  📋 Purchase Approval                  │
│  Workflow: Product Scraper             │
│  Details: iPhone 15 - $999             │
│  Requested: 2h ago                     │
│  Expires: 22h                          │
│  [✅ Approve] [❌ Reject]              │
│                                        │
│  ─────────────────────────────────     │
│                                        │
│  📋 Data Export Approval               │
│  Workflow: Export Users                │
│  Details: Export 10,000 users          │
│  Requested: 5h ago                     │
│  [✅ Approve] [❌ Reject]              │
└────────────────────────────────────────┘
```

## 📊 Exemple de workflow

```
[Start]
  ↓
[Scrape Product]
  ↓
[Agent: Analyze]
  ↓
[If: Price > $500?]
  ├─ OUI → [User Approval: Expensive Purchase]
  │          ↓
  │        [Approved?]
  │          ├─ OUI → [Purchase]
  │          └─ NON → [Cancel]
  │
  └─ NON → [Purchase]
  ↓
[End]
```

## ⏱️ Gestion du timeout

```typescript
// Vérifier les timeouts régulièrement (cron job)
async function checkApprovalTimeouts() {
  const expiredApprovals = await ctx.db
    .query("approval_requests")
    .filter(q => 
      q.eq(q.field("status"), "pending") &&
      q.lt(q.field("expiresAt"), Date.now())
    )
    .collect();
  
  for (const approval of expiredApprovals) {
    // Marquer comme expiré
    await updateApproval(approval._id, {
      status: "expired"
    });
    
    // Arrêter le workflow
    await cancelWorkflowExecution(approval.workflowExecutionId, {
      reason: "Approval timeout"
    });
    
    // Notifier
    await notifyTimeout(approval);
  }
}
```

## 🔐 Sécurité

### Vérifier les permissions

```typescript
async function canApprove(userId: string, approvalId: string): Promise<boolean> {
  const approval = await getApproval(approvalId);
  
  // Vérifier si l'utilisateur est dans la liste des approvers
  if (!approval.approvers.includes(userId)) {
    return false;
  }
  
  // Vérifier si pas déjà approuvé
  if (approval.status !== "pending") {
    return false;
  }
  
  return true;
}
```

## 🔑 Points clés

1. ✅ **Pause** le workflow en attente de validation
2. ✅ **Notifie** les approvers (email/Slack)
3. ✅ **Timeout** configurable (défaut 24h)
4. ✅ **Reprise automatique** après approbation
5. ✅ **Sécurisé** : seuls les approvers autorisés
6. ✅ Idéal pour : achats, exports, actions critiques

## ➡️ Prochaine étape

**[Chapitre 9 : End Node →](09-end-node.md)**

---

<div align="center">

**[← Chapitre précédent](07-while-loop-node.md)** | **[Sommaire](README.md)** | **[Suivant →](09-end-node.md)**

</div>

