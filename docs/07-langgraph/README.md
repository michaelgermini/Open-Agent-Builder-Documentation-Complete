# Partie 7 : LangGraph et logique des agents

> Créez des agents IA complexes avec LangGraph : états, conditionnels, boucles et human-in-the-loop.

## 📋 Dans cette partie

1. [Qu'est-ce que LangGraph ?](01-langgraph-intro.md)
2. [Concept de graphe d'exécution et états persistants](02-graphs-states.md)
3. [Conditionnels, boucles et branches logiques](03-conditionals-loops.md)
4. [Interaction entre Agent node et LangGraph](04-agent-langgraph-interaction.md)
5. [Human-in-the-loop : User Approval node](05-human-in-the-loop.md)
6. [Cas pratique : pipeline de recherche + synthèse](06-research-pipeline.md)
7. [Implémenter un agent décisionnel avec LLM + MCP](07-decision-agent.md)
8. [Debugging et visualisation de graphe](08-debugging-visualization.md)

## 🎯 Objectifs

- ✅ Comprendre les graphes d'états avec LangGraph
- ✅ Implémenter de la logique conditionnelle
- ✅ Créer des boucles et cycles contrôlés
- ✅ Intégrer human-in-the-loop
- ✅ Débugger et visualiser les exécutions

## ⏱️ Temps estimé : 2 heures

## 🔄 LangGraph Concepts

### State Graph

```typescript
const graph = new StateGraph({
  channels: {
    messages: { value: (x, y) => x.concat(y) },
    scrapeResults: { value: (x, y) => y },
    currentStep: { value: (x, y) => y }
  }
});
```

### Conditional Edges

```typescript
graph.addConditionalEdge(
  "analyze",
  (state) => state.confidence > 0.8 ? "save" : "retry"
);
```

### Loops

```typescript
graph.addConditionalEdge(
  "scrape",
  (state) => {
    if (state.success) return "analyze";
    if (state.retries < 3) return "scrape"; // Loop
    return "error";
  }
);
```

## 📊 Exemple de graphe

```
    [Start]
       │
       ▼
    [Scrape]
       │
       ├─ success? ──→ [Analyze]
       │                   │
       │                   ▼
       │               [If confident?]
       │                ↙        ↘
       │            YES         NO
       │             │           │
       │             ▼           ▼
       │          [Save]      [Human Review]
       │                         │
       │                         ▼
       │                      [Save]
       │                         │
       └─ retry? ────┐           │
                     │           │
                     └───────────┘
                            │
                            ▼
                         [End]
```

## ➡️ Commencer

**[Chapitre 1 : Qu'est-ce que LangGraph ? →](01-langgraph-intro.md)**

---

<div align="center">

**[← Partie 6](../06-integrations/README.md)** | **[Accueil](../../README.md)** | **[Chapitre 1 →](01-langgraph-intro.md)**

</div>

