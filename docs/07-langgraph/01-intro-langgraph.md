# Chapitre 1 : Introduction à LangGraph

> LangGraph est le framework qui orchestre la logique d'exécution des agents.

## 🎯 Qu'est-ce que LangGraph ?

**LangGraph** est un framework pour construire des **applications multi-agents avec état** :
- 🔄 **Graphes d'exécution** : Workflows complexes
- 💾 **État persistant** : Mémoire entre les étapes
- 🔀 **Branches conditionnelles** : If/else, loops
- ⏸️ **Human-in-the-loop** : Validation humaine
- 🔁 **Checkpoints** : Reprendre l'exécution

**Repo officiel** : [github.com/langchain-ai/langgraph](https://github.com/langchain-ai/langgraph)

## 🏗️ Concepts clés

### 1. State (État)

L'état est partagé entre tous les nodes du graphe :

```typescript
interface WorkflowState {
  input: any;
  messages: Message[];
  currentNodeId: string;
  results: Record<string, any>;
  error?: string;
}
```

### 2. Nodes (Nœuds)

Chaque node est une fonction qui transforme l'état :

```typescript
async function agentNode(state: WorkflowState): Promise<WorkflowState> {
  // Appeler le LLM
  const result = await callLLM(state.input);
  
  // Retourner le nouvel état
  return {
    ...state,
    results: {
      ...state.results,
      agent: result
    }
  };
}
```

### 3. Edges (Arêtes)

Les edges définissent le flux d'exécution :

```typescript
// Edge simple
graph.addEdge('start', 'agent');

// Edge conditionnelle
graph.addConditionalEdge(
  'ifelse',
  (state) => state.results.condition ? 'true_branch' : 'false_branch',
  {
    true: 'true_branch',
    false: 'false_branch'
  }
);
```

## 📦 Installation

```bash
npm install @langchain/langgraph
npm install @langchain/core
```

## 🎨 Exemple basique

```typescript
import { StateGraph } from '@langchain/langgraph';

// 1. Définir l'état
interface MyState {
  input: string;
  output?: string;
}

// 2. Créer le graphe
const graph = new StateGraph<MyState>({
  channels: {
    input: null,
    output: null
  }
});

// 3. Ajouter des nodes
graph.addNode('process', async (state) => {
  return {
    ...state,
    output: `Processed: ${state.input}`
  };
});

// 4. Définir les edges
graph.setEntryPoint('process');
graph.setFinishPoint('process');

// 5. Compiler le graphe
const runnable = graph.compile();

// 6. Exécuter
const result = await runnable.invoke({
  input: 'Hello World'
});

console.log(result.output); // "Processed: Hello World"
```

## 🔄 Workflow complet

```typescript
import { StateGraph, END } from '@langchain/langgraph';

const workflow = new StateGraph<WorkflowState>({
  channels: {
    input: null,
    messages: [],
    results: {}
  }
});

// Nodes
workflow.addNode('start', (state) => ({
  ...state,
  messages: [...state.messages, { role: 'system', content: 'Starting' }]
}));

workflow.addNode('agent', async (state) => {
  const response = await callLLM(state.input);
  return {
    ...state,
    results: { ...state.results, agent: response }
  };
});

workflow.addNode('mcp_tool', async (state) => {
  const result = await executeMCPTool('search', { query: state.input });
  return {
    ...state,
    results: { ...state.results, search: result }
  };
});

workflow.addNode('end', (state) => ({
  ...state,
  messages: [...state.messages, { role: 'system', content: 'Done' }]
}));

// Edges
workflow.setEntryPoint('start');
workflow.addEdge('start', 'agent');
workflow.addEdge('agent', 'mcp_tool');
workflow.addEdge('mcp_tool', 'end');
workflow.addEdge('end', END);

// Compiler
const app = workflow.compile();

// Exécuter
const result = await app.invoke({ input: 'Search for AI trends' });
```

## 🔀 Branches conditionnelles

```typescript
// Node If/Else
workflow.addNode('check_condition', (state) => state);

workflow.addConditionalEdge(
  'check_condition',
  // Fonction de routage
  (state) => {
    return state.results.score > 0.5 ? 'high' : 'low';
  },
  // Mapping des branches
  {
    high: 'high_score_branch',
    low: 'low_score_branch'
  }
);

workflow.addNode('high_score_branch', async (state) => {
  // Traitement pour score élevé
  return { ...state, branch: 'high' };
});

workflow.addNode('low_score_branch', async (state) => {
  // Traitement pour score bas
  return { ...state, branch: 'low' };
});
```

## 🔁 Loops (Boucles)

```typescript
workflow.addNode('while_loop', (state) => {
  // Condition de boucle
  if (state.results.count < 5) {
    return { ...state, results: { ...state.results, count: state.results.count + 1 } };
  }
  return state;
});

// Edge conditionnelle pour loop
workflow.addConditionalEdge(
  'while_loop',
  (state) => state.results.count < 5 ? 'continue' : 'exit',
  {
    continue: 'while_loop',  // Re-boucler
    exit: 'next_node'        // Sortir
  }
);
```

## ⏸️ Human-in-the-Loop

```typescript
import { interrupt } from '@langchain/langgraph';

workflow.addNode('approval', async (state) => {
  // Demander approbation humaine
  await interrupt({
    type: 'approval',
    message: 'Please approve this action',
    data: state.results
  });
  
  // Continuer après approbation
  return { ...state, approved: true };
});

// Exécution avec gestion d'interruption
const result = await app.invoke(
  { input: 'Some action' },
  {
    onInterrupt: async (interrupt) => {
      // Attendre l'approbation de l'utilisateur
      const approved = await waitForUserApproval(interrupt);
      if (!approved) throw new Error('Action rejected');
    }
  }
);
```

## 💾 Checkpoints (Sauvegardes)

```typescript
import { MemorySaver } from '@langchain/langgraph';

// Avec sauvegarde en mémoire
const checkpointer = new MemorySaver();
const app = workflow.compile({ checkpointer });

// Exécuter avec thread ID
const result = await app.invoke(
  { input: 'Hello' },
  { configurable: { thread_id: 'conversation-1' } }
);

// Reprendre plus tard
const continued = await app.invoke(
  { input: 'Continue from before' },
  { configurable: { thread_id: 'conversation-1' } }
);
```

## 🔑 Points clés

1. ✅ **LangGraph** = orchestrateur de workflows avec état
2. ✅ **State** partagé entre tous les nodes
3. ✅ **Edges conditionnelles** pour branches
4. ✅ **Human-in-the-loop** pour validation
5. ✅ **Checkpoints** pour reprendre l'exécution

## ➡️ Prochaine étape

**[Chapitre 2 : Mapper React Flow vers LangGraph →](02-mapping-reactflow-langgraph.md)**

---

<div align="center">

**[← Sommaire](README.md)** | **[Suivant →](02-mapping-reactflow-langgraph.md)**

</div>

