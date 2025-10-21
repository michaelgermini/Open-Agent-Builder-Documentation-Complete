# Chapitre 1 : Introduction à React Flow

> React Flow est la bibliothèque qui permet de créer l'éditeur visuel de workflows.

## 🎯 Qu'est-ce que React Flow ?

**React Flow** est une bibliothèque React pour créer des **éditeurs de graphes interactifs** :
- 📊 Nodes et edges personnalisables
- 🖱️ Drag & drop natif
- 🔗 Connexions visuelles
- 🎨 Styling flexible
- ⚡ Performant (milliers de nodes)

**Site officiel** : [reactflow.dev](https://reactflow.dev)

## 🏗️ Installation

```bash
npm install reactflow
# ou
yarn add reactflow
```

## 📦 Imports essentiels

```typescript
import ReactFlow, {
  // Composants
  Background,
  Controls,
  MiniMap,
  
  // Hooks
  useNodesState,
  useEdgesState,
  useReactFlow,
  
  // Types
  Node,
  Edge,
  Connection,
  
  // Utilitaires
  addEdge,
  applyNodeChanges,
  applyEdgeChanges,
  
  // Enums
  Position,
  MarkerType
} from 'reactflow';

import 'reactflow/dist/style.css';  // ⚠️ Important !
```

## 🎨 Exemple basique

```typescript
// components/workflow/basic-flow.tsx
import { useState, useCallback } from 'react';
import ReactFlow, {
  useNodesState,
  useEdgesState,
  addEdge,
  Background,
  Controls
} from 'reactflow';
import 'reactflow/dist/style.css';

const initialNodes = [
  {
    id: '1',
    type: 'input',
    data: { label: 'Start' },
    position: { x: 250, y: 0 }
  },
  {
    id: '2',
    data: { label: 'Process' },
    position: { x: 250, y: 100 }
  },
  {
    id: '3',
    type: 'output',
    data: { label: 'End' },
    position: { x: 250, y: 200 }
  }
];

const initialEdges = [
  { id: 'e1-2', source: '1', target: '2' },
  { id: 'e2-3', source: '2', target: '3' }
];

export function BasicFlow() {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);
  
  const onConnect = useCallback((params) => {
    setEdges((eds) => addEdge(params, eds));
  }, [setEdges]);
  
  return (
    <div style={{ width: '100%', height: '600px' }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        onConnect={onConnect}
      >
        <Background />
        <Controls />
      </ReactFlow>
    </div>
  );
}
```

## 🧩 Concepts clés

### 1. Nodes (Nœuds)

```typescript
type Node = {
  id: string;              // Unique ID
  type?: string;           // Type de node (custom)
  position: { x: number; y: number };
  data: any;               // Données custom
  
  // Optionnels
  style?: CSSProperties;
  className?: string;
  selected?: boolean;
  draggable?: boolean;
  connectable?: boolean;
};
```

### 2. Edges (Arêtes)

```typescript
type Edge = {
  id: string;              // Unique ID
  source: string;          // Node source ID
  target: string;          // Node target ID
  
  // Optionnels
  type?: string;           // Type d'edge
  animated?: boolean;
  style?: CSSProperties;
  label?: string | ReactNode;
  markerEnd?: EdgeMarker;
};
```

### 3. Connections

```typescript
type Connection = {
  source: string;
  target: string;
  sourceHandle?: string | null;
  targetHandle?: string | null;
};
```

## 🎨 Types de nodes prédéfinis

React Flow fournit des types par défaut :

```typescript
// Input node (1 output)
{ type: 'input', ... }

// Default node (inputs et outputs)
{ type: 'default', ... }  // ou pas de type

// Output node (1 input)
{ type: 'output', ... }
```

## 🔧 Composants intégrés

### Background

```tsx
import { Background } from 'reactflow';

<ReactFlow>
  <Background
    variant="dots"  // "dots" | "lines" | "cross"
    gap={12}
    size={1}
    color="#f0f0f0"
  />
</ReactFlow>
```

### Controls

```tsx
import { Controls } from 'reactflow';

<ReactFlow>
  <Controls 
    showZoom={true}
    showFitView={true}
    showInteractive={true}
  />
</ReactFlow>
```

### MiniMap

```tsx
import { MiniMap } from 'reactflow';

<ReactFlow>
  <MiniMap
    nodeColor={(node) => {
      switch (node.type) {
        case 'start': return '#22c55e';
        case 'end': return '#ef4444';
        default: return '#3b82f6';
      }
    }}
    maskColor="rgba(0, 0, 0, 0.1)"
  />
</ReactFlow>
```

## 🎭 Gestion d'état

### useNodesState & useEdgesState

```typescript
import { useNodesState, useEdgesState } from 'reactflow';

function MyFlow() {
  // Gestion automatique des changements
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);
  
  // onNodesChange gère:
  // - Déplacement (drag)
  // - Sélection
  // - Suppression
  // - Dimension
  
  return (
    <ReactFlow
      nodes={nodes}
      edges={edges}
      onNodesChange={onNodesChange}
      onEdgesChange={onEdgesChange}
    />
  );
}
```

### Gestion manuelle (alternative)

```typescript
const [nodes, setNodes] = useState(initialNodes);

const onNodesChange = useCallback((changes) => {
  setNodes((nds) => applyNodeChanges(changes, nds));
}, []);
```

## 🖱️ Events disponibles

```typescript
<ReactFlow
  // Node events
  onNodeClick={(event, node) => console.log('Clicked', node)}
  onNodeDoubleClick={(event, node) => {}}
  onNodeDrag={(event, node) => {}}
  onNodeDragStart={(event, node) => {}}
  onNodeDragStop={(event, node) => {}}
  
  // Edge events
  onEdgeClick={(event, edge) => {}}
  onEdgeDoubleClick={(event, edge) => {}}
  
  // Connection events
  onConnect={(connection) => {}}
  onConnectStart={(event, { nodeId, handleType }) => {}}
  onConnectEnd={(event) => {}}
  
  // Pane events (canvas)
  onPaneClick={(event) => {}}
  onPaneContextMenu={(event) => {}}
  onPaneScroll={(event) => {}}
  
  // Selection
  onSelectionChange={({ nodes, edges }) => {}}
  
  // Init
  onInit={(reactFlowInstance) => {}}
/>
```

## 🎛️ Props importantes

```typescript
<ReactFlow
  // État
  nodes={nodes}
  edges={edges}
  
  // Callbacks de changement
  onNodesChange={onNodesChange}
  onEdgesChange={onEdgesChange}
  onConnect={onConnect}
  
  // Types custom
  nodeTypes={customNodeTypes}
  edgeTypes={customEdgeTypes}
  
  // Configuration
  defaultViewport={{ x: 0, y: 0, zoom: 1 }}
  minZoom={0.1}
  maxZoom={2}
  
  // Comportement
  nodesDraggable={true}
  nodesConnectable={true}
  elementsSelectable={true}
  
  // Snap to grid
  snapToGrid={true}
  snapGrid={[15, 15]}
  
  // Fit view
  fitView={true}
  fitViewOptions={{ padding: 0.2 }}
  
  // Attribution (peut être enlevé en version pro)
  proOptions={{ hideAttribution: false }}
/>
```

## 🎨 Styling

### Via className

```typescript
const nodes = [
  {
    id: '1',
    data: { label: 'Node' },
    position: { x: 0, y: 0 },
    className: 'my-custom-node'
  }
];

// CSS
.my-custom-node {
  background: #3b82f6;
  color: white;
  border: 2px solid #1e40af;
  border-radius: 8px;
  padding: 10px;
}
```

### Via style inline

```typescript
const nodes = [
  {
    id: '1',
    data: { label: 'Node' },
    position: { x: 0, y: 0 },
    style: {
      background: '#3b82f6',
      color: 'white',
      border: '2px solid #1e40af',
      borderRadius: '8px',
      padding: '10px'
    }
  }
];
```

## 🔧 Hook useReactFlow

```typescript
import { useReactFlow } from 'reactflow';

function MyComponent() {
  const reactFlowInstance = useReactFlow();
  
  // Méthodes utiles:
  const fitView = () => reactFlowInstance.fitView();
  const zoomIn = () => reactFlowInstance.zoomIn();
  const zoomOut = () => reactFlowInstance.zoomOut();
  const getNodes = () => reactFlowInstance.getNodes();
  const getEdges = () => reactFlowInstance.getEdges();
  const setViewport = (viewport) => reactFlowInstance.setViewport(viewport);
  
  return <button onClick={fitView}>Fit View</button>;
}
```

## 📊 Exemple complet

```typescript
// components/workflow/workflow-editor.tsx
import { useCallback } from 'react';
import ReactFlow, {
  Background,
  Controls,
  MiniMap,
  useNodesState,
  useEdgesState,
  addEdge,
  Connection,
  Edge
} from 'reactflow';
import 'reactflow/dist/style.css';

const initialNodes = [
  {
    id: 'start',
    type: 'input',
    data: { label: 'Start' },
    position: { x: 250, y: 0 },
    style: { background: '#22c55e', color: 'white' }
  },
  {
    id: 'process',
    data: { label: 'Process Data' },
    position: { x: 250, y: 100 }
  },
  {
    id: 'end',
    type: 'output',
    data: { label: 'End' },
    position: { x: 250, y: 200 },
    style: { background: '#ef4444', color: 'white' }
  }
];

const initialEdges = [
  { id: 'e1-2', source: 'start', target: 'process', animated: true },
  { id: 'e2-3', source: 'process', target: 'end' }
];

export function WorkflowEditor() {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);
  
  const onConnect = useCallback((connection: Connection) => {
    setEdges((eds) => addEdge(connection, eds));
  }, [setEdges]);
  
  const onNodeDoubleClick = useCallback((event: React.MouseEvent, node: Node) => {
    console.log('Double clicked node:', node);
    // Ouvrir config panel
  }, []);
  
  return (
    <div className="h-screen w-full">
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        onConnect={onConnect}
        onNodeDoubleClick={onNodeDoubleClick}
        fitView
        snapToGrid
        snapGrid={[15, 15]}
      >
        <Background variant="dots" />
        <Controls />
        <MiniMap />
      </ReactFlow>
    </div>
  );
}
```

## 🔑 Points clés

1. ✅ React Flow = **éditeur de graphes** pour React
2. ✅ **Nodes** = nœuds visuels personnalisables
3. ✅ **Edges** = connexions entre nodes
4. ✅ **useNodesState** / **useEdgesState** = gestion d'état simplifiée
5. ✅ **Components intégrés** : Background, Controls, MiniMap
6. ✅ **Events** riches pour interactivité
7. ✅ **Performant** avec des milliers de nodes

## ➡️ Prochaine étape

**[Chapitre 2 : Définir et connecter les nœuds →](02-nodes-connections.md)**

---

<div align="center">

**[← Sommaire](README.md)** | **[Suivant →](02-nodes-connections.md)**

</div>

