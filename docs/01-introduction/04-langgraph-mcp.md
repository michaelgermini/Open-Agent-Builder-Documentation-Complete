# Chapitre 4 : Le rôle de LangGraph et MCP (Multi-Context Protocol)

> LangGraph orchestre les workflows IA avec états persistants, tandis que MCP unifie l'accès aux outils externes.

## 🎯 Vue d'ensemble

Dans Open Agent Builder, deux technologies clés travaillent ensemble :

```
┌─────────────────────────────────────────────┐
│         Open Agent Builder                  │
├─────────────────────────────────────────────┤
│                                             │
│  ┌──────────────┐      ┌──────────────┐    │
│  │  LangGraph   │      │     MCP      │    │
│  │              │      │              │    │
│  │ Orchestration│◀────▶│ Integrations │    │
│  │  + States    │      │   + Tools    │    │
│  └──────────────┘      └──────────────┘    │
│         │                      │            │
└─────────┼──────────────────────┼────────────┘
          │                      │
          ▼                      ▼
   [Workflow Logic]      [External Tools]
   • Conditionals        • Firecrawl
   • Loops               • APIs
   • Human-in-loop       • Databases
   • State management    • LLMs
```

## 📊 LangGraph : L'orchestrateur de workflows

### Qu'est-ce que LangGraph ?

**LangGraph** est un framework développé par LangChain pour créer des **applications IA avec états** sous forme de graphes.

**Analogie** : Pensez à LangGraph comme un **chef d'orchestre** qui :
- Lit la partition (votre workflow)
- Coordonne les musiciens (les nodes)
- Gère le timing et les transitions
- Maintient l'harmonie (état cohérent)

### Architecture conceptuelle

```typescript
// Représentation interne d'un workflow LangGraph
const graph = new StateGraph({
  // Définition des états
  channels: {
    messages: { value: (x, y) => x.concat(y) },
    scrapeResults: { value: (x, y) => y },
    currentStep: { value: (x, y) => y }
  }
});

// Ajout des nodes
graph.addNode("scrape", scrapingFunction);
graph.addNode("analyze", analysisFunction);
graph.addNode("decide", decisionFunction);

// Définition des edges (flux)
graph.addEdge("scrape", "analyze");
graph.addConditionalEdge(
  "analyze",
  (state) => state.confidence > 0.8 ? "save" : "retry"
);
```

### Concepts clés de LangGraph

#### 1. **State Management** (Gestion des états)

**Problème traditionnel** :
```python
# Variables globales fragiles
result1 = scrape()
result2 = analyze(result1)
result3 = transform(result2)
# Difficile de tracer, debugger, reprendre
```

**Solution LangGraph** :
```typescript
// État persistant et traçable
State = {
  scrapeResult: "...",
  analysisResult: "...",
  confidence: 0.85,
  step: "analyze",
  history: [...]
}
// Chaque node lit et met à jour l'état
```

**Avantages** :
- ✅ **Traçabilité** : Historique complet des états
- ✅ **Reprise** : Reprendre après erreur
- ✅ **Debugging** : Voir l'état à chaque étape
- ✅ **Time-travel** : Revenir à un état antérieur

#### 2. **Conditional Edges** (Branchements conditionnels)

```typescript
// Exemple: Boucle de retry
graph.addConditionalEdge("scrape", (state) => {
  if (state.success) return "analyze";
  if (state.retries < 3) return "scrape"; // Retry
  return "error"; // Échec final
});
```

**Visualisation** :
```
    [Scrape]
       │
       ├─ success? ─────→ [Analyze]
       │
       ├─ retry? ────┐
       │             │
       └─ failure? ──→ [Error]
                     │
                     └─ (loop back)
```

#### 3. **Human-in-the-Loop**

```typescript
// Attendre validation humaine
graph.addNode("requireApproval", async (state) => {
  // Pause l'exécution
  await waitForHumanApproval(state);
  return state;
});
```

**Use case** : Validation d'actions critiques (envoi email, paiement, etc.)

#### 4. **Streaming & Real-time Updates**

```typescript
// Streaming des états en temps réel
const stream = graph.stream(initialState);

for await (const state of stream) {
  console.log("Current step:", state.currentStep);
  // Mise à jour UI en temps réel
}
```

### LangGraph vs Alternatives

| Framework | Type | Use Case | Avantage |
|-----------|------|----------|----------|
| **LangGraph** | Stateful graphs | Workflows IA complexes | États + conditions |
| LangChain | Chains | Pipelines IA simples | Simplicité |
| Airflow | DAGs | Data pipelines | Scale data engineering |
| n8n | Visual automation | Intégrations | UI no-code |
| Temporal | Workflows | Systèmes distribués | Durabilité extrême |

**Pourquoi LangGraph pour Open Agent Builder ?** :
1. ✅ Conçu **spécifiquement pour l'IA**
2. ✅ Gestion d'**états complexes**
3. ✅ **Conditionnels et boucles** natives
4. ✅ **Streaming** intégré
5. ✅ Écosystème **LangChain**

## 🔧 MCP : Le pont vers les outils externes

### Qu'est-ce que MCP ?

**MCP (Multi-Context Protocol)** est un protocole standardisé pour connecter des LLMs à des **outils externes** (APIs, bases de données, services).

**Analogie** : MCP est comme **USB** pour l'IA :
- Standard unifié
- Plug & play
- Compatible multi-outils

### Architecture MCP

```
┌──────────────────────────────────────────┐
│           LLM (Claude, GPT)              │
└─────────────────┬────────────────────────┘
                  │
         ┌────────▼────────┐
         │   MCP Protocol  │  ← Standard interface
         └────────┬────────┘
                  │
      ┌───────────┼───────────┐
      │           │           │
      ▼           ▼           ▼
┌──────────┐ ┌──────────┐ ┌──────────┐
│Firecrawl │ │ Database │ │  Email   │
│  Server  │ │  Server  │ │  Server  │
└──────────┘ └──────────┘ └──────────┘
```

### Anatomie d'un MCP Server

```typescript
// Exemple: MCP Server Firecrawl
const mcpServer = {
  name: "firecrawl",
  version: "1.0.0",
  
  tools: [
    {
      name: "scrape",
      description: "Scrape a single URL",
      inputSchema: {
        type: "object",
        properties: {
          url: { type: "string" },
          formats: { type: "array" }
        }
      },
      handler: async (input) => {
        const result = await firecrawl.scrape(input);
        return result;
      }
    },
    {
      name: "search",
      description: "Search and scrape results",
      inputSchema: { /* ... */ },
      handler: async (input) => { /* ... */ }
    }
  ]
};
```

### MCP dans Open Agent Builder

#### 1. **MCP Tool Node**

```
┌────────────────────────────────┐
│      MCP Tool Node             │
├────────────────────────────────┤
│ Server: [Firecrawl]            │
│                                │
│ Tool: [scrape]                 │
│                                │
│ Parameters:                    │
│  • url: {{input.url}}          │
│  • formats: ["markdown"]       │
└────────────────────────────────┘
```

**Le node MCP** :
1. Sélectionne le serveur MCP (ex: Firecrawl)
2. Choisit l'outil (ex: scrape, search, crawl)
3. Configure les paramètres
4. Exécute via le protocole MCP
5. Retourne le résultat au workflow

#### 2. **MCP Servers disponibles**

| MCP Server | Outils | Description |
|------------|--------|-------------|
| **Firecrawl** | scrape, search, crawl | Web scraping intelligent |
| **Database** | query, insert, update | Accès bases de données |
| **Email** | send, read | Envoi/lecture emails |
| **Slack** | post, read | Intégration Slack |
| **Custom** | ... | Vos propres MCP servers |

#### 3. **Création d'un MCP Server custom**

```typescript
// my-custom-mcp-server.ts
export const myServer = createMCPServer({
  name: "my-api",
  tools: [
    {
      name: "getData",
      description: "Fetch data from my API",
      inputSchema: z.object({
        endpoint: z.string(),
        params: z.record(z.any())
      }),
      handler: async ({ endpoint, params }) => {
        const response = await fetch(`https://api.me/${endpoint}`, {
          method: "POST",
          body: JSON.stringify(params)
        });
        return response.json();
      }
    }
  ]
});
```

**Puis l'utiliser dans Open Agent Builder** :
```
[MCP Tool Node]
  Server: my-api
  Tool: getData
  Params: { endpoint: "users", params: {...} }
```

### Avantages de MCP

1. **Standardisation**
   - Une seule manière de connecter des outils
   - Réutilisable entre projets

2. **Découvrabilité**
   - Les LLMs connaissent automatiquement les outils disponibles
   - Descriptions et schémas intégrés

3. **Sécurité**
   - Validation des inputs via schémas
   - Isolation des permissions par serveur

4. **Évolutivité**
   - Ajouter un nouvel outil = créer un MCP server
   - Pas de modification du cœur du système

## 🤝 LangGraph + MCP : Synergie

### Comment ils travaillent ensemble

```typescript
// Workflow Open Agent Builder (conceptuel)
const workflow = {
  nodes: [
    {
      type: "mcp_tool", // ← MCP
      server: "firecrawl",
      tool: "scrape",
      params: { url: "https://example.com" }
    },
    {
      type: "agent", // ← LangGraph
      llm: "claude",
      prompt: "Analyze this content: {{previous.output}}"
    },
    {
      type: "mcp_tool", // ← MCP
      server: "database",
      tool: "insert",
      params: { table: "results", data: "{{previous.output}}" }
    }
  ]
};

// LangGraph orchestre l'exécution
const graph = new LangGraph(workflow);
const result = await graph.execute();
```

### Exemple concret : Pipeline de veille

```
┌────────────────────────────────────────────┐
│  Workflow: Competitive Intelligence        │
├────────────────────────────────────────────┤
│                                            │
│  [Start]                                   │
│     ↓                                      │
│  [MCP: Firecrawl Search]  ← MCP Tool       │
│     ↓                                      │
│  [For Each Result]  ← LangGraph Loop       │
│     ↓                                      │
│  [MCP: Firecrawl Scrape]  ← MCP Tool       │
│     ↓                                      │
│  [Agent: Analyze]  ← LangGraph + LLM       │
│     ↓                                      │
│  [Transform: Structure]  ← LangGraph       │
│     ↓                                      │
│  [MCP: Database Save]  ← MCP Tool          │
│     ↓                                      │
│  [End]                                     │
└────────────────────────────────────────────┘
```

**Rôles** :
- **MCP** : Exécute les actions concrètes (scrape, save)
- **LangGraph** : Orchestre le flux, gère les boucles et conditions

## 🎓 Cas d'usage avancés

### 1. Retry avec backoff (LangGraph)

```typescript
graph.addConditionalEdge("mcp_scrape", (state) => {
  if (state.success) return "analyze";
  
  const waitTime = Math.pow(2, state.retries) * 1000;
  setTimeout(() => {}, waitTime); // Exponential backoff
  
  return state.retries < 5 ? "mcp_scrape" : "error";
});
```

### 2. Human approval pour actions critiques

```typescript
graph.addNode("mcp_send_email", async (state) => {
  // Pause et attendre approbation humaine
  if (!state.approved) {
    state.status = "waiting_approval";
    return state; // Pause workflow
  }
  
  // Exécuter via MCP
  await mcpClient.call("email", "send", state.emailData);
  return state;
});
```

### 3. Parallel execution de plusieurs MCP tools

```typescript
// LangGraph supporte l'exécution parallèle
graph.addNode("parallel_scrape", async (state) => {
  const urls = state.urls;
  
  // Scraper plusieurs URLs en parallèle via MCP
  const results = await Promise.all(
    urls.map(url => 
      mcpClient.call("firecrawl", "scrape", { url })
    )
  );
  
  return { ...state, scrapeResults: results };
});
```

## 🔮 Évolutions futures

### LangGraph
- ✨ Visualisation graphique en temps réel
- ✨ Time-travel debugging
- ✨ Optimisation automatique des graphes
- ✨ Distributed execution

### MCP
- ✨ MCP marketplace (bibliothèque de servers)
- ✨ Auto-discovery de tools
- ✨ MCP-to-OpenAPI bridge
- ✨ MCP v2 avec streaming natif

## 🔑 Points clés à retenir

1. ✅ **LangGraph** orchestre les workflows IA avec gestion d'états persistants
2. ✅ **MCP** standardise l'intégration d'outils externes (Firecrawl, DBs, APIs)
3. ✅ LangGraph gère : conditionnels, boucles, human-in-the-loop, streaming
4. ✅ MCP permet : plug & play d'outils, découvrabilité, sécurité
5. ✅ **Synergie** : LangGraph orchestre, MCP exécute les actions concrètes
6. ✅ Open Agent Builder **abstrait cette complexité** via nodes visuels

## ➡️ Prochaine étape

Maintenant que vous comprenez l'architecture technique, découvrez des **cas d'usage concrets** pour voir comment tout s'articule en pratique.

**[Chapitre 5 : Cas d'usage : automatisation, scraping, agents IA →](05-cas-usage.md)**

---

<div align="center">

**[← Chapitre précédent](03-architecture-nocode.md)** | **[Sommaire](README.md)** | **[Suivant →](05-cas-usage.md)**

</div>

