# Chapitre 5 : Human-in-the-loop avec User Approval

> Intégrez la validation humaine dans vos workflows automatisés.

## ⏸️ Node User Approval

### Configuration

```typescript
{
  id: 'approval1',
  type: 'user_approval',
  data: {
    label: 'Approve Action',
    message: 'Please review and approve this action',
    timeout: 3600000  // 1 heure en ms
  }
}
```

### Exécution avec interrupt

```typescript
// convex/lib/execute-user-approval-node.ts
import { interrupt } from '@langchain/langgraph';

export async function executeUserApprovalNode(
  node: Node,
  state: WorkflowState
) {
  const { executionId, ctx } = state;
  
  // 1. Mettre l'exécution en pause
  await ctx.db.patch(executionId, {
    status: 'paused',
    pendingApproval: {
      nodeId: node.id,
      message: node.data.message,
      data: state.results,
      requestedAt: Date.now()
    }
  });
  
  // 2. Interrompre le workflow
  await interrupt({
    type: 'user_approval',
    nodeId: node.id,
    message: node.data.message,
    timeout: node.data.timeout
  });
  
  // 3. Attendre l'approbation (reprise)
  const execution = await ctx.db.get(executionId);
  if (!execution.approval?.approved) {
    throw new Error('Action rejected by user');
  }
  
  // 4. Continuer
  return {
    ...state,
    results: {
      ...state.results,
      [node.id]: {
        approved: true,
        approvedBy: execution.approval.userId,
        approvedAt: execution.approval.timestamp
      }
    }
  };
}
```

## ✅ UI d'approbation

```typescript
// components/executions/approval-panel.tsx
export function ApprovalPanel({ executionId }: Props) {
  const execution = useQuery(api.executions.get, { executionId });
  const approve = useMutation(api.executions.approve);
  const reject = useMutation(api.executions.reject);
  
  if (execution?.status !== 'paused') return null;
  
  const approval = execution.pendingApproval!;
  
  return (
    <Card className="border-orange-500">
      <CardHeader>
        <CardTitle className="flex items-center gap-2">
          <AlertCircle className="w-5 h-5 text-orange-500" />
          Approval Required
        </CardTitle>
      </CardHeader>
      
      <CardContent>
        <p className="mb-4">{approval.message}</p>
        
        {/* Afficher les données à approuver */}
        <details className="mb-4">
          <summary className="cursor-pointer font-semibold">
            View Data
          </summary>
          <pre className="mt-2 p-4 bg-gray-50 rounded overflow-auto">
            {JSON.stringify(approval.data, null, 2)}
          </pre>
        </details>
        
        <div className="flex gap-2">
          <Button
            onClick={async () => {
              await approve({ executionId });
              toast.success('Action approved');
            }}
            className="flex-1"
          >
            <CheckCircle className="w-4 h-4 mr-2" />
            Approve
          </Button>
          
          <Button
            onClick={async () => {
              await reject({ executionId });
              toast.error('Action rejected');
            }}
            variant="destructive"
            className="flex-1"
          >
            <XCircle className="w-4 h-4 mr-2" />
            Reject
          </Button>
        </div>
      </CardContent>
    </Card>
  );
}
```

## 🔄 Mutations d'approbation

```typescript
// convex/executions/approval.ts
export const approve = mutation({
  args: { executionId: v.id('executions') },
  handler: async (ctx, args) => {
    const execution = await ctx.db.get(args.executionId);
    if (!execution || execution.status !== 'paused') {
      throw new Error('Execution not pending approval');
    }
    
    // Enregistrer l'approbation
    await ctx.db.patch(args.executionId, {
      status: 'running',
      approval: {
        approved: true,
        userId: await ctx.auth.getUserIdentity().then(u => u?.subject),
        timestamp: Date.now()
      },
      pendingApproval: undefined
    });
    
    // Reprendre l'exécution (via scheduled function)
    await ctx.scheduler.runAfter(0, internal.workflows.resumeExecution, {
      executionId: args.executionId
    });
  }
});

export const reject = mutation({
  args: { executionId: v.id('executions') },
  handler: async (ctx, args) => {
    await ctx.db.patch(args.executionId, {
      status: 'failed',
      error: 'Action rejected by user',
      approval: {
        approved: false,
        userId: await ctx.auth.getUserIdentity().then(u => u?.subject),
        timestamp: Date.now()
      },
      pendingApproval: undefined
    });
  }
});
```

## ⏰ Timeout automatique

```typescript
// convex/workflows/check-approval-timeout.ts
export const checkApprovalTimeout = internalMutation({
  handler: async (ctx) => {
    const pausedExecutions = await ctx.db
      .query('executions')
      .filter(q => q.eq(q.field('status'), 'paused'))
      .collect();
    
    const now = Date.now();
    
    for (const execution of pausedExecutions) {
      const approval = execution.pendingApproval;
      if (!approval) continue;
      
      const elapsed = now - approval.requestedAt;
      const timeout = execution.nodes.find(n => n.id === approval.nodeId)?.data.timeout || 3600000;
      
      if (elapsed > timeout) {
        // Timeout dépassé
        await ctx.db.patch(execution._id, {
          status: 'failed',
          error: 'Approval timeout exceeded'
        });
      }
    }
  }
});

// Cron job (toutes les minutes)
// convex.json
{
  "functions": {
    "checkApprovalTimeout": {
      "schedule": "* * * * *"
    }
  }
}
```

## 🔔 Notifications

```typescript
// Notifier l'utilisateur quand une approbation est requise
export async function notifyApprovalRequired(
  userId: string,
  executionId: Id<'executions'>,
  message: string
) {
  // Email
  await sendEmail({
    to: userId,
    subject: 'Approval Required',
    body: `Please approve: ${message}`
  });
  
  // Webhook
  await fetch(process.env.SLACK_WEBHOOK_URL!, {
    method: 'POST',
    body: JSON.stringify({
      text: `@${userId} Approval required: ${message}`,
      link: `https://app.example.com/executions/${executionId}`
    })
  });
}
```

## 🔑 Points clés

1. ✅ **interrupt()** pour pauser l'exécution
2. ✅ **UI d'approbation** avec détails
3. ✅ **Approve/Reject** mutations
4. ✅ **Timeout** automatique
5. ✅ **Notifications** multi-canal

## ➡️ Prochaine étape

**[Chapitre 6 : Gestion des erreurs et retry →](06-errors-retry.md)**

---

<div align="center">

**[← Chapitre précédent](04-streaming-sse.md)** | **[Sommaire](README.md)** | **[Suivant →](06-errors-retry.md)**

</div>

