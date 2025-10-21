# Chapitre 6 : Gestion des erreurs et notifications

> Implémentez un système robuste de feedback utilisateur.

## 🔔 Toast notifications avec Sonner

### Installation

```bash
npm install sonner
```

### Setup

```typescript
// app/layout.tsx
import { Toaster } from 'sonner';

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <Toaster position="bottom-right" />
      </body>
    </html>
  );
}
```

### Utilisation

```typescript
import { toast } from 'sonner';

// Success
toast.success('Workflow saved successfully');

// Error
toast.error('Failed to save workflow');

// Loading avec promise
const promise = updateWorkflow({ ... });
toast.promise(promise, {
  loading: 'Saving...',
  success: 'Saved!',
  error: 'Failed to save'
});
```

## 🚨 Error Boundaries

```typescript
// components/error-boundary.tsx
'use client';
import { Component, ReactNode } from 'react';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
}

interface State {
  hasError: boolean;
  error?: Error;
}

export class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false };
  }
  
  static getDerivedStateFromError(error: Error) {
    return { hasError: true, error };
  }
  
  componentDidCatch(error: Error, errorInfo: any) {
    console.error('Error caught:', error, errorInfo);
  }
  
  render() {
    if (this.state.hasError) {
      return this.props.fallback || (
        <div className="p-4 bg-red-50 border border-red-200 rounded">
          <h3 className="font-semibold text-red-900">Something went wrong</h3>
          <p className="text-red-700">{this.state.error?.message}</p>
        </div>
      );
    }
    
    return this.props.children;
  }
}
```

## ⚠️ Validation errors

```typescript
function validateWorkflow(nodes: Node[], edges: Edge[]): ValidationResult {
  const errors: string[] = [];
  
  // Vérifier qu'il y a un Start node
  if (!nodes.some(n => n.type === 'start')) {
    errors.push('Workflow must have a Start node');
  }
  
  // Vérifier qu'il y a un End node
  if (!nodes.some(n => n.type === 'end')) {
    errors.push('Workflow must have an End node');
  }
  
  // Vérifier nodes isolés
  nodes.forEach(node => {
    const hasInput = edges.some(e => e.target === node.id);
    const hasOutput = edges.some(e => e.source === node.id);
    
    if (!hasInput && node.type !== 'start') {
      errors.push(`Node "${node.data.label}" has no input`);
    }
    
    if (!hasOutput && node.type !== 'end') {
      errors.push(`Node "${node.data.label}" has no output`);
    }
  });
  
  return {
    valid: errors.length === 0,
    errors
  };
}
```

## 🔑 Points clés

1. ✅ **Toast** pour feedback rapide
2. ✅ **Error Boundary** pour erreurs React
3. ✅ **Validation** avant exécution
4. ✅ Messages d'erreur **clairs et actionnables**

## ➡️ Prochaine étape

**[Chapitre 7 : UI/UX avec Shadcn/UI →](07-ui-ux.md)**

---

<div align="center">

**[← Chapitre précédent](05-persistence-autosave.md)** | **[Sommaire](README.md)** | **[Suivant →](07-ui-ux.md)**

</div>

