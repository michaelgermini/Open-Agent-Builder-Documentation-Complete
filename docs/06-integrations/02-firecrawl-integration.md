# Chapitre 2 : Intégration Firecrawl

> Firecrawl permet aux agents de scraper, chercher et crawler le web.

## 🎯 Qu'est-ce que Firecrawl ?

**Firecrawl** est un service qui transforme n'importe quel site web en données structurées :
- 🔍 **Search** : Recherche web sémantique
- 🕷️ **Scrape** : Extraction de contenu d'une page
- 🔗 **Crawl** : Parcours récursif d'un site

**Site officiel** : [firecrawl.dev](https://firecrawl.dev)

## 📦 Installation

```bash
npm install @mendable/firecrawl-js
```

## 🔑 Configuration

### 1. API Key

Obtenez votre clé API sur [firecrawl.dev](https://firecrawl.dev) :

```bash
# .env.local
FIRECRAWL_API_KEY=fc-...
```

### 2. Client Firecrawl

```typescript
// lib/firecrawl.ts
import FirecrawlApp from '@mendable/firecrawl-js';

export const firecrawl = new FirecrawlApp({
  apiKey: process.env.FIRECRAWL_API_KEY!
});
```

## 🔍 Fonctionnalités

### 1. Search (Recherche web)

```typescript
// Rechercher sur le web
const results = await firecrawl.search({
  query: 'best AI agent builders 2024',
  limit: 5
});

console.log(results);
/*
[
  {
    title: "Top 10 AI Agent Builders",
    url: "https://example.com/...",
    snippet: "Discover the best...",
    content: "Full text content..."
  },
  ...
]
*/
```

### 2. Scrape (Extraction de page)

```typescript
// Scraper une page spécifique
const result = await firecrawl.scrapeUrl({
  url: 'https://docs.firecrawl.dev',
  formats: ['markdown', 'html'],
  onlyMainContent: true
});

console.log(result.markdown);
```

### 3. Crawl (Parcours de site)

```typescript
// Crawler tout un site
const crawlResult = await firecrawl.crawlUrl({
  url: 'https://example.com',
  maxDepth: 2,
  limit: 50,
  scrapeOptions: {
    formats: ['markdown']
  }
});

console.log(`Crawled ${crawlResult.data.length} pages`);
```

## 🛠️ MCP Tool Node pour Firecrawl

### Configuration dans Convex

```typescript
// convex/mcp/firecrawl-server.ts
export const firecrawlMCPServer = {
  name: 'firecrawl',
  version: '1.0.0',
  tools: [
    {
      name: 'search',
      description: 'Search the web for information',
      inputSchema: {
        type: 'object',
        properties: {
          query: {
            type: 'string',
            description: 'Search query'
          },
          limit: {
            type: 'number',
            description: 'Max results',
            default: 5
          }
        },
        required: ['query']
      }
    },
    {
      name: 'scrape',
      description: 'Scrape content from a URL',
      inputSchema: {
        type: 'object',
        properties: {
          url: {
            type: 'string',
            description: 'URL to scrape'
          },
          format: {
            type: 'string',
            enum: ['markdown', 'html', 'text'],
            default: 'markdown'
          }
        },
        required: ['url']
      }
    },
    {
      name: 'crawl',
      description: 'Crawl an entire website',
      inputSchema: {
        type: 'object',
        properties: {
          url: { type: 'string' },
          maxDepth: { type: 'number', default: 2 },
          limit: { type: 'number', default: 50 }
        },
        required: ['url']
      }
    }
  ]
};
```

### Exécution des tools

```typescript
// convex/lib/execute-firecrawl-tool.ts
import { firecrawl } from '@/lib/firecrawl';

export async function executeFirecrawlTool(
  toolName: string,
  params: any
) {
  switch (toolName) {
    case 'search':
      return await firecrawl.search({
        query: params.query,
        limit: params.limit || 5
      });
    
    case 'scrape':
      return await firecrawl.scrapeUrl({
        url: params.url,
        formats: [params.format || 'markdown'],
        onlyMainContent: true
      });
    
    case 'crawl':
      return await firecrawl.crawlUrl({
        url: params.url,
        maxDepth: params.maxDepth || 2,
        limit: params.limit || 50
      });
    
    default:
      throw new Error(`Unknown Firecrawl tool: ${toolName}`);
  }
}
```

## 📊 Exemple complet : Workflow de recherche

```typescript
// Workflow: Recherche web → Résumé par agent
const workflow = {
  nodes: [
    {
      id: 'start',
      type: 'start',
      data: {
        input: {
          query: 'best AI frameworks 2024'
        }
      }
    },
    {
      id: 'search',
      type: 'mcp_tool',
      data: {
        server: 'firecrawl',
        tool: 'search',
        parameters: {
          query: '{{input.query}}',
          limit: 5
        }
      }
    },
    {
      id: 'summarize',
      type: 'agent',
      data: {
        config: {
          model: 'claude-3-5-sonnet',
          systemPrompt: 'Summarize search results',
          temperature: 0.3
        },
        input: '{{search.results}}'
      }
    },
    {
      id: 'end',
      type: 'end',
      data: {
        output: '{{summarize.result}}'
      }
    }
  ],
  edges: [
    { source: 'start', target: 'search' },
    { source: 'search', target: 'summarize' },
    { source: 'summarize', target: 'end' }
  ]
};
```

## 🎨 UI pour configurer Firecrawl

```typescript
// components/nodes/firecrawl-config.tsx
export function FirecrawlConfig({ tool, config, onChange }: Props) {
  if (tool === 'search') {
    return (
      <div className="space-y-3">
        <div>
          <Label>Search Query</Label>
          <Input
            value={config.query}
            onChange={(e) => onChange({ ...config, query: e.target.value })}
            placeholder="Enter search query"
          />
        </div>
        
        <div>
          <Label>Max Results</Label>
          <Input
            type="number"
            value={config.limit}
            onChange={(e) => onChange({ ...config, limit: parseInt(e.target.value) })}
          />
        </div>
      </div>
    );
  }
  
  if (tool === 'scrape') {
    return (
      <div className="space-y-3">
        <div>
          <Label>URL</Label>
          <Input
            value={config.url}
            onChange={(e) => onChange({ ...config, url: e.target.value })}
            placeholder="https://..."
          />
        </div>
        
        <div>
          <Label>Format</Label>
          <Select
            value={config.format}
            onValueChange={(format) => onChange({ ...config, format })}
          >
            <SelectItem value="markdown">Markdown</SelectItem>
            <SelectItem value="html">HTML</SelectItem>
            <SelectItem value="text">Text</SelectItem>
          </Select>
        </div>
      </div>
    );
  }
  
  // ... autres tools
}
```

## 🔑 Points clés

1. ✅ **Firecrawl** = scraping + search + crawl
2. ✅ **3 tools** principaux : search, scrape, crawl
3. ✅ **MCP Tool Node** pour l'intégrer dans workflows
4. ✅ **Templating** pour paramètres dynamiques
5. ✅ **UI** pour configurer facilement

## ➡️ Prochaine étape

**[Chapitre 3 : Créer un serveur MCP personnalisé →](03-custom-mcp-server.md)**

---

<div align="center">

**[← Chapitre précédent](01-mcp-protocol.md)** | **[Sommaire](README.md)** | **[Suivant →](03-custom-mcp-server.md)**

</div>

