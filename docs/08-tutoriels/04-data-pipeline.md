# Tutoriel 4 : Pipeline de données avec boucle

> Traitez une liste d'éléments avec un workflow itératif.

## 🎯 Objectif

Créer un pipeline qui :
1. Prend une liste d'URLs
2. Scrape chaque URL
3. Extrait les informations clés
4. Sauvegarde les résultats

## 📋 Structure

```
Start → While Loop → Scrape URL → Extract Data → Save → Loop
                   ↓ (when done)
                  End
```

## 🔨 Étapes

### 1. Start Node

```json
{
  "urls": [
    "https://example.com/page1",
    "https://example.com/page2",
    "https://example.com/page3"
  ],
  "currentIndex": 0,
  "results": []
}
```

### 2. While Loop Node

```yaml
Label: Process URLs
Condition: "{{state.currentIndex}} < {{state.urls.length}}"
Max Iterations: 100
```

### 3. Transform Node : Get Current URL

```yaml
Label: Get Current URL
Script: |
  const currentUrl = state.urls[state.currentIndex];
  return { currentUrl };
```

### 4. MCP Tool Node : Scrape

```yaml
Label: Scrape Page
Server: firecrawl
Tool: scrape
Parameters:
  url: "{{transform.currentUrl}}"
  format: markdown
```

### 5. Agent Node : Extract Data

```yaml
Label: Extract Key Info
Model: claude-3-5-sonnet
System Prompt: |
  Extract key information from this webpage.
  
  Return JSON with:
  - title
  - author
  - date
  - summary (max 100 words)

Input: "{{scrape.markdown}}"
Temperature: 0.2
```

### 6. Transform Node : Accumulate Results

```yaml
Label: Save Result
Script: |
  const newResult = {
    url: state.currentUrl,
    data: state.extract.response,
    timestamp: Date.now()
  };
  
  return {
    results: [...state.results, newResult],
    currentIndex: state.currentIndex + 1
  };
```

### 7. Loop Back or End

Le While Loop node décide automatiquement :
- Si `currentIndex < urls.length` → retour au scrape
- Sinon → End node

### 8. End Node

```json
{
  "processed": "{{state.urls.length}}",
  "results": "{{state.results}}"
}
```

## 📊 Workflow complet

```typescript
const workflow = {
  nodes: [
    {
      id: 'start',
      type: 'start',
      data: {
        input: {
          urls: ['https://...', 'https://...'],
          currentIndex: 0,
          results: []
        }
      }
    },
    {
      id: 'loop',
      type: 'while_loop',
      data: {
        label: 'Process URLs',
        condition: '{{state.currentIndex}} < {{state.urls.length}}',
        maxIterations: 100
      }
    },
    {
      id: 'get-url',
      type: 'transform',
      data: {
        script: `
          const currentUrl = state.urls[state.currentIndex];
          return { currentUrl };
        `
      }
    },
    {
      id: 'scrape',
      type: 'mcp_tool',
      data: {
        server: 'firecrawl',
        tool: 'scrape',
        parameters: {
          url: '{{get-url.currentUrl}}'
        }
      }
    },
    {
      id: 'extract',
      type: 'agent',
      data: {
        config: {
          model: 'claude-3-5-sonnet',
          systemPrompt: 'Extract key information...',
          temperature: 0.2
        },
        input: '{{scrape.markdown}}'
      }
    },
    {
      id: 'save',
      type: 'transform',
      data: {
        script: `
          return {
            results: [...state.results, {
              url: state.currentUrl,
              data: state.extract.response
            }],
            currentIndex: state.currentIndex + 1
          };
        `
      }
    },
    {
      id: 'end',
      type: 'end',
      data: {
        output: {
          processed: '{{state.urls.length}}',
          results: '{{state.results}}'
        }
      }
    }
  ],
  edges: [
    { source: 'start', target: 'loop' },
    { source: 'loop', target: 'get-url', sourceHandle: 'continue' },
    { source: 'get-url', target: 'scrape' },
    { source: 'scrape', target: 'extract' },
    { source: 'extract', target: 'save' },
    { source: 'save', target: 'loop' },  // Loop back
    { source: 'loop', target: 'end', sourceHandle: 'exit' }
  ]
};
```

## 🎨 Exécution

```
Iteration 1: Processing https://example.com/page1
  → Scraping...
  → Extracting...
  → Saved result 1/3

Iteration 2: Processing https://example.com/page2
  → Scraping...
  → Extracting...
  → Saved result 2/3

Iteration 3: Processing https://example.com/page3
  → Scraping...
  → Extracting...
  → Saved result 3/3

Loop condition false → Exiting
Completed: 3 URLs processed
```

## 🚀 Améliorations

### 1. Paralléliser les requêtes

Au lieu d'une boucle séquentielle, traiter par batches :

```yaml
Transform Node:
  Script: |
    const batch = state.urls.slice(0, 3);
    return { batch };

For each URL in batch:
  Scrape in parallel
```

### 2. Gestion d'erreurs

```yaml
If/Else après Scrape:
  Condition: "{{scrape.error}}"
  True: Log error and continue
  False: Extract data
```

### 3. Sauvegarder en base de données

```yaml
MCP Tool Node (après Extract):
  Server: postgres
  Tool: insert
  Parameters:
    table: "scraped_pages"
    data: "{{extract.response}}"
```

## 🔑 Points clés

1. ✅ **While Loop** pour itérer sur une liste
2. ✅ **State** partagé entre itérations
3. ✅ **Transform** pour manipuler les données
4. ✅ **maxIterations** pour éviter boucle infinie

## ➡️ Prochaine étape

**[Tutoriel 5 : Agent multi-étapes complexe →](05-complex-agent.md)**

---

<div align="center">

**[← Tutoriel précédent](03-approval-workflow.md)** | **[Sommaire](README.md)** | **[Suivant →](05-complex-agent.md)**

</div>

