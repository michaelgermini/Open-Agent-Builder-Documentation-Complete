# Chapitre 5 : Gérer les erreurs MCP

> Gestion robuste des erreurs pour les outils MCP.

## 🚨 Types d'erreurs MCP

### 1. Erreur de connexion

```typescript
try {
  const result = await mcpClient.executeTool('search', params);
} catch (error) {
  if (error.code === 'ECONNREFUSED') {
    toast.error('MCP server is not reachable');
  }
}
```

### 2. Erreur d'authentification

```typescript
if (response.status === 401) {
  toast.error('Invalid API key for MCP server');
  // Désactiver le serveur
  await ctx.db.patch(serverId, { enabled: false });
}
```

### 3. Erreur de validation

```typescript
import Ajv from 'ajv';

const ajv = new Ajv();

function validateParams(schema: JSONSchema, params: any) {
  const validate = ajv.compile(schema);
  const valid = validate(params);
  
  if (!valid) {
    throw new Error(
      `Invalid parameters: ${ajv.errorsText(validate.errors)}`
    );
  }
}
```

## 🔄 Retry avec backoff exponentiel

```typescript
async function executeMCPToolWithRetry(
  tool: string,
  params: any,
  maxRetries = 3
) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await executeMCPTool(tool, params);
    } catch (error) {
      if (attempt === maxRetries) throw error;
      
      // Backoff exponentiel
      const delay = Math.pow(2, attempt) * 1000;
      await new Promise(resolve => setTimeout(resolve, delay));
    }
  }
}
```

## 🎯 Gestion dans le workflow

```typescript
// convex/lib/execute-node.ts
export async function executeNode(ctx, node, state) {
  try {
    switch (node.type) {
      case 'mcp_tool':
        return await executeMCPToolNode(ctx, node, state);
      // ...
    }
  } catch (error) {
    // Logger l'erreur
    await ctx.db.insert('executionLogs', {
      workflowId: state.workflowId,
      nodeId: node.id,
      level: 'error',
      message: error.message,
      timestamp: Date.now()
    });
    
    // Stratégie de gestion
    if (node.data.onError === 'continue') {
      // Continuer avec une valeur par défaut
      return {
        ...state,
        [node.id]: { error: error.message }
      };
    } else {
      // Arrêter l'exécution
      throw error;
    }
  }
}
```

## 🔑 Points clés

1. ✅ **Validation** des paramètres
2. ✅ **Retry** avec backoff
3. ✅ **Logging** des erreurs
4. ✅ **Stratégies** de gestion (continue/stop)

## ➡️ Prochaine étape

**[Chapitre 6 : Tester les tools MCP →](06-testing-mcp.md)**

---

<div align="center">

**[← Chapitre précédent](04-mcp-workflow.md)** | **[Sommaire](README.md)** | **[Suivant →](06-testing-mcp.md)**

</div>

