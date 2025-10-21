# Chapitre 1 : Arborescence des fichiers

> Comprenez la structure du projet et où trouver chaque composant.

## 🎯 Objectif

À la fin de ce chapitre, vous serez capable de :
- ✅ **Naviguer** rapidement dans le codebase
- ✅ **Localiser** n'importe quel fichier par fonctionnalité
- ✅ **Comprendre** la logique d'organisation
- ✅ **Ajouter** de nouveaux fichiers aux bons emplacements

## ⏱️ Temps de lecture : 15-20 minutes

## 📁 Vue d'ensemble de l'arborescence

```
open-agent-builder/
├── app/                      # Next.js App Router (Frontend)
├── components/               # Composants React réutilisables
├── convex/                   # Backend Convex
├── lib/                      # Bibliothèques et utilitaires
├── public/                   # Assets statiques
├── hooks/                    # Custom React hooks
├── types/                    # Types TypeScript globaux
├── config/                   # Fichiers de configuration
├── scripts/                  # Scripts utilitaires
├── docs/                     # Documentation (ce que vous lisez !)
├── .env.local                # Variables d'environnement (local)
├── .env.example              # Template des variables d'env
├── .gitignore                # Fichiers ignorés par Git
├── package.json              # Dépendances npm
├── tsconfig.json             # Configuration TypeScript
├── next.config.mjs           # Configuration Next.js
├── tailwind.config.ts        # Configuration Tailwind CSS
├── convex.json               # Configuration Convex
├── middleware.ts             # Middleware Next.js (auth)
└── README.md                 # Documentation principale
```

## 🌐 Dossier `app/` : Frontend Next.js 16

### Structure App Router

```
app/
├── (auth)/                   # Routes d'authentification
│   ├── sign-in/
│   │   └── [[...sign-in]]/
│   │       └── page.tsx      # Page Sign In (Clerk)
│   └── sign-up/
│       └── [[...sign-up]]/
│           └── page.tsx      # Page Sign Up (Clerk)
│
├── (dashboard)/              # Routes protégées (dashboard)
│   ├── layout.tsx            # Layout du dashboard
│   ├── page.tsx              # Dashboard home
│   ├── workflows/
│   │   ├── page.tsx          # Liste des workflows
│   │   ├── [id]/
│   │   │   └── page.tsx      # Édition d'un workflow
│   │   └── new/
│   │       └── page.tsx      # Nouveau workflow
│   ├── executions/
│   │   ├── page.tsx          # Historique des exécutions
│   │   └── [id]/
│   │       └── page.tsx      # Détails d'une exécution
│   ├── settings/
│   │   └── page.tsx          # Paramètres utilisateur
│   └── api-keys/
│       └── page.tsx          # Gestion API keys
│
├── api/                      # API Routes (Next.js)
│   ├── webhooks/
│   │   ├── clerk/
│   │   │   └── route.ts      # Webhook Clerk
│   │   └── firecrawl/
│   │       └── route.ts      # Webhook Firecrawl (optionnel)
│   ├── workflows/
│   │   ├── [id]/
│   │   │   └── execute/
│   │   │       └── route.ts  # API d'exécution de workflow
│   │   └── route.ts          # CRUD workflows (REST)
│   └── health/
│       └── route.ts          # Health check endpoint
│
├── layout.tsx                # Layout racine (global)
├── page.tsx                  # Page d'accueil (landing)
├── loading.tsx               # Loading UI global
├── error.tsx                 # Error boundary global
├── not-found.tsx             # 404 page
└── globals.css               # Styles globaux (Tailwind)
```

### Explications des conventions

#### Routes groupées avec `()`

```
(auth)/       → Groupe logique, PAS dans l'URL
(dashboard)/  → Permet de partager un layout

URL réelle:
/sign-in      (pas /auth/sign-in)
/dashboard    (pas /dashboard/dashboard)
```

#### Routes dynamiques avec `[]`

```
workflows/[id]/page.tsx
→ URL: /workflows/abc123
→ Params: { id: "abc123" }
```

#### Catch-all routes avec `[[...]]`

```
sign-in/[[...sign-in]]/page.tsx
→ Catch toutes les sous-routes de Clerk
→ /sign-in, /sign-in/sso-callback, etc.
```

## 🧩 Dossier `components/` : React Components

```
components/
├── ui/                       # Components Shadcn/UI (base)
│   ├── button.tsx
│   ├── input.tsx
│   ├── dialog.tsx
│   ├── dropdown-menu.tsx
│   ├── toast.tsx
│   └── ...                   # 20+ composants UI
│
├── workflow/                 # Workflow Editor
│   ├── workflow-canvas.tsx   # Canvas React Flow
│   ├── workflow-sidebar.tsx  # Sidebar de nodes
│   ├── workflow-toolbar.tsx  # Toolbar (save, run, etc.)
│   ├── workflow-minimap.tsx  # Minimap navigation
│   └── workflow-controls.tsx # Controls (zoom, fit, etc.)
│
├── nodes/                    # Nodes personnalisés React Flow
│   ├── start-node.tsx        # Node Start
│   ├── end-node.tsx          # Node End
│   ├── agent-node.tsx        # Node Agent (LLM)
│   ├── mcp-tool-node.tsx     # Node MCP Tool
│   ├── transform-node.tsx    # Node Transform
│   ├── if-else-node.tsx      # Node If/Else
│   ├── while-loop-node.tsx   # Node While Loop
│   ├── user-approval-node.tsx# Node User Approval
│   └── node-config-panel.tsx # Panel de configuration
│
├── executions/               # Composants d'exécution
│   ├── execution-logs.tsx    # Logs en temps réel
│   ├── execution-timeline.tsx# Timeline des étapes
│   ├── execution-status.tsx  # Badge de statut
│   └── execution-result.tsx  # Affichage du résultat
│
├── dashboard/                # Composants dashboard
│   ├── stats-card.tsx        # Cartes de statistiques
│   ├── recent-workflows.tsx  # Workflows récents
│   └── quick-actions.tsx     # Actions rapides
│
├── layout/                   # Layout components
│   ├── header.tsx            # Header du site
│   ├── sidebar.tsx           # Sidebar navigation
│   └── footer.tsx            # Footer
│
└── providers/                # Context providers
    ├── theme-provider.tsx    # Dark/Light mode
    ├── toast-provider.tsx    # Notifications
    └── modal-provider.tsx    # Modals globales
```

### Organisation par feature

**Principe** : Composants groupés par fonctionnalité, pas par type.

```
✅ GOOD:
workflow/
  ├── workflow-canvas.tsx
  ├── workflow-sidebar.tsx
  └── workflow-toolbar.tsx

❌ BAD:
canvas/
  └── workflow-canvas.tsx
sidebar/
  └── workflow-sidebar.tsx
toolbar/
  └── workflow-toolbar.tsx
```

## 🔧 Dossier `convex/` : Backend Convex

```
convex/
├── _generated/               # Généré automatiquement (ne pas éditer)
│   ├── api.ts                # API types
│   ├── server.ts             # Server types
│   └── dataModel.ts          # Data model types
│
├── schema.ts                 # Schéma de base de données
│
├── workflows.ts              # Mutations/Queries workflows
│   # - create, update, delete, list
│
├── executions.ts             # Gestion des exécutions
│   # - execute, getStatus, getLogs, cancel
│
├── apiKeys.ts                # Gestion des API keys utilisateurs
│   # - create, list, revoke
│
├── auth.ts                   # Configuration auth Clerk
│   # - getUserIdentity, requireAuth
│
├── mcp.ts                    # Wrapper MCP tools
│   # - callMCPTool, listMCPServers
│
├── langgraph.ts              # Intégration LangGraph
│   # - buildGraph, executeGraph
│
├── users.ts                  # Gestion utilisateurs
│   # - getProfile, updateProfile
│
├── http.ts                   # HTTP actions (externes)
│   # - callExternalAPI, fetchData
│
└── convex.config.ts          # Configuration Convex
```

### Types de fonctions Convex

| Type | Usage | Fichier typique |
|------|-------|-----------------|
| **Query** | Lecture de données (reactive) | `workflows.ts` → `list()` |
| **Mutation** | Écriture de données (transactions) | `workflows.ts` → `create()` |
| **Action** | Appels externes (non-transactional) | `executions.ts` → `execute()` |

**Exemple** :

```typescript
// convex/workflows.ts

// QUERY: Lire (reactive)
export const list = query({
  handler: async (ctx) => {
    return await ctx.db.query("workflows").collect();
  }
});

// MUTATION: Écrire (transactional)
export const create = mutation({
  handler: async (ctx, args) => {
    return await ctx.db.insert("workflows", args);
  }
});

// ACTION: Appel externe (non-transactional)
export const execute = action({
  handler: async (ctx, args) => {
    const result = await fetch("https://api.external.com");
    return result.json();
  }
});
```

## 📚 Dossier `lib/` : Librairies et utilitaires

```
lib/
├── convex.ts                 # Client Convex (frontend)
├── utils.ts                  # Utilitaires génériques
│   # - cn(), formatDate(), etc.
│
├── langgraph/                # LangGraph implementation
│   ├── index.ts              # Exports principaux
│   ├── graph-builder.ts      # Construction de graphes
│   ├── state-manager.ts      # Gestion des états
│   ├── executors/            # Executors par type de node
│   │   ├── agent-executor.ts
│   │   ├── mcp-executor.ts
│   │   └── transform-executor.ts
│   └── types.ts              # Types LangGraph
│
├── mcp/                      # MCP Protocol implementation
│   ├── index.ts              # Exports principaux
│   ├── client.ts             # Client MCP
│   ├── servers/              # MCP Servers
│   │   ├── firecrawl.ts      # Firecrawl MCP server
│   │   ├── database.ts       # Database MCP server
│   │   ├── email.ts          # Email MCP server
│   │   └── custom.ts         # Custom MCP server template
│   └── types.ts              # Types MCP
│
├── llm/                      # LLM clients
│   ├── anthropic.ts          # Claude client
│   ├── openai.ts             # GPT client
│   ├── groq.ts               # Groq client
│   └── types.ts              # Types LLM
│
├── validations/              # Zod schemas
│   ├── workflow.ts           # Schema workflow
│   ├── node.ts               # Schema node
│   └── execution.ts          # Schema execution
│
└── constants.ts              # Constantes globales
    # - NODE_TYPES, DEFAULT_CONFIGS, etc.
```

## 🎣 Dossier `hooks/` : Custom React Hooks

```
hooks/
├── use-workflow.ts           # Hook pour workflows
│   # - useWorkflow, useWorkflowList
│
├── use-execution.ts          # Hook pour exécutions
│   # - useExecution, useExecutionLogs
│
├── use-nodes.ts              # Hook pour nodes React Flow
│   # - useNodeState, useNodeActions
│
├── use-toast.ts              # Hook pour notifications
│   # - toast.success, toast.error
│
├── use-modal.ts              # Hook pour modals
│   # - openModal, closeModal
│
└── use-debounce.ts           # Hook utility
    # - Debounce values
```

## 🎨 Dossier `public/` : Assets statiques

```
public/
├── logo.svg                  # Logo principal
├── logo-dark.svg             # Logo mode sombre
├── favicon.ico               # Favicon
├── og-image.png              # Open Graph image
├── images/                   # Images
│   ├── hero.png
│   └── screenshots/
│       ├── dashboard.png
│       └── workflow-editor.png
└── fonts/                    # Fonts custom (optionnel)
    └── custom-font.woff2
```

## 📝 Dossier `types/` : Types TypeScript globaux

```
types/
├── workflow.ts               # Types workflow
│   # - Workflow, Node, Edge
│
├── execution.ts              # Types execution
│   # - Execution, ExecutionStatus, Log
│
├── mcp.ts                    # Types MCP
│   # - MCPServer, MCPTool, MCPParams
│
├── user.ts                   # Types utilisateur
│   # - User, Profile, ApiKey
│
└── global.d.ts               # Déclarations globales
    # - Window extensions, etc.
```

## ⚙️ Fichiers de configuration

### `package.json`

```json
{
  "name": "open-agent-builder",
  "version": "1.0.0",
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "convex:dev": "convex dev",
    "convex:deploy": "convex deploy"
  },
  "dependencies": {
    // Dependencies listées
  }
}
```

### `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020", "DOM"],
    "jsx": "preserve",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "paths": {
      "@/*": ["./*"],
      "@/components/*": ["./components/*"],
      "@/lib/*": ["./lib/*"]
    }
  }
}
```

### `next.config.mjs`

```javascript
const nextConfig = {
  reactStrictMode: true,
  images: {
    domains: ['img.clerk.com'],
  },
};
export default nextConfig;
```

### `tailwind.config.ts`

```typescript
export default {
  content: [
    './app/**/*.{ts,tsx}',
    './components/**/*.{ts,tsx}',
  ],
  theme: {
    extend: {
      // Custom theme
    },
  },
  plugins: [],
};
```

### `convex.json`

```json
{
  "functions": "convex/",
  "node": {
    "version": "18"
  }
}
```

## 🗂️ Fichiers racine importants

| Fichier | Rôle |
|---------|------|
| `middleware.ts` | Middleware Next.js (auth, redirects) |
| `.env.local` | Variables d'environnement (JAMAIS commit) |
| `.env.example` | Template des variables d'env |
| `.gitignore` | Fichiers ignorés par Git |
| `.eslintrc.json` | Configuration ESLint |
| `.prettierrc` | Configuration Prettier |
| `README.md` | Documentation principale |

## 🔍 Comment trouver un fichier rapidement

### Par fonctionnalité

| Fonctionnalité | Emplacement |
|----------------|-------------|
| Page dashboard | `app/(dashboard)/page.tsx` |
| Éditeur de workflows | `components/workflow/workflow-canvas.tsx` |
| Node Agent | `components/nodes/agent-node.tsx` |
| Backend workflows | `convex/workflows.ts` |
| Exécution workflow | `convex/executions.ts` + `lib/langgraph/` |
| MCP Firecrawl | `lib/mcp/servers/firecrawl.ts` |
| Auth config | `convex/auth.ts` + `middleware.ts` |
| Styles globaux | `app/globals.css` |

### Avec VS Code

**Quick Open** : `Cmd+P` (macOS) ou `Ctrl+P` (Windows/Linux)

```
Tapez:
"workflow-canvas" → Trouve workflow-canvas.tsx
"workflows.ts" → Trouve convex/workflows.ts
```

**Search in Files** : `Cmd+Shift+F` (macOS) ou `Ctrl+Shift+F`

```
Cherchez:
"useQuery" → Trouve tous les usages
"api.workflows.list" → Trouve où c'est appelé
```

## ✅ Checklist de navigation

- [ ] Je sais où trouver les **pages** (app/) ✅
- [ ] Je sais où trouver les **composants** (components/) ✅
- [ ] Je sais où est le **backend** (convex/) ✅
- [ ] Je sais où sont les **utilitaires** (lib/) ✅
- [ ] Je comprends la **distinction** Query/Mutation/Action ✅
- [ ] Je sais utiliser **Quick Open** dans VS Code ✅

## ➡️ Prochaine étape

Maintenant que vous connaissez la structure, découvrez comment fonctionne le **router Next.js 16** et le système de routing.

**[Chapitre 2 : Fonctionnement du router Next.js 16 →](02-nextjs-router.md)**

---

<div align="center">

**[← Sommaire](README.md)** | **[Suivant →](02-nextjs-router.md)**

</div>

