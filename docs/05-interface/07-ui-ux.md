# Chapitre 7 : UI/UX : Shadcn/UI + Tailwind CSS + Radix

> Créez une interface moderne et accessible avec les meilleurs outils.

## 🎨 Stack UI

- **Shadcn/UI** : Composants réutilisables
- **Tailwind CSS** : Styling utility-first
- **Radix UI** : Primitives accessibles
- **Lucide React** : Icônes

## 📦 Installation Shadcn/UI

```bash
npx shadcn-ui@latest init
```

### Composants utiles

```bash
npx shadcn-ui@latest add button
npx shadcn-ui@latest add input
npx shadcn-ui@latest add select
npx shadcn-ui@latest add dialog
npx shadcn-ui@latest add dropdown-menu
npx shadcn-ui@latest add tooltip
npx shadcn-ui@latest add tabs
```

## 🎨 Toolbar du workflow

```typescript
// components/workflow/workflow-toolbar.tsx
import { Button } from '@/components/ui/button';
import { Play, Save, Undo, Redo } from 'lucide-react';

export function WorkflowToolbar() {
  return (
    <div className="flex items-center gap-2 p-4 border-b bg-white">
      {/* Actions principales */}
      <Button onClick={handleSave}>
        <Save className="w-4 h-4 mr-2" />
        Save
      </Button>
      
      <Button onClick={handleRun} variant="default">
        <Play className="w-4 h-4 mr-2" />
        Run Workflow
      </Button>
      
      <div className="h-6 w-px bg-gray-300 mx-2" />
      
      {/* Undo/Redo */}
      <Button variant="ghost" size="icon">
        <Undo className="w-4 h-4" />
      </Button>
      
      <Button variant="ghost" size="icon">
        <Redo className="w-4 h-4" />
      </Button>
    </div>
  );
}
```

## 🎛️ Config Panel

```typescript
// components/workflow/node-config-panel.tsx
import { Sheet, SheetContent, SheetHeader } from '@/components/ui/sheet';
import { Label } from '@/components/ui/label';
import { Input } from '@/components/ui/input';

export function NodeConfigPanel({ node, isOpen, onClose }: Props) {
  return (
    <Sheet open={isOpen} onOpenChange={onClose}>
      <SheetContent className="w-96">
        <SheetHeader>
          <h3 className="font-semibold">Configure Node</h3>
        </SheetHeader>
        
        <div className="space-y-4 mt-4">
          <div>
            <Label>Label</Label>
            <Input value={node.data.label} onChange={...} />
          </div>
          
          {/* Config spécifique au type */}
          {node.type === 'agent' && (
            <AgentNodeConfig config={node.data.config} />
          )}
        </div>
      </SheetContent>
    </Sheet>
  );
}
```

## 🎨 Design system

### Couleurs par type de node

```typescript
const NODE_COLORS = {
  start: {
    bg: 'bg-green-500',
    border: 'border-green-600',
    text: 'text-white'
  },
  end: {
    bg: 'bg-red-500',
    border: 'border-red-600',
    text: 'text-white'
  },
  agent: {
    bg: 'bg-blue-500',
    border: 'border-blue-600',
    text: 'text-white'
  },
  mcp_tool: {
    bg: 'bg-orange-500',
    border: 'border-orange-600',
    text: 'text-white'
  }
};
```

## 🔑 Points clés

1. ✅ **Shadcn/UI** pour composants prêts
2. ✅ **Tailwind** pour styling rapide
3. ✅ **Radix** pour accessibilité
4. ✅ **Design system** cohérent

## ➡️ Prochaine étape

**[Chapitre 8 : Composants personnalisés →](08-custom-components.md)**

---

<div align="center">

**[← Chapitre précédent](06-errors-notifications.md)** | **[Sommaire](README.md)** | **[Suivant →](08-custom-components.md)**

</div>

