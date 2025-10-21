# Chapitre 8 : Étendre l'interface : composants personnalisés

> Créez des composants réutilisables pour enrichir l'interface.

## 🧩 Composants utiles

### 1. Node Toolbar (actions contextuelles)

```typescript
// components/workflow/node-toolbar.tsx
import { NodeToolbar, Position } from 'reactflow';
import { Button } from '@/components/ui/button';
import { Copy, Trash2, Settings } from 'lucide-react';

export function CustomNodeToolbar({ nodeId }: { nodeId: string }) {
  return (
    <NodeToolbar
      nodeId={nodeId}
      position={Position.Top}
      className="flex gap-1 bg-white rounded shadow-lg p-1"
    >
      <Button size="icon" variant="ghost" onClick={() => handleCopy(nodeId)}>
        <Copy className="w-4 h-4" />
      </Button>
      
      <Button size="icon" variant="ghost" onClick={() => handleConfig(nodeId)}>
        <Settings className="w-4 h-4" />
      </Button>
      
      <Button size="icon" variant="ghost" onClick={() => handleDelete(nodeId)}>
        <Trash2 className="w-4 h-4" />
      </Button>
    </NodeToolbar>
  );
}
```

### 2. Minimap personnalisée

```typescript
import { MiniMap } from 'reactflow';

<MiniMap
  nodeColor={(node) => {
    const colors = {
      start: '#22c55e',
      end: '#ef4444',
      agent: '#3b82f6',
      default: '#gray-400'
    };
    return colors[node.type] || colors.default;
  }}
  maskColor="rgba(0, 0, 0, 0.1)"
  style={{
    backgroundColor: '#f9fafb',
    border: '1px solid #e5e7eb'
  }}
/>
```

### 3. Zoom controls personnalisés

```typescript
// components/workflow/custom-controls.tsx
import { useReactFlow } from 'reactflow';
import { Button } from '@/components/ui/button';
import { ZoomIn, ZoomOut, Maximize } from 'lucide-react';

export function CustomControls() {
  const { zoomIn, zoomOut, fitView } = useReactFlow();
  
  return (
    <div className="absolute bottom-4 right-4 flex gap-2">
      <Button onClick={() => zoomIn()} size="icon">
        <ZoomIn className="w-4 h-4" />
      </Button>
      
      <Button onClick={() => zoomOut()} size="icon">
        <ZoomOut className="w-4 h-4" />
      </Button>
      
      <Button onClick={() => fitView()} size="icon">
        <Maximize className="w-4 h-4" />
      </Button>
    </div>
  );
}
```

### 4. Contextual menu (clic droit)

```typescript
// components/workflow/context-menu.tsx
import {
  ContextMenu,
  ContextMenuContent,
  ContextMenuItem,
  ContextMenuTrigger
} from '@/components/ui/context-menu';

export function NodeContextMenu({ children, nodeId }: Props) {
  return (
    <ContextMenu>
      <ContextMenuTrigger>{children}</ContextMenuTrigger>
      
      <ContextMenuContent>
        <ContextMenuItem onClick={() => handleCopy(nodeId)}>
          Copy
        </ContextMenuItem>
        
        <ContextMenuItem onClick={() => handleDuplicate(nodeId)}>
          Duplicate
        </ContextMenuItem>
        
        <ContextMenuItem onClick={() => handleDelete(nodeId)}>
          Delete
        </ContextMenuItem>
      </ContextMenuContent>
    </ContextMenu>
  );
}
```

### 5. Execution visualizer

```typescript
// components/workflow/execution-visualizer.tsx
export function ExecutionVisualizer({ execution }: Props) {
  const [executedNodes, setExecutedNodes] = useState<string[]>([]);
  
  useEffect(() => {
    // Animer l'exécution
    execution.nodes.forEach((node, index) => {
      setTimeout(() => {
        setExecutedNodes(prev => [...prev, node.id]);
      }, index * 500);
    });
  }, [execution]);
  
  return (
    <ReactFlow
      nodes={nodes.map(node => ({
        ...node,
        className: executedNodes.includes(node.id)
          ? 'animated-pulse bg-green-100'
          : ''
      }))}
    />
  );
}
```

## 🎨 Layout complet

```typescript
// app/workflows/[id]/page.tsx
export default function WorkflowEditorPage({ params }: Props) {
  return (
    <div className="h-screen flex flex-col">
      {/* Toolbar */}
      <WorkflowToolbar />
      
      <div className="flex-1 flex">
        {/* Sidebar gauche - Palette de nodes */}
        <NodePalette />
        
        {/* Canvas central */}
        <div className="flex-1 relative">
          <ReactFlowProvider>
            <WorkflowCanvas workflowId={params.id} />
          </ReactFlowProvider>
        </div>
        
        {/* Sidebar droite - Config panel */}
        <NodeConfigPanel />
      </div>
      
      {/* Footer - Execution logs */}
      <ExecutionLogs />
    </div>
  );
}
```

## 🔑 Points clés

1. ✅ **NodeToolbar** pour actions contextuelles
2. ✅ **Context Menu** pour clic droit
3. ✅ **Custom Controls** pour zoom
4. ✅ **Execution Visualizer** pour debugging
5. ✅ **Layout** flexible et responsive

## 🎉 Félicitations !

Vous maîtrisez maintenant l'interface React Flow d'Open Agent Builder !

**[→ Partie 6 : Intégrations MCP](../06-integrations/README.md)**

---

<div align="center">

**[← Chapitre précédent](07-ui-ux.md)** | **[Sommaire](README.md)**

**🎊 Vous avez terminé la Partie 5 ! 🎊**

</div>

