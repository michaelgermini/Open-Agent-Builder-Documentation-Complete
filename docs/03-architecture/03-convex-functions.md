# Chapitre 3 : Fonctions Convex

> Organisation des queries et mutations.

## 📂 Structure

```
convex/
├── workflows/
│   ├── list.ts          # Query: lister les workflows
│   ├── get.ts           # Query: obtenir un workflow
│   ├── create.ts        # Mutation: créer
│   ├── update.ts        # Mutation: mettre à jour
│   ├── delete.ts        # Mutation: supprimer
│   └── execute.ts       # Mutation: exécuter
├── executions/
│   ├── get.ts
│   ├── list.ts
│   └── cancel.ts
└── mcp/
    ├── listServers.ts
    └── executeTool.ts
```

## 📝 Exemples

### Query

```typescript
// convex/workflows/list.ts
import { query } from '../_generated/server';
import { v } from 'convex/values';

export const list = query({
  args: {
    userId: v.optional(v.string())
  },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error('Not authenticated');
    
    const userId = args.userId || identity.subject;
    
    return await ctx.db
      .query('workflows')
      .withIndex('by_user', q => q.eq('userId', userId))
      .order('desc')
      .collect();
  }
});
```

### Mutation

```typescript
// convex/workflows/create.ts
import { mutation } from '../_generated/server';
import { v } from 'convex/values';

export const create = mutation({
  args: {
    name: v.string(),
    description: v.optional(v.string())
  },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error('Not authenticated');
    
    const workflowId = await ctx.db.insert('workflows', {
      name: args.name,
      description: args.description,
      nodes: [],
      edges: [],
      userId: identity.subject,
      createdAt: Date.now(),
      updatedAt: Date.now()
    });
    
    return workflowId;
  }
});
```

## 🔑 Points clés

1. ✅ **Queries** pour lecture
2. ✅ **Mutations** pour écriture
3. ✅ **Auth** sur toutes les fonctions
4. ✅ **Validation** des args

## ➡️ Prochaine étape

**[Chapitre 4 : Architecture Next.js →](04-nextjs-architecture.md)**

---

<div align="center">

**[← Chapitre précédent](02-convex-schema.md)** | **[Sommaire](README.md)** | **[Suivant →](04-nextjs-architecture.md)**

</div>

