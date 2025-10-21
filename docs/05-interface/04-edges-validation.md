# Chapitre 4 : Configuration des edges et validation

> Personnalisez les connexions et implémentez des règles de validation.

## 🎨 Styling des edges

### Edges personnalisés

```typescript
const edges = [
  {
    id: 'e1-2',
    source: '1',
    target: '2',
    animated: true,
    style: { stroke: '#3b82f6', strokeWidth: 2 },
    markerEnd: {
      type: MarkerType.ArrowClosed,
      color: '#3b82f6'
    }
  }
];
```

### Types d'edges

```typescript
import { MarkerType } from 'reactflow';

// Arrow closed (défaut)
markerEnd: { type: MarkerType.ArrowClosed }

// Arrow open
markerEnd: { type: MarkerType.Arrow }

// Sans flèche
markerEnd: undefined
```

## ✅ Validation avancée

```typescript
const isValidConnection = useCallback((connection: Connection) => {
  const { source, target } = connection;
  
  // Règles de validation
  const rules = [
    // 1. No self-connection
    () => source !== target,
    
    // 2. Max 1 input par node (sauf merge)
    () => {
      const targetNode = nodes.find(n => n.id === target);
      if (targetNode?.type === 'merge') return true;
      
      const existingInputs = edges.filter(e => e.target === target);
      return existingInputs.length === 0;
    },
    
    // 3. Start ne peut pas recevoir d'input
    () => {
      const targetNode = nodes.find(n => n.id === target);
      return targetNode?.type !== 'start';
    },
    
    // 4. End ne peut pas avoir d'output
    () => {
      const sourceNode = nodes.find(n => n.id === source);
      return sourceNode?.type !== 'end';
    },
    
    // 5. Pas de cycles (sauf while loop)
    () => !wouldCreateCycle(source, target, edges, nodes)
  ];
  
  return rules.every(rule => rule());
}, [nodes, edges]);
```

## 🔑 Points clés

1. ✅ **Styling** : animated, style, markerEnd
2. ✅ **Validation** : isValidConnection
3. ✅ **Règles** : no cycles, max inputs, type constraints

## ➡️ Prochaine étape

**[Chapitre 5 : Persistance et auto-save →](05-persistence-autosave.md)**

---

<div align="center">

**[← Chapitre précédent](03-drag-drop.md)** | **[Sommaire](README.md)** | **[Suivant →](05-persistence-autosave.md)**

</div>

