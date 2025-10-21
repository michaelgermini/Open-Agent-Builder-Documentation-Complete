# Tutoriel 2 : Agent de recherche web

> Créez un agent qui recherche, lit et résume des informations du web.

## 🎯 Objectif

Construire un agent qui :
1. Recherche des informations sur un sujet
2. Lit les pages trouvées
3. Résume les informations

## 📋 Structure du workflow

```
Start → Search Web → Summarize → End
```

## 🔨 Étapes détaillées

### 1. Start Node

```json
{
  "topic": "Latest AI agent frameworks 2024"
}
```

### 2. MCP Tool Node : Firecrawl Search

```yaml
Server: firecrawl
Tool: search
Parameters:
  query: "{{input.topic}}"
  limit: 3
```

### 3. Transform Node : Extraire le contenu

```yaml
Label: Extract Content
Script: |
  const pages = state.search.results;
  const content = pages.map(p => 
    `Title: ${p.title}\nURL: ${p.url}\n${p.content}`
  ).join('\n\n---\n\n');
  
  return { content };
```

### 4. Agent Node : Résumé

```yaml
Label: Summarize
Model: claude-3-5-sonnet
System Prompt: |
  You are a research assistant.
  Summarize the following web pages about {{input.topic}}.
  
  Focus on:
  - Key findings
  - Main trends
  - Important details
  
  Format as markdown with sections.

Input: {{transform.content}}
Temperature: 0.3
```

### 5. End Node

```json
{
  "summary": "{{agent.response}}",
  "sources": "{{search.results}}"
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
          topic: 'Latest AI agent frameworks 2024'
        }
      }
    },
    {
      id: 'search',
      type: 'mcp_tool',
      data: {
        label: 'Search Web',
        server: 'firecrawl',
        tool: 'search',
        parameters: {
          query: '{{input.topic}}',
          limit: 3
        }
      }
    },
    {
      id: 'transform',
      type: 'transform',
      data: {
        label: 'Extract Content',
        script: `
          const pages = state.search.results;
          const content = pages.map(p => 
            \`Title: \${p.title}\\nURL: \${p.url}\\n\${p.content}\`
          ).join('\\n\\n---\\n\\n');
          
          return { content };
        `
      }
    },
    {
      id: 'summarize',
      type: 'agent',
      data: {
        label: 'Summarize',
        config: {
          model: 'claude-3-5-sonnet',
          systemPrompt: 'You are a research assistant...',
          temperature: 0.3
        },
        input: '{{transform.content}}'
      }
    },
    {
      id: 'end',
      type: 'end',
      data: {
        output: {
          summary: '{{summarize.response}}',
          sources: '{{search.results}}'
        }
      }
    }
  ],
  edges: [
    { source: 'start', target: 'search' },
    { source: 'search', target: 'transform' },
    { source: 'transform', target: 'summarize' },
    { source: 'summarize', target: 'end' }
  ]
};
```

## 🎨 Résultat attendu

```markdown
# Summary: Latest AI agent frameworks 2024

## Key Findings

1. **LangGraph** - Most popular framework for building stateful agents
2. **AutoGPT** - Autonomous agent framework
3. **CrewAI** - Multi-agent collaboration framework

## Main Trends

- Focus on **human-in-the-loop** workflows
- Integration with **MCP** for tool usage
- **Graph-based** execution becoming standard

## Sources

1. [AI Frameworks 2024](https://example.com/1)
2. [LangGraph Documentation](https://example.com/2)
3. [State of AI Agents](https://example.com/3)
```

## 🚀 Améliorations

### 1. Scraper les pages complètes

Remplacer Transform par un node MCP Tool pour scraper :

```yaml
Server: firecrawl
Tool: scrape
Parameters:
  url: "{{search.results[0].url}}"
  format: markdown
```

### 2. Ajouter un filtre de qualité

```yaml
If/Else Node:
  Condition: "{{search.results.length}} > 0"
  True: summarize
  False: error-node
```

### 3. Sauvegarder les résultats

```yaml
MCP Tool Node:
  Server: filesystem
  Tool: write_file
  Parameters:
    path: "./research/{{input.topic}}.md"
    content: "{{summarize.response}}"
```

## 🔑 Points clés

1. ✅ **Firecrawl** pour recherche web
2. ✅ **Transform** pour traiter les données
3. ✅ **Agent** pour résumer intelligemment
4. ✅ **Templating** pour passer les données

## ➡️ Prochaine étape

**[Tutoriel 3 : Workflow avec validation humaine →](03-approval-workflow.md)**

---

<div align="center">

**[← Tutoriel précédent](01-simple-chatbot.md)** | **[Sommaire](README.md)** | **[Suivant →](03-approval-workflow.md)**

</div>

