# Chapitre 2 : Mapper React Flow vers LangGraph

> Comment transformer un workflow visuel en graphe LangGraph exécutable.

## 🎯 Principe de conversion

```
React Flow (UI)  →  Convex (Data)  →  LangGraph (Execution)
```

## 🔄 Conversion Node → LangGraph Node

```typescript
// convex/lib/convert-to-langgraph.ts
import { StateGraph } from '@langchain/langgraph';

export function convertWorkflowToLangGraph(
  nodes: Node[],
  edges: Edge[]
): StateGraph {
  const graph = new StateGraph<WorkflowState>({
    channels: {
      input: null,
      results: {},
      currentNodeId: null
    }
  });
  
  // 1. Ajouter tous les nodes
  nodes.forEach(node => {
    graph.addNode(node.id, createNodeFunction(node));
  });
  
  // 2. Ajouter tous les edges
  edges.forEach(edge => {
    const sourceNode = nodes.find(n => n.id === edge.source);
    
    // Edge conditionnelle (If/Else, While)
    if (sourceNode?.type === 'if_else' || sourceNode?.type === 'while_loop') {
      graph.addConditionalEdge(
        edge.source,
        (state) => evaluateCondition(sourceNode, state),
        getConditionalMapping(sourceNode, edges)
      );
    } else {
      // Edge simple
      graph.addEdge(edge.source, edge.target);
    }
  });
  
  // 3. Définir entry point
  const startNode = nodes.find(n => n.type === 'start');
  if (startNode) {
    graph.setEntryPoint(startNode.id);
  }
  
  return graph;
}
```

## 🎨 Créer les fonctions de nodes

```typescript
function createNodeFunction(node: Node) {
  return async (state: WorkflowState) => {
    switch (node.type) {
      case 'start':
        return executeStartNode(node, state);
      
      case 'agent':
        return executeAgentNode(node, state);
      
      case 'mcp_tool':
        return executeMCPToolNode(node, state);
      
      case 'transform':
        return executeTransformNode(node, state);
      
      case 'if_else':
        return executeIfElseNode(node, state);
      
      case 'while_loop':
        return executeWhileLoopNode(node, state);
      
      case 'user_approval':
        return executeUserApprovalNode(node, state);
      
      case 'end':
        return executeEndNode(node, state);
      
      default:
        throw new Error(`Unknown node type: ${node.type}`);
    }
  };
}
```

## 📊 Exemple complet de conversion

### Workflow React Flow

```typescript
const reactFlowWorkflow = {
  nodes: [
    { id: '1', type: 'start', data: { input: 'Hello' } },
    { id: '2', type: 'agent', data: { config: { model: 'claude' } } },
    { id: '3', type: 'mcp_tool', data: { server: 'firecrawl', tool: 'search' } },
    { id: '4', type: 'end', data: {} }
  ],
  edges: [
    { id: 'e1-2', source: '1', target: '2' },
    { id: 'e2-3', source: '2', target: '3' },
    { id: 'e3-4', source: '3', target: '4' }
  ]
};
```

### LangGraph généré

```typescript
const langGraph = convertWorkflowToLangGraph(
  reactFlowWorkflow.nodes,
  reactFlowWorkflow.edges
);

// Équivaut à:
const graph = new StateGraph<WorkflowState>({});

graph.addNode('1', async (state) => ({
  ...state,
  input: 'Hello'
}));

graph.addNode('2', async (state) => {
  const response = await callClaude(state.input);
  return {
    ...state,
    results: { ...state.results, agent: response }
  };
});

graph.addNode('3', async (state) => {
  const result = await firecrawl.search({ query: state.results.agent });
  return {
    ...state,
    results: { ...state.results, search: result }
  };
});

graph.addNode('4', (state) => state);

graph.setEntryPoint('1');
graph.addEdge('1', '2');
graph.addEdge('2', '3');
graph.addEdge('3', '4');
graph.addEdge('4', END);
```

## 🔀 Gérer les branches conditionnelles

### If/Else Node

```typescript
// React Flow
{
  id: 'if1',
  type: 'if_else',
  data: {
    condition: '{{score}} > 0.5'
  }
}

// LangGraph
graph.addConditionalEdge(
  'if1',
  (state) => {
    const score = resolveTemplate('{{score}}', state);
    return score > 0.5 ? 'true' : 'false';
  },
  {
    true: 'true_branch_node',
    false: 'false_branch_node'
  }
);
```

### While Loop

```typescript
// React Flow
{
  id: 'loop1',
  type: 'while_loop',
  data: {
    condition: '{{count}} < 5',
    maxIterations: 10
  }
}

// LangGraph
graph.addConditionalEdge(
  'loop1',
  (state) => {
    const count = resolveTemplate('{{count}}', state);
    const iterations = state.loopIterations?.loop1 || 0;
    
    if (iterations >= 10) return 'exit';
    if (count < 5) return 'continue';
    return 'exit';
  },
  {
    continue: 'loop_body_node',
    exit: 'after_loop_node'
  }
);
```

## 🔑 Points clés

1. ✅ **Conversion automatique** React Flow → LangGraph
2. ✅ **Mapping des types** de nodes
3. ✅ **Edges conditionnelles** pour If/Else et While
4. ✅ **État partagé** entre tous les nodes

## ➡️ Prochaine étape

**[Chapitre 3 : Exécuter un workflow →](03-execute-workflow.md)**

---

<div align="center">

**[← Chapitre précédent](01-intro-langgraph.md)** | **[Sommaire](README.md)** | **[Suivant →](03-execute-workflow.md)**

</div>

