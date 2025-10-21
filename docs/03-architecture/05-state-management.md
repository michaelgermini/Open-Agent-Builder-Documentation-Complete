# Chapitre 5 : State management

> Gestion de l'état avec Convex et React.

## 🎯 Convex comme state manager

### Queries (Reactive)

```typescript
'use client';
import { useQuery } from 'convex/react';
import { api } from '@/convex/_generated/api';

export function WorkflowList() {
  // Auto-refresh quand les données changent
  const workflows = useQuery(api.workflows.list);
  
  if (!workflows) return <Loading />;
  
  return (
    <div>
      {workflows.map(w => (
        <WorkflowCard key={w._id} workflow={w} />
      ))}
    </div>
  );
}
```

### Mutations

```typescript
import { useMutation } from 'convex/react';

export function CreateWorkflowButton() {
  const create = useMutation(api.workflows.create);
  
  const handleCreate = async () => {
    const id = await create({
      name: 'New Workflow',
      description: 'Description'
    });
    
    router.push(`/workflows/${id}`);
  };
  
  return <Button onClick={handleCreate}>Create</Button>;
}
```

## 🔄 Local State (React Flow)

```typescript
import { useNodesState, useEdgesState } from 'reactflow';

export function WorkflowCanvas() {
  // État local pour l'interface
  const [nodes, setNodes, onNodesChange] = useNodesState([]);
  const [edges, setEdges, onEdgesChange] = useEdgesState([]);
  
  // Sync avec Convex (debounced)
  useAutoSave(workflowId, nodes, edges);
  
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

## 🎨 UI State (Zustand)

Pour l'état UI global :

```typescript
// lib/store.ts
import { create } from 'zustand';

interface UIStore {
  sidebarOpen: boolean;
  configPanelOpen: boolean;
  selectedNodeId: string | null;
  toggleSidebar: () => void;
  openConfigPanel: (nodeId: string) => void;
}

export const useUIStore = create<UIStore>((set) => ({
  sidebarOpen: true,
  configPanelOpen: false,
  selectedNodeId: null,
  toggleSidebar: () => set((state) => ({ 
    sidebarOpen: !state.sidebarOpen 
  })),
  openConfigPanel: (nodeId) => set({ 
    configPanelOpen: true, 
    selectedNodeId: nodeId 
  })
}));
```

## 🔑 Points clés

1. ✅ **Convex** pour données persistantes
2. ✅ **React Flow** pour état canvas
3. ✅ **Zustand** pour UI global
4. ✅ **Auto-sync** avec debounce

## ➡️ Prochaine étape

**[Chapitre 6 : Types TypeScript →](06-typescript-types.md)**

---

<div align="center">

**[← Chapitre précédent](04-nextjs-architecture.md)** | **[Sommaire](README.md)** | **[Suivant →](06-typescript-types.md)**

</div>

