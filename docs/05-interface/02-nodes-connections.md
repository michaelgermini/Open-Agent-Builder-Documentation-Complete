# Chapitre 2 : Définir et connecter les nœuds

> Créez des nodes personnalisés et gérez les connexions entre eux.

## 🎯 Objectif

- 🎨 Créer des nodes visuels personnalisés
- 🔗 Gérer les handles (points de connexion)
- ✅ Valider les connexions
- 🎭 Styler les nodes selon leur type

## 🧩 Créer un node personnalisé

### Structure d'un custom node

```typescript
// components/nodes/custom-node.tsx
import { memo } from 'react';
import { Handle, Position, NodeProps } from 'reactflow';

export const CustomNode = memo(({ data, selected }: NodeProps) => {
  return (
    <div 
      className={`
        px-4 py-2 rounded-lg border-2 shadow-lg
        ${selected ? 'border-blue-500' : 'border-gray-300'}
        bg-white
      `}
    >
      {/* Header */}
      <div className="font-semibold text-sm mb-1">
        {data.label}
      </div>
      
      {/* Content */}
      <div className="text-xs text-gray-600">
        {data.description}
      </div>
      
      {/* Input Handle (gauche) */}
      <Handle
        type="target"
        position={Position.Left}
        id="input"
        className="w-3 h-3 bg-blue-500"
      />
      
      {/* Output Handle (droite) */}
      <Handle
        type="source"
        position={Position.Right}
        id="output"
        className="w-3 h-3 bg-green-500"
      />
    </div>
  );
});

CustomNode.displayName = 'CustomNode';
```

### Enregistrer les types de nodes

```typescript
// lib/react-flow/node-types.ts
import { StartNode } from '@/components/nodes/start-node';
import { EndNode } from '@/components/nodes/end-node';
import { AgentNode } from '@/components/nodes/agent-node';

export const nodeTypes = {
  start: StartNode,
  end: EndNode,
  agent: AgentNode,
  // ... autres types
};

// Utilisation dans ReactFlow
<ReactFlow
  nodeTypes={nodeTypes}
  nodes={nodes}
  edges={edges}
/>
```

## 🔗 Handles (Points de connexion)

### Types de handles

```typescript
// Target = Input (reçoit des connexions)
<Handle
  type="target"
  position={Position.Left}
  id="input-1"
/>

// Source = Output (envoie des connexions)
<Handle
  type="source"
  position={Position.Right}
  id="output-1"
/>
```

### Positions disponibles

```typescript
import { Position } from 'reactflow';

Position.Top     // Haut
Position.Right   // Droite
Position.Bottom  // Bas
Position.Left    // Gauche
```

### Multiple handles

```typescript
// Node avec 2 outputs (If/Else)
export const IfElseNode = ({ data }: NodeProps) => {
  return (
    <div>
      {/* Input */}
      <Handle type="target" position={Position.Left} id="input" />
      
      {/* Output TRUE */}
      <Handle 
        type="source" 
        position={Position.Right} 
        id="true"
        style={{ top: '30%' }}
      />
      
      {/* Output FALSE */}
      <Handle 
        type="source" 
        position={Position.Right} 
        id="false"
        style={{ top: '70%' }}
      />
    </div>
  );
};
```

## 🔗 Gérer les connexions

### onConnect callback

```typescript
import { useCallback } from 'react';
import { addEdge, Connection } from 'reactflow';

function WorkflowCanvas() {
  const [edges, setEdges] = useEdgesState([]);
  
  const onConnect = useCallback((connection: Connection) => {
    // Ajouter l'edge
    setEdges((eds) => addEdge(connection, eds));
    
    // Log pour debug
    console.log('Connected:', connection);
  }, [setEdges]);
  
  return (
    <ReactFlow
      edges={edges}
      onConnect={onConnect}
    />
  );
}
```

### Valider les connexions

```typescript
const isValidConnection = useCallback((connection: Connection) => {
  const { source, target, sourceHandle, targetHandle } = connection;
  
  // 1. Pas de self-connection
  if (source === target) {
    return false;
  }
  
  // 2. End node ne peut pas être source
  const sourceNode = nodes.find(n => n.id === source);
  if (sourceNode?.type === 'end') {
    return false;
  }
  
  // 3. Start node ne peut pas être target
  const targetNode = nodes.find(n => n.id === target);
  if (targetNode?.type === 'start') {
    return false;
  }
  
  // 4. Pas de connexion duplicate
  const isDuplicate = edges.some(edge =>
    edge.source === source &&
    edge.target === target &&
    edge.sourceHandle === sourceHandle &&
    edge.targetHandle === targetHandle
  );
  
  if (isDuplicate) {
    return false;
  }
  
  return true;
}, [nodes, edges]);

<ReactFlow
  isValidConnection={isValidConnection}
  onConnect={onConnect}
/>
```

## 🎨 Styling avancé des nodes

### Classe conditionnelle selon type

```typescript
export const WorkflowNode = ({ data, type, selected }: NodeProps) => {
  const getNodeColor = () => {
    switch (type) {
      case 'start': return 'bg-green-500';
      case 'end': return 'bg-red-500';
      case 'agent': return 'bg-blue-500';
      case 'mcp_tool': return 'bg-orange-500';
      default: return 'bg-gray-500';
    }
  };
  
  return (
    <div className={cn(
      'px-4 py-2 rounded-lg shadow-lg text-white',
      getNodeColor(),
      selected && 'ring-4 ring-white'
    )}>
      {data.label}
    </div>
  );
};
```

### Badges et icônes

```typescript
import { Bot, Zap, Settings } from 'lucide-react';

export const AgentNode = ({ data }: NodeProps) => {
  return (
    <div className="bg-blue-500 text-white p-3 rounded-lg">
      {/* Header avec icône */}
      <div className="flex items-center gap-2 mb-2">
        <Bot className="w-4 h-4" />
        <span className="font-semibold">{data.label}</span>
      </div>
      
      {/* Badge du modèle */}
      <div className="text-xs bg-blue-600 px-2 py-1 rounded">
        {data.config.model}
      </div>
      
      {/* Temperature indicator */}
      <div className="text-xs mt-1 opacity-90">
        🌡️ {data.config.temperature}
      </div>
    </div>
  );
};
```

## 🔄 Ajouter des nodes dynamiquement

### Drag & drop depuis sidebar

```typescript
// components/workflow/workflow-sidebar.tsx
const onDragStart = (event: React.DragEvent, nodeType: string) => {
  event.dataTransfer.setData('application/reactflow', nodeType);
  event.dataTransfer.effectAllowed = 'move';
};

<div 
  draggable 
  onDragStart={(e) => onDragStart(e, 'agent')}
  className="cursor-move"
>
  Agent Node
</div>

// components/workflow/workflow-canvas.tsx
const onDrop = useCallback((event: React.DragEvent) => {
  event.preventDefault();
  
  const type = event.dataTransfer.getData('application/reactflow');
  const position = reactFlowInstance.screenToFlowPosition({
    x: event.clientX,
    y: event.clientY
  });
  
  const newNode = {
    id: `${type}-${Date.now()}`,
    type,
    position,
    data: { label: `${type} node` }
  };
  
  setNodes((nds) => [...nds, newNode]);
}, [reactFlowInstance]);

const onDragOver = useCallback((event: React.DragEvent) => {
  event.preventDefault();
  event.dataTransfer.dropEffect = 'move';
}, []);

<ReactFlow
  onDrop={onDrop}
  onDragOver={onDragOver}
/>
```

## 🔑 Points clés

1. ✅ Nodes personnalisés = composants React
2. ✅ **Handles** = points de connexion (target/source)
3. ✅ **isValidConnection** pour validation
4. ✅ **Drag & drop** depuis sidebar
5. ✅ **Styling** conditionnel selon type/état

## ➡️ Prochaine étape

**[Chapitre 3 : Gestion du drag & drop →](03-drag-drop.md)**

---

<div align="center">

**[← Chapitre précédent](01-react-flow-intro.md)** | **[Sommaire](README.md)** | **[Suivant →](03-drag-drop.md)**

</div>

