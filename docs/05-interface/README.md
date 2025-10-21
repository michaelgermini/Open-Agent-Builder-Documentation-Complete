# Partie 5 : Interface visuelle et React Flow

> Maîtrisez l'éditeur de workflows visuel et créez des interfaces personnalisées.

## 📋 Dans cette partie

1. [Introduction à React Flow](01-react-flow-intro.md)
2. [Définir et connecter les nœuds](02-nodes-connections.md)
3. [Gestion du drag & drop](03-drag-drop.md)
4. [Configuration des edges et validation](04-edges-validation.md)
5. [Persistance automatique et auto-save](05-persistence-autosave.md)
6. [Gestion des erreurs et notifications](06-errors-notifications.md)
7. [UI/UX : Shadcn/UI + Tailwind CSS + Radix](07-ui-ux.md)
8. [Étendre l'interface : composants personnalisés](08-custom-components.md)

## 🎯 Objectifs

- ✅ Maîtriser React Flow pour créer des éditeurs visuels
- ✅ Implémenter drag & drop fluide
- ✅ Gérer la validation et les erreurs
- ✅ Créer des composants UI custom
- ✅ Optimiser les performances

## ⏱️ Temps estimé : 1-2 heures

## 🎨 Stack UI

- **React Flow** 11.x - Éditeur de graphes
- **Shadcn/UI** - Composants UI
- **Tailwind CSS** - Styling
- **Radix UI** - Primitives accessibles
- **Framer Motion** - Animations

## 📊 Exemple d'interface

```
┌─────────────────────────────────────────────────────────┐
│  ☰ Sidebar          Workflow Editor          Settings ⚙ │
├─────────────┬───────────────────────────────┬───────────┤
│             │                               │           │
│ [Nodes]     │      ┌──────┐                │  Config   │
│  • Start    │      │Start │                │  Panel    │
│  • Agent    │      └───┬──┘                │           │
│  • MCP Tool │          │                   │  Name:    │
│  • Transform│      ┌───▼──┐                │  [____]   │
│  • If/Else  │      │Agent │                │           │
│  • While    │      └───┬──┘                │  Desc:    │
│  • Approval │          │                   │  [____]   │
│  • End      │      ┌───▼──┐                │           │
│             │      │ End  │                │  [Save]   │
│             │      └──────┘                │  [Run]    │
│             │                               │           │
│             │  [Minimap]  [Controls]        │           │
└─────────────┴───────────────────────────────┴───────────┘
```

## 🔑 Composants clés

```typescript
components/workflow/
├── workflow-canvas.tsx        # Canvas principal React Flow
├── workflow-sidebar.tsx       # Palette de nodes
├── workflow-toolbar.tsx       # Actions (save, run, etc.)
├── workflow-minimap.tsx       # Minimap navigation
├── workflow-controls.tsx      # Zoom, fit, etc.
└── workflow-config-panel.tsx  # Configuration node
```

## ➡️ Commencer

**[Chapitre 1 : Introduction à React Flow →](01-react-flow-intro.md)**

---

<div align="center">

**[← Partie 4](../04-nodes/README.md)** | **[Accueil](../../README.md)** | **[Chapitre 1 →](01-react-flow-intro.md)**

</div>

