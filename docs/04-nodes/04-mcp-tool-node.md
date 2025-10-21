# Chapitre 4 : MCP Tool Node

> Connectez des outils externes (Firecrawl, APIs, databases) via le protocole MCP.

## 🎯 Rôle du MCP Tool Node

Le **MCP Tool Node** permet d'exécuter des **outils externes** via le protocole MCP :
- 🌐 **Firecrawl** : Scraping web intelligent
- 🗄️ **Databases** : Queries SQL
- 📧 **Email** : Envoi/réception
- 🔌 **APIs custom** : Vos propres intégrations

## 🏗️ Structure

```typescript
{
  id: "mcp-tool-xyz",
  type: "mcp_tool",
  position: { x: 400, y: 200 },
  data: {
    label: "Firecrawl Scrape",
    config: {
      server: "firecrawl",  // Nom du MCP server
      tool: "scrape",        // Outil spécifique
      params: {              // Paramètres de l'outil
        url: "{{input.url}}",
        formats: ["markdown"],
        onlyMainContent: true
      },
      timeout: 30000,
      retryOnError: true,
      maxRetries: 3
    }
  }
}
```

## 🔧 MCP Servers disponibles

### 1. Firecrawl Server

**Outils disponibles** :

```typescript
// Scrape : Page unique
{
  server: "firecrawl",
  tool: "scrape",
  params: {
    url: string,
    formats: ["markdown" | "html" | "links"],
    onlyMainContent?: boolean,
    waitFor?: number
  }
}

// Search : Recherche + scraping
{
  server: "firecrawl",
  tool: "search",
  params: {
    query: string,
    limit: number,
    scrapeOptions?: ScrapeOptions
  }
}

// Crawl : Multi-pages
{
  server: "firecrawl",
  tool: "crawl",
  params: {
    url: string,
    limit: number,
    maxDepth: number,
    includePaths?: string[],
    excludePaths?: string[]
  }
}

// Extract : Données structurées
{
  server: "firecrawl",
  tool: "extract",
  params: {
    url: string,
    schema: JSONSchema
  }
}
```

**Exemple** :
```typescript
{
  server: "firecrawl",
  tool: "extract",
  params: {
    url: "https://shop.com/product",
    schema: {
      type: "object",
      properties: {
        name: { type: "string" },
        price: { type: "number" },
        inStock: { type: "boolean" }
      }
    }
  }
}
```

### 2. Database Server (exemple)

```typescript
{
  server: "database",
  tool: "query",
  params: {
    sql: "SELECT * FROM users WHERE id = {{input.userId}}",
    database: "postgres_main"
  }
}
```

### 3. Email Server (exemple)

```typescript
{
  server: "email",
  tool: "send",
  params: {
    to: "{{input.recipientEmail}}",
    subject: "Workflow completed",
    body: "Results: {{previous.output}}"
  }
}
```

## 🎨 Apparence visuelle

```
┌────────────────────────────┐
│        MCP TOOL            │  ← Orange
│           🔧               │  ← Icône outil
│                            │
│  Firecrawl: Scrape         │  ← Server : Tool
│  URL: example.com          │  ← Aperçu config
│                            │
└─────────┬──────────────────┘
          │
          └──→ (output)
```

## 🔄 Exécution

```typescript
async function executeMCPToolNode(
  node: MCPToolNode,
  input: any,
  context: ExecutionContext
): Promise<NodeExecutionResult> {
  
  const config = node.data.config;
  
  // 1. Résoudre les templates dans les params
  const resolvedParams = resolveTemplates(config.params, { input, context });
  
  // 2. Obtenir le client MCP
  const mcpClient = getMCPClient(config.server);
  
  // 3. Exécuter l'outil
  try {
    const result = await mcpClient.executeTool({
      tool: config.tool,
      params: resolvedParams,
      timeout: config.timeout || 30000
    });
    
    return {
      success: true,
      output: result.data,
      metadata: {
        server: config.server,
        tool: config.tool,
        duration: result.duration
      }
    };
  } catch (error) {
    if (config.retryOnError && config.maxRetries > 0) {
      return await retryMCPTool(node, input, context, config.maxRetries);
    }
    throw error;
  }
}
```

## 📝 Exemple : Workflow de scraping

```
[Start]
  │ Output: { url: "https://shop.com/product/123" }
  ↓
[MCP Tool: Firecrawl Scrape]
  │ Config:
  │   server: "firecrawl"
  │   tool: "scrape"
  │   params: { url: "{{input.url}}", formats: ["markdown"] }
  │ Output: { markdown: "# Product\n\nPrice: $99...", url: "..." }
  ↓
[Agent: Extract Info]
  │ Input: { markdown: "..." }
  │ Output: { name: "Product X", price: 99, ... }
  ↓
[End]
```

## 🧪 Tests

```typescript
describe('MCP Tool Node', () => {
  it('should scrape URL with Firecrawl', async () => {
    const node = {
      type: 'mcp_tool',
      data: {
        config: {
          server: 'firecrawl',
          tool: 'scrape',
          params: {
            url: 'https://example.com',
            formats: ['markdown']
          }
        }
      }
    };
    
    const input = {};
    const result = await executeMCPToolNode(node, input, mockContext);
    
    expect(result.success).toBe(true);
    expect(result.output.markdown).toBeDefined();
  });
});
```

## 🔑 Points clés

1. ✅ MCP Tool Node = **pont vers outils externes**
2. ✅ Firecrawl = **scraping intelligent**
3. ✅ Templates `{{...}}` pour **params dynamiques**
4. ✅ **Retry** automatique en cas d'erreur
5. ✅ **Extensible** : ajoutez vos propres MCP servers

## ➡️ Prochaine étape

**[Chapitre 5 : Transform Node →](05-transform-node.md)**

---

<div align="center">

**[← Chapitre précédent](03-agent-node.md)** | **[Sommaire](README.md)** | **[Suivant →](05-transform-node.md)**

</div>

