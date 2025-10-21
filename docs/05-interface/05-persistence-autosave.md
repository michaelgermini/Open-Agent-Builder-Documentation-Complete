# Chapitre 5 : Persistance automatique et auto-save

> Implémentez la sauvegarde automatique des workflows.

## 💾 Auto-save avec debounce

### Hook personnalisé

```typescript
// hooks/use-auto-save.ts
import { useEffect } from 'react';
import { useMutation } from 'convex/react';
import { useDebounce } from './use-debounce';
import { api } from '@/convex/_generated/api';

export function useAutoSave(
  workflowId: Id<"workflows">,
  nodes: Node[],
  edges: Edge[]
) {
  const updateWorkflow = useMutation(api.workflows.update);
  
  // Debounce 1 seconde
  const debouncedNodes = useDebounce(nodes, 1000);
  const debouncedEdges = useDebounce(edges, 1000);
  
  useEffect(() => {
    if (!debouncedNodes || !debouncedEdges) return;
    
    updateWorkflow({
      workflowId,
      nodes: debouncedNodes,
      edges: debouncedEdges
    }).catch(console.error);
  }, [debouncedNodes, debouncedEdges, workflowId, updateWorkflow]);
}
```

### Utilisation

```typescript
function WorkflowEditor({ workflowId }: Props) {
  const [nodes, setNodes, onNodesChange] = useNodesState([]);
  const [edges, setEdges, onEdgesChange] = useEdgesState([]);
  
  // ✨ Auto-save automatique
  useAutoSave(workflowId, nodes, edges);
  
  return <ReactFlow nodes={nodes} edges={edges} />;
}
```

## 🔄 Indicateur de sauvegarde

```typescript
function SaveIndicator() {
  const [status, setStatus] = useState<'saved' | 'saving' | 'error'>('saved');
  
  return (
    <div className="flex items-center gap-2 text-sm">
      {status === 'saved' && (
        <>
          <CheckCircle className="w-4 h-4 text-green-500" />
          <span>Saved</span>
        </>
      )}
      {status === 'saving' && (
        <>
          <Loader2 className="w-4 h-4 animate-spin" />
          <span>Saving...</span>
        </>
      )}
      {status === 'error' && (
        <>
          <AlertCircle className="w-4 h-4 text-red-500" />
          <span>Error saving</span>
        </>
      )}
    </div>
  );
}
```

## 🔑 Points clés

1. ✅ **Debounce** pour éviter trop de saves
2. ✅ **Auto-save** transparent pour l'utilisateur
3. ✅ **Indicateur** de statut de sauvegarde

## ➡️ Prochaine étape

**[Chapitre 6 : Gestion des erreurs →](06-errors-notifications.md)**

---

<div align="center">

**[← Chapitre précédent](04-edges-validation.md)** | **[Sommaire](README.md)** | **[Suivant →](06-errors-notifications.md)**

</div>

