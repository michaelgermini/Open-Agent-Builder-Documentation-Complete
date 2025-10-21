# Chapitre 3 : Gestion du drag & drop

> Implémentez un système de drag & drop fluide pour ajouter des nodes.

## 🎯 Système complet de drag & drop

### Sidebar avec nodes disponibles

```typescript
// components/workflow/node-palette.tsx
const NODE_TYPES = [
  { type: 'start', label: 'Start', icon: Zap, color: 'green' },
  { type: 'agent', label: 'Agent', icon: Bot, color: 'blue' },
  { type: 'mcp_tool', label: 'MCP Tool', icon: Wrench, color: 'orange' },
  { type: 'end', label: 'End', icon: CheckCircle, color: 'red' }
];

export function NodePalette() {
  const onDragStart = (event: React.DragEvent, nodeType: string) => {
    event.dataTransfer.setData('application/reactflow', nodeType);
    event.dataTransfer.effectAllowed = 'move';
  };
  
  return (
    <div className="w-64 bg-gray-50 p-4 border-r">
      <h3 className="font-semibold mb-4">Nodes</h3>
      <div className="space-y-2">
        {NODE_TYPES.map(({ type, label, icon: Icon, color }) => (
          <div
            key={type}
            draggable
            onDragStart={(e) => onDragStart(e, type)}
            className={cn(
              "flex items-center gap-2 p-3 rounded-lg cursor-move",
              "border-2 border-dashed hover:border-solid",
              `border-${color}-300 bg-${color}-50`
            )}
          >
            <Icon className="w-5 h-5" />
            <span>{label}</span>
          </div>
        ))}
      </div>
    </div>
  );
}
```

### Canvas avec drop zone

```typescript
// components/workflow/workflow-canvas.tsx
import { useReactFlow } from 'reactflow';

export function WorkflowCanvas() {
  const reactFlowInstance = useReactFlow();
  const [nodes, setNodes, onNodesChange] = useNodesState([]);
  
  const onDrop = useCallback((event: React.DragEvent) => {
    event.preventDefault();
    
    const type = event.dataTransfer.getData('application/reactflow');
    
    if (!type) return;
    
    // Convertir coordonnées écran → flow
    const position = reactFlowInstance.screenToFlowPosition({
      x: event.clientX,
      y: event.clientY
    });
    
    // Créer le nouveau node
    const newNode = {
      id: `${type}-${Date.now()}`,
      type,
      position,
      data: {
        label: `${type} node`,
        config: getDefaultConfig(type)
      }
    };
    
    setNodes((nds) => [...nds, newNode]);
  }, [reactFlowInstance, setNodes]);
  
  const onDragOver = useCallback((event: React.DragEvent) => {
    event.preventDefault();
    event.dataTransfer.dropEffect = 'move';
  }, []);
  
  return (
    <ReactFlow
      nodes={nodes}
      onNodesChange={onNodesChange}
      onDrop={onDrop}
      onDragOver={onDragOver}
    />
  );
}
```

## 🔑 Points clés

1. ✅ **onDragStart** : stocker le type dans dataTransfer
2. ✅ **onDrop** : créer le node à la position du drop
3. ✅ **screenToFlowPosition** : convertir coordonnées
4. ✅ **onDragOver** : permettre le drop

## ➡️ Prochaine étape

**[Chapitre 4 : Configuration des edges →](04-edges-validation.md)**

---

<div align="center">

**[← Chapitre précédent](02-nodes-connections.md)** | **[Sommaire](README.md)** | **[Suivant →](04-edges-validation.md)**

</div>

