# Tutoriel 5 : Agent multi-étapes complexe

> Construisez un agent de recherche et analyse avancé.

## 🎯 Objectif

Créer un agent de recherche complet qui :
1. Recherche un sujet sur le web
2. Scrape les meilleures sources
3. Analyse et compare les informations
4. Génère un rapport structuré
5. Crée une présentation

## 📋 Architecture

```
Start
  ↓
Initial Research (Agent)
  ↓
Web Search (Firecrawl)
  ↓
Filter Results (Transform)
  ↓
Scrape Top 3 URLs (Loop)
  ↓
Deep Analysis (Agent)
  ↓
Compare Sources (Agent)
  ↓
Generate Report (Agent)
  ↓
Format as Markdown (Transform)
  ↓
Save to File (MCP Tool)
  ↓
End
```

## 🔨 Implémentation détaillée

### 1. Start Node

```json
{
  "topic": "Impact of AI on software development in 2024",
  "depth": "comprehensive",
  "outputFormat": "professional_report"
}
```

### 2. Agent : Initial Research Query

```yaml
Label: Generate Search Query
Model: claude-3-5-sonnet
System Prompt: |
  Generate 3 optimized search queries for researching: {{input.topic}}
  
  Consider:
  - Different angles (technical, business, social)
  - Recent developments
  - Expert opinions
  
  Return as JSON array of strings.

Temperature: 0.5
```

### 3. MCP Tool : Web Search (Firecrawl)

```yaml
Label: Search Web
Server: firecrawl
Tool: search
Parameters:
  query: "{{research.queries[0]}}"  # Using first query
  limit: 10
```

### 4. Transform : Filter Best Results

```yaml
Label: Filter Results
Script: |
  // Score results based on relevance
  const scored = state.search.results.map(r => ({
    ...r,
    score: calculateRelevance(r, state.input.topic)
  }));
  
  // Take top 3
  const top3 = scored
    .sort((a, b) => b.score - a.score)
    .slice(0, 3);
  
  return {
    topUrls: top3.map(r => r.url),
    currentIndex: 0,
    scrapedContent: []
  };
  
  function calculateRelevance(result, topic) {
    let score = 0;
    const keywords = topic.toLowerCase().split(' ');
    keywords.forEach(kw => {
      if (result.title.toLowerCase().includes(kw)) score += 2;
      if (result.snippet.toLowerCase().includes(kw)) score += 1;
    });
    return score;
  }
```

### 5. While Loop : Scrape Each URL

```yaml
Label: Scrape Sources
Condition: "{{state.currentIndex}} < {{state.topUrls.length}}"
Max Iterations: 3
```

### 6. MCP Tool : Scrape URL

```yaml
Label: Scrape Page
Server: firecrawl
Tool: scrape
Parameters:
  url: "{{state.topUrls[state.currentIndex]}}"
  format: markdown
  onlyMainContent: true
```

### 7. Transform : Save Scraped Content

```yaml
Label: Accumulate Content
Script: |
  return {
    scrapedContent: [
      ...state.scrapedContent,
      {
        url: state.topUrls[state.currentIndex],
        content: state.scrape.markdown
      }
    ],
    currentIndex: state.currentIndex + 1
  };
```

### 8. Agent : Deep Analysis

```yaml
Label: Analyze Each Source
Model: claude-3-5-sonnet
System Prompt: |
  Analyze this source about {{input.topic}}.
  
  Provide:
  1. Main arguments/findings
  2. Evidence quality (1-10)
  3. Author credibility
  4. Potential biases
  5. Key quotes
  
  Format as structured JSON.

Input: "{{state.scrapedContent}}"
Temperature: 0.3
Max Tokens: 2000
```

### 9. Agent : Compare Sources

```yaml
Label: Compare & Synthesize
Model: claude-3-5-sonnet
System Prompt: |
  Compare these analyses of {{input.topic}}:
  
  {{analysis.result}}
  
  Identify:
  - Common themes
  - Contradictions
  - Most credible sources
  - Gaps in coverage
  
  Synthesize a balanced view.

Temperature: 0.4
Max Tokens: 1500
```

### 10. Agent : Generate Report

```yaml
Label: Create Final Report
Model: claude-3-5-sonnet
System Prompt: |
  Create a comprehensive professional report on: {{input.topic}}
  
  Based on this research:
  {{compare.synthesis}}
  
  Structure:
  # Executive Summary (200 words)
  
  ## Introduction
  - Context
  - Research scope
  
  ## Key Findings
  1. Finding 1
  2. Finding 2
  3. Finding 3
  
  ## Detailed Analysis
  - Evidence from sources
  - Comparative insights
  
  ## Conclusions
  - Summary of insights
  - Implications
  
  ## Recommendations
  - Action items
  
  ## Sources
  - List all URLs with titles

Temperature: 0.5
Max Tokens: 4000
```

### 11. Transform : Format Markdown

```yaml
Label: Format Output
Script: |
  const report = state.report.response;
  const date = new Date().toISOString().split('T')[0];
  
  const formatted = `
---
title: ${state.input.topic}
date: ${date}
author: AI Research Agent
---

${report}

---

## Methodology

- Sources analyzed: ${state.scrapedContent.length}
- Search queries: ${state.research.queries.join(', ')}
- Analysis depth: ${state.input.depth}

## Metadata

Generated: ${new Date().toISOString()}
Model: Claude 3.5 Sonnet
Workflow: Open Agent Builder
  `.trim();
  
  return { formattedReport: formatted };
```

### 12. MCP Tool : Save to File

```yaml
Label: Save Report
Server: filesystem
Tool: write_file
Parameters:
  path: "./reports/{{input.topic}}-{{Date.now()}}.md"
  content: "{{format.formattedReport}}"
```

### 13. End Node

```json
{
  "status": "completed",
  "reportPath": "{{save.path}}",
  "sourcesAnalyzed": "{{state.scrapedContent.length}}",
  "summary": "{{report.response}}"
}
```

## 🎨 Résultat final

Le workflow génère un fichier markdown :

```markdown
---
title: Impact of AI on software development in 2024
date: 2024-01-15
author: AI Research Agent
---

# Executive Summary

AI is fundamentally transforming software development through...
[200 word summary]

## Introduction

### Context
The software development landscape in 2024 is experiencing...

### Research Scope
This report analyzes 3 authoritative sources...

## Key Findings

1. **AI-Assisted Coding**: Tools like GitHub Copilot have increased...
2. **Automated Testing**: AI-powered testing reduces...
3. **Code Review**: ML models now detect...

[etc.]
```

## 🚀 Améliorations possibles

### 1. Ajout de graphiques

```yaml
Agent Node:
  Generate chart data in JSON
  
MCP Tool Node:
  Server: chart-generator
  Tool: create_chart
```

### 2. Multi-langue

```yaml
Agent Node (final):
  Translate report to:
  - French
  - Spanish
  - German
```

### 3. Version PowerPoint

```yaml
MCP Tool Node:
  Server: presentation
  Tool: create_slides
  Parameters:
    content: "{{report.response}}"
    template: "professional"
```

## 🔑 Points clés

1. ✅ **Multi-agents** pour différentes tâches
2. ✅ **Loop** pour traiter plusieurs sources
3. ✅ **Transform** pour logique complexe
4. ✅ **Chain of thought** : research → analyze → compare → report

## ➡️ Prochaine étape

**[Tutoriel 6 : API automation avec webhooks →](06-api-automation.md)**

---

<div align="center">

**[← Tutoriel précédent](04-data-pipeline.md)** | **[Sommaire](README.md)** | **[Suivant →](06-api-automation.md)**

</div>

