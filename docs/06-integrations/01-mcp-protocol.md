# Chapitre 1 : Le protocole MCP (Model Context Protocol)

> MCP est le protocole qui permet aux agents d'accéder à des outils externes.

## 🎯 Qu'est-ce que MCP ?

**Model Context Protocol (MCP)** est un protocole créé par Anthropic pour :
- 🔌 Connecter des LLMs à des outils externes
- 🛠️ Standardiser l'interface des tools
- 🔄 Permettre la découverte dynamique de tools
- 📡 Communication client-serveur sécurisée

**Repo officiel** : [github.com/anthropics/mcp](https://github.com/anthropics/mcp)

## 🏗️ Architecture MCP

```
┌─────────────┐          ┌─────────────┐          ┌─────────────┐
│   Agent     │  ──────▶ │ MCP Client  │  ──────▶ │ MCP Server  │
│  (Claude)   │  ◀────── │  (Node.js)  │  ◀────── │  (Tool API) │
└─────────────┘          └─────────────┘          └─────────────┘
```

## 📋 Concepts clés

### 1. MCP Server

Un serveur MCP expose des **tools** (fonctions) que l'agent peut appeler.

```typescript
// Exemple de MCP server (simplifié)
interface MCPServer {
  name: string;
  version: string;
  tools: MCPTool[];
}

interface MCPTool {
  name: string;
  description: string;
  inputSchema: JSONSchema;
}
```

### 2. MCP Client

Le client MCP fait le pont entre l'agent et les serveurs MCP.

```typescript
// Client MCP (Open Agent Builder)
const client = new MCPClient();

// Se connecter à un serveur
await client.connect('filesystem');

// Lister les tools disponibles
const tools = await client.listTools();

// Exécuter un tool
const result = await client.executeTool('read_file', {
  path: '/path/to/file.txt'
});
```

## 🛠️ Tools MCP standards

### Filesystem

```json
{
  "name": "filesystem",
  "tools": [
    {
      "name": "read_file",
      "description": "Read content of a file",
      "inputSchema": {
        "type": "object",
        "properties": {
          "path": { "type": "string" }
        }
      }
    },
    {
      "name": "write_file",
      "description": "Write content to a file",
      "inputSchema": {
        "type": "object",
        "properties": {
          "path": { "type": "string" },
          "content": { "type": "string" }
        }
      }
    }
  ]
}
```

### Web Search (via Firecrawl)

```json
{
  "name": "firecrawl",
  "tools": [
    {
      "name": "search",
      "description": "Search the web",
      "inputSchema": {
        "type": "object",
        "properties": {
          "query": { "type": "string" },
          "limit": { "type": "number" }
        }
      }
    },
    {
      "name": "scrape",
      "description": "Scrape a webpage",
      "inputSchema": {
        "type": "object",
        "properties": {
          "url": { "type": "string" }
        }
      }
    }
  ]
}
```

## 🔌 Intégration dans Open Agent Builder

### 1. Configuration MCP

```typescript
// convex/schema.ts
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
});
```

### 2. Node MCP Tool

Le node "MCP Tool" dans le workflow permet d'appeler un tool MCP :

```typescript
// Node config
{
  type: "mcp_tool",
  data: {
    server: "firecrawl",      // Serveur MCP
    tool: "search",            // Tool à appeler
    parameters: {
      query: "{{input.query}}", // Paramètres (templating)
      limit: 5
    }
  }
}
```

### 3. Exécution

```typescript
// convex/lib/execute-node.ts
async function executeMCPToolNode(node: Node, state: State) {
  const { server, tool, parameters } = node.data;
  
  // 1. Récupérer le serveur MCP
  const mcpServer = await ctx.db
    .query('mcpServers')
    .filter(q => q.eq(q.field('name'), server))
    .first();
  
  if (!mcpServer) throw new Error(`MCP server ${server} not found`);
  
  // 2. Résoudre les paramètres (templating)
  const resolvedParams = resolveTemplate(parameters, state);
  
  // 3. Appeler le tool
  const client = new MCPClient(mcpServer.url, mcpServer.apiKey);
  const result = await client.executeTool(tool, resolvedParams);
  
  // 4. Retourner le résultat
  return {
    ...state,
    [node.id]: result
  };
}
```

## 📡 Communication MCP

### Format de requête

```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "method": "tools/execute",
  "params": {
    "name": "search",
    "arguments": {
      "query": "AI agent builders",
      "limit": 5
    }
  }
}
```

### Format de réponse

```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Results: ..."
      }
    ]
  }
}
```

## 🔐 Sécurité MCP

### API Keys

```typescript
// Stocker les API keys de manière sécurisée
const apiKey = process.env.FIRECRAWL_API_KEY;

// Passer dans les headers
const client = new MCPClient({
  url: 'https://api.firecrawl.dev',
  headers: {
    'Authorization': `Bearer ${apiKey}`
  }
});
```

### Validation des paramètres

```typescript
import Ajv from 'ajv';

const ajv = new Ajv();

function validateToolInput(schema: JSONSchema, input: any) {
  const validate = ajv.compile(schema);
  const valid = validate(input);
  
  if (!valid) {
    throw new Error(`Invalid input: ${ajv.errorsText(validate.errors)}`);
  }
}
```

## 🔑 Points clés

1. ✅ **MCP** = protocole pour connecter LLMs à des tools
2. ✅ **Server** expose des tools
3. ✅ **Client** exécute des tools
4. ✅ **JSON Schema** pour validation
5. ✅ **Sécurité** via API keys

## ➡️ Prochaine étape

**[Chapitre 2 : Intégration Firecrawl →](02-firecrawl-integration.md)**

---

<div align="center">

**[← Sommaire](README.md)** | **[Suivant →](02-firecrawl-integration.md)**

</div>

