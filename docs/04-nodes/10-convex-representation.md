# Chapitre 10 : Représentation dans Convex

> Comment les nodes et workflows sont stockés et gérés dans la base de données Convex.

## 🎯 Objectif

Comprendre :
- 📊 Structure des données dans Convex
- 🗄️ Schéma de la base de données
- 🔄 Queries et mutations
- 💾 Persistance des workflows

## 🗄️ Schéma de base de données

### Table `workflows`

```typescript
// convex/schema.ts
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";

export default defineSchema({
  workflows: defineTable({
    // Métadonnées
    name: v.string(),
    description: v.optional(v.string()),
    
    // Utilisateur propriétaire
    userId: v.string(),
    
    // Structure du workflow
    nodes: v.array(v.any()),  // Array of Node objects
    edges: v.array(v.any()),  // Array of Edge objects
    
    // Timestamps
    createdAt: v.number(),
    updatedAt: v.number(),
    
    // Status
    published: v.boolean(),
    version: v.number()
  })
  .index("by_userId", ["userId"])
  .index("by_createdAt", ["createdAt"]),
  
  // ... autres tables
});
```

### Structure d'un workflow sauvegardé

```json
{
  "_id": "workflow-abc123",
  "_creationTime": 1705847234567,
  "name": "Product Scraper",
  "description": "Scrape and analyze product pages",
  "userId": "user-xyz",
  
  "nodes": [
    {
      "id": "start-1",
      "type": "start",
      "position": { "x": 100, "y": 100 },
      "data": {
        "label": "Start",
        "config": {}
      }
    },
    {
      "id": "scrape-2",
      "type": "mcp_tool",
      "position": { "x": 300, "y": 100 },
      "data": {
        "label": "Scrape Product",
        "config": {
          "server": "firecrawl",
          "tool": "scrape",
          "params": {
            "url": "{{input.url}}",
            "formats": ["markdown"]
          }
        }
      }
    },
    {
      "id": "agent-3",
      "type": "agent",
      "position": { "x": 500, "y": 100 },
      "data": {
        "label": "Analyze",
        "config": {
          "provider": "anthropic",
          "model": "claude-3-5-sonnet-20241022",
          "systemPrompt": "Analyze this product",
          "userPrompt": "{{input.markdown}}",
          "temperature": 0.7,
          "maxTokens": 2000
        }
      }
    },
    {
      "id": "end-4",
      "type": "end",
      "position": { "x": 700, "y": 100 },
      "data": {
        "label": "End",
        "config": {}
      }
    }
  ],
  
  "edges": [
    {
      "id": "edge-1-2",
      "source": "start-1",
      "target": "scrape-2"
    },
    {
      "id": "edge-2-3",
      "source": "scrape-2",
      "target": "agent-3"
    },
    {
      "id": "edge-3-4",
      "source": "agent-3",
      "target": "end-4"
    }
  ],
  
  "createdAt": 1705847234567,
  "updatedAt": 1705847234567,
  "published": true,
  "version": 1
}
```

## 🔄 Queries Convex

### Lister les workflows

```typescript
// convex/workflows.ts
import { query } from "./_generated/server";

export const list = query({
  handler: async (ctx) => {
    // Authentification
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error("Not authenticated");
    
    // Query avec filtre par userId
    const workflows = await ctx.db
      .query("workflows")
      .withIndex("by_userId", (q) => 
        q.eq("userId", identity.subject)
      )
      .order("desc")
      .collect();
    
    return workflows;
  },
});
```

### Obtenir un workflow spécifique

```typescript
export const get = query({
  args: { workflowId: v.id("workflows") },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error("Not authenticated");
    
    const workflow = await ctx.db.get(args.workflowId);
    
    // Vérifier ownership
    if (!workflow || workflow.userId !== identity.subject) {
      throw new Error("Workflow not found or unauthorized");
    }
    
    return workflow;
  },
});
```

## ✍️ Mutations Convex

### Créer un workflow

```typescript
import { mutation } from "./_generated/server";
import { v } from "convex/values";

export const create = mutation({
  args: {
    name: v.string(),
    description: v.optional(v.string()),
    nodes: v.array(v.any()),
    edges: v.array(v.any())
  },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error("Not authenticated");
    
    // Validation
    if (!args.nodes || args.nodes.length === 0) {
      throw new Error("Workflow must have at least one node");
    }
    
    // Créer le workflow
    const workflowId = await ctx.db.insert("workflows", {
      name: args.name,
      description: args.description,
      userId: identity.subject,
      nodes: args.nodes,
      edges: args.edges,
      createdAt: Date.now(),
      updatedAt: Date.now(),
      published: false,
      version: 1
    });
    
    return workflowId;
  },
});
```

### Mettre à jour un workflow

```typescript
export const update = mutation({
  args: {
    workflowId: v.id("workflows"),
    name: v.optional(v.string()),
    nodes: v.optional(v.array(v.any())),
    edges: v.optional(v.array(v.any()))
  },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error("Not authenticated");
    
    const workflow = await ctx.db.get(args.workflowId);
    
    // Vérifier ownership
    if (!workflow || workflow.userId !== identity.subject) {
      throw new Error("Unauthorized");
    }
    
    // Update
    await ctx.db.patch(args.workflowId, {
      ...args,
      workflowId: undefined,  // Remove from update
      updatedAt: Date.now(),
      version: workflow.version + 1
    });
    
    return { success: true };
  },
});
```

### Supprimer un workflow

```typescript
export const deleteWorkflow = mutation({
  args: { workflowId: v.id("workflows") },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error("Not authenticated");
    
    const workflow = await ctx.db.get(args.workflowId);
    
    if (!workflow || workflow.userId !== identity.subject) {
      throw new Error("Unauthorized");
    }
    
    // Supprimer
    await ctx.db.delete(args.workflowId);
    
    // Supprimer les exécutions liées (optionnel)
    const executions = await ctx.db
      .query("executions")
      .withIndex("by_workflowId", (q) => 
        q.eq("workflowId", args.workflowId)
      )
      .collect();
    
    for (const execution of executions) {
      await ctx.db.delete(execution._id);
    }
    
    return { success: true };
  },
});
```

## 📊 Table `executions`

### Schéma

```typescript
executions: defineTable({
  // Référence au workflow
  workflowId: v.id("workflows"),
  
  // Utilisateur qui a lancé l'exécution
  userId: v.string(),
  
  // Status
  status: v.union(
    v.literal("pending"),
    v.literal("running"),
    v.literal("completed"),
    v.literal("failed"),
    v.literal("cancelled")
  ),
  
  // Input initial
  input: v.optional(v.any()),
  
  // Résultat final
  result: v.optional(v.any()),
  
  // Erreur si échec
  error: v.optional(v.string()),
  
  // Timing
  startedAt: v.number(),
  completedAt: v.optional(v.number()),
  duration: v.optional(v.number()),
  
  // Détails des nodes exécutés
  nodesExecuted: v.optional(v.array(v.any())),
  
  // Logs
  logs: v.optional(v.array(v.any()))
})
.index("by_workflowId", ["workflowId"])
.index("by_userId", ["userId"])
.index("by_status", ["status"])
```

### Créer une exécution

```typescript
export const createExecution = mutation({
  args: {
    workflowId: v.id("workflows"),
    input: v.optional(v.any())
  },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error("Not authenticated");
    
    const workflow = await ctx.db.get(args.workflowId);
    if (!workflow) throw new Error("Workflow not found");
    
    const executionId = await ctx.db.insert("executions", {
      workflowId: args.workflowId,
      userId: identity.subject,
      status: "pending",
      input: args.input,
      startedAt: Date.now(),
      logs: []
    });
    
    return executionId;
  },
});
```

## 🔄 Reactive Queries

### Avantage de Convex : réactivité

```typescript
// Frontend (React)
import { useQuery } from "convex/react";
import { api } from "@/convex/_generated/api";

function WorkflowList() {
  // ✨ Auto-update quand la DB change !
  const workflows = useQuery(api.workflows.list);
  
  if (workflows === undefined) return <Loading />;
  
  return (
    <div>
      {workflows.map(w => (
        <WorkflowCard key={w._id} workflow={w} />
      ))}
    </div>
  );
}
```

**Pas besoin de** :
- ❌ Polling manuel
- ❌ WebSocket setup
- ❌ Cache invalidation

**Convex gère tout automatiquement** ✨

## 📈 Optimisations

### Indexes

```typescript
// Accélérer les queries fréquentes
workflows: defineTable({ ... })
  .index("by_userId", ["userId"])           // Query par user
  .index("by_createdAt", ["createdAt"])     // Tri par date
  .index("by_published", ["published"])     // Filtrer publiés
```

### Pagination

```typescript
export const listPaginated = query({
  args: {
    paginationOpts: paginationOptsValidator
  },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error("Not authenticated");
    
    return await ctx.db
      .query("workflows")
      .withIndex("by_userId", (q) => 
        q.eq("userId", identity.subject)
      )
      .paginate(args.paginationOpts);
  },
});
```

## 🔑 Points clés

1. ✅ Workflows stockés dans **table `workflows`**
2. ✅ Structure : **nodes** + **edges** (JSON)
3. ✅ **Queries** pour lire (reactive)
4. ✅ **Mutations** pour écrire (transactionnelles)
5. ✅ **Indexes** pour performance
6. ✅ **Réactivité** automatique (pas de polling)

## ➡️ Prochaine étape

**[Chapitre 11 : Interaction front ↔ back →](11-front-back-interaction.md)**

---

<div align="center">

**[← Chapitre précédent](09-end-node.md)** | **[Sommaire](README.md)** | **[Suivant →](11-front-back-interaction.md)**

</div>

