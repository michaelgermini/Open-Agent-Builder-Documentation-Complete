# Chapitre 2 : Schema Convex

> Structure de la base de données Convex.

## 📊 Tables principales

### workflows

```typescript
export const workflows = defineTable({
  name: v.string(),
  description: v.optional(v.string()),
  nodes: v.array(v.object({
    id: v.string(),
    type: v.string(),
    position: v.object({ x: v.number(), y: v.number() }),
    data: v.any()
  })),
  edges: v.array(v.object({
    id: v.string(),
    source: v.string(),
    target: v.string(),
    sourceHandle: v.optional(v.string()),
    targetHandle: v.optional(v.string())
  })),
  userId: v.string(),
  createdAt: v.number(),
  updatedAt: v.number()
})
  .index('by_user', ['userId'])
  .index('by_created', ['createdAt'])
  .searchIndex('search_name', {
    searchField: 'name',
    filterFields: ['userId']
  });
```

### executions

```typescript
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
    level: v.union(
      v.literal('debug'),
      v.literal('info'),
      v.literal('warn'),
      v.literal('error')
    ),
    message: v.string(),
    data: v.optional(v.any())
  }))
})
  .index('by_workflow', ['workflowId'])
  .index('by_status', ['status'])
  .index('by_started', ['startedAt']);
```

### mcpServers

```typescript
export const mcpServers = defineTable({
  name: v.string(),
  url: v.string(),
  apiKey: v.optional(v.string()),
  enabled: v.boolean(),
  tools: v.array(v.object({
    name: v.string(),
    description: v.string(),
    inputSchema: v.any()
  }))
})
  .index('by_name', ['name'])
  .index('by_enabled', ['enabled']);
```

## 🔑 Points clés

1. ✅ **Indexes** pour requêtes rapides
2. ✅ **Search indexes** pour recherche full-text
3. ✅ **Validation** avec Convex validators
4. ✅ **Relations** via IDs

## ➡️ Prochaine étape

**[Chapitre 3 : Fonctions Convex →](03-convex-functions.md)**

---

<div align="center">

**[← Chapitre précédent](01-arborescence.md)** | **[Sommaire](README.md)** | **[Suivant →](03-convex-functions.md)**

</div>

