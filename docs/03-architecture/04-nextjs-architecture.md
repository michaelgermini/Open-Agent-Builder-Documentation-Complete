# Chapitre 4 : Architecture Next.js

> Structure de l'application frontend.

## 📂 App Router

```
app/
├── (auth)/
│   ├── sign-in/[[...sign-in]]/page.tsx
│   └── sign-up/[[...sign-up]]/page.tsx
├── (dashboard)/
│   ├── layout.tsx
│   ├── page.tsx                    # Dashboard
│   ├── workflows/
│   │   ├── page.tsx                # Liste des workflows
│   │   ├── [id]/
│   │   │   ├── page.tsx            # Éditeur
│   │   │   └── executions/
│   │   │       └── [executionId]/page.tsx
│   └── settings/
│       └── page.tsx
└── api/
    └── webhooks/
        └── route.ts
```

## 🎨 Components

```
components/
├── ui/                  # Shadcn/UI components
│   ├── button.tsx
│   ├── input.tsx
│   └── ...
├── workflow/
│   ├── workflow-canvas.tsx
│   ├── workflow-toolbar.tsx
│   ├── node-palette.tsx
│   └── node-config-panel.tsx
├── nodes/
│   ├── start-node.tsx
│   ├── agent-node.tsx
│   └── ...
└── executions/
    ├── execution-monitor.tsx
    └── execution-logs.tsx
```

## 🎯 Layouts

### Root Layout

```typescript
// app/layout.tsx
import { ConvexClientProvider } from '@/providers/convex-provider';
import { ClerkProvider } from '@clerk/nextjs';

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        <ClerkProvider>
          <ConvexClientProvider>
            {children}
          </ConvexClientProvider>
        </ClerkProvider>
      </body>
    </html>
  );
}
```

### Dashboard Layout

```typescript
// app/(dashboard)/layout.tsx
import { Sidebar } from '@/components/sidebar';

export default function DashboardLayout({ children }) {
  return (
    <div className="flex h-screen">
      <Sidebar />
      <main className="flex-1 overflow-auto">
        {children}
      </main>
    </div>
  );
}
```

## 🔑 Points clés

1. ✅ **App Router** pour routing moderne
2. ✅ **Layout nesting** pour structure
3. ✅ **Route groups** `(auth)`, `(dashboard)`
4. ✅ **Server Components** par défaut

## ➡️ Prochaine étape

**[Chapitre 5 : State management →](05-state-management.md)**

---

<div align="center">

**[← Chapitre précédent](03-convex-functions.md)** | **[Sommaire](README.md)** | **[Suivant →](05-state-management.md)**

</div>

