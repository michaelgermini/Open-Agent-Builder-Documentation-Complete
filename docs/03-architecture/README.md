# Partie 3 : Architecture interne du projet

> Plongez dans le fonctionnement interne d'Open Agent Builder et comprenez comment les composants interagissent.

## 📋 Dans cette partie

1. [Arborescence des fichiers (app/, convex/, lib/, etc.)](01-arborescence.md)
2. [Fonctionnement du router Next.js 16](02-nextjs-router.md)
3. [Interaction entre frontend et Convex](03-frontend-convex.md)
4. [Authentification utilisateur avec Clerk + JWT](04-auth-clerk-jwt.md)
5. [Structure des workflows dans Convex](05-workflows-convex.md)
6. [Persistance et streaming des exécutions](06-executions-streaming.md)
7. [LangGraph et gestion des états](07-langgraph-states.md)
8. [Sécurité, sandboxing et permissions API](08-securite.md)

## 🎯 Objectifs d'apprentissage

À la fin de cette partie, vous serez capable de :

- ✅ **Naviguer** dans le codebase avec confiance
- ✅ **Comprendre** le flow de données de bout en bout
- ✅ **Expliquer** comment frontend et backend interagissent
- ✅ **Modifier** l'architecture existante de manière cohérente
- ✅ **Créer** de nouvelles features en respectant les patterns
- ✅ **Débugger** efficacement les problèmes complexes
- ✅ **Optimiser** les performances

## ⏱️ Temps de lecture estimé

**2-3 heures** pour une lecture complète et pratique.

## 🏗️ Vue d'ensemble de l'architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    USER (Browser)                           │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│              FRONTEND (Next.js 16 + React 19)               │
├─────────────────────────────────────────────────────────────┤
│  • App Router (app/)                                        │
│  • React Flow (workflow editor)                             │
│  • Shadcn/UI + Tailwind                                     │
│  • Clerk Auth Components                                    │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼ (Real-time WebSocket)
┌─────────────────────────────────────────────────────────────┐
│                  BACKEND (Convex)                           │
├─────────────────────────────────────────────────────────────┤
│  • Reactive Database                                        │
│  • Mutations & Queries                                      │
│  • Actions (external calls)                                 │
│  • Authentication (Clerk JWT)                               │
│  • File Storage                                             │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│            ORCHESTRATION (LangGraph)                        │
├─────────────────────────────────────────────────────────────┤
│  • State management                                         │
│  • Conditional branching                                    │
│  • Loops & cycles                                           │
│  • Human-in-the-loop                                        │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│            EXTERNAL SERVICES (via MCP)                      │
├─────────────────────────────────────────────────────────────┤
│  • Firecrawl (scraping)                                     │
│  • Claude/GPT (LLMs)                                        │
│  • Custom APIs                                              │
│  • Databases externes                                       │
└─────────────────────────────────────────────────────────────┘
```

## 📊 Stack technologique détaillé

### Frontend

| Technologie | Version | Rôle | Documentation |
|-------------|---------|------|---------------|
| **Next.js** | 16.x | Framework React full-stack | [next.js.org](https://nextjs.org) |
| **React** | 19.x | UI library | [react.dev](https://react.dev) |
| **TypeScript** | 5.x | Type safety | [typescriptlang.org](https://www.typescriptlang.org) |
| **React Flow** | 11.x | Workflow editor visual | [reactflow.dev](https://reactflow.dev) |
| **Tailwind CSS** | 3.x | Styling utility-first | [tailwindcss.com](https://tailwindcss.com) |
| **Shadcn/UI** | Latest | Component library | [ui.shadcn.com](https://ui.shadcn.com) |
| **Radix UI** | Latest | Headless UI primitives | [radix-ui.com](https://www.radix-ui.com) |

### Backend

| Technologie | Version | Rôle | Documentation |
|-------------|---------|------|---------------|
| **Convex** | Latest | Backend temps réel | [convex.dev](https://convex.dev) |
| **Clerk** | Latest | Authentication | [clerk.com](https://clerk.com) |
| **LangGraph** | Latest | Workflow orchestration | [langchain.com](https://www.langchain.com/langgraph) |
| **Zod** | 3.x | Schema validation | [zod.dev](https://zod.dev) |

### External Services

| Service | Rôle |
|---------|------|
| **Firecrawl** | Web scraping intelligent |
| **Anthropic Claude** | LLM pour agents IA |
| **OpenAI GPT** | LLM alternatif |
| **Groq** | LLM ultra-rapide |

## 🔄 Flow de données : Exemple complet

### Scénario : Exécution d'un workflow de scraping

```
1. USER clicks "Run Workflow"
   ↓
2. FRONTEND (React)
   • Collecte workflow data
   • Appelle Convex mutation: workflows.execute()
   ↓
3. CONVEX (Backend)
   • Authentifie user via Clerk JWT
   • Crée execution record (status: pending)
   • Lance Convex action: executeWorkflow()
   ↓
4. LANGGRAPH (Orchestration)
   • Parse workflow nodes & edges
   • Construit execution graph
   • Exécute nodes séquentiellement
   ↓
5. MCP TOOLS (External)
   • Firecrawl: scrape URL
   • Claude: analyze content
   • Returns results
   ↓
6. CONVEX (Backend)
   • Update execution record (status: running → completed)
   • Streaming updates via WebSocket
   ↓
7. FRONTEND (React)
   • useQuery hook détecte changement
   • UI auto-update avec résultats
   • Display logs en temps réel
```

## 🎨 Patterns architecturaux utilisés

### 1. Server Components + Client Components (Next.js 16)

```tsx
// Server Component (default)
// app/dashboard/page.tsx
export default async function DashboardPage() {
  // Fetch côté serveur
  const data = await fetchData();
  return <Dashboard data={data} />;
}

// Client Component (avec "use client")
// components/workflow-editor.tsx
'use client'
export function WorkflowEditor() {
  const [nodes, setNodes] = useState([]);
  // Interactivité côté client
}
```

### 2. Reactive Queries (Convex)

```typescript
// Auto-update quand DB change
const workflows = useQuery(api.workflows.list);
// Pas besoin de polling ou manual refresh !
```

### 3. Optimistic Updates

```typescript
// UI update immédiat avant confirmation backend
const createWorkflow = useMutation(api.workflows.create);

await createWorkflow({
  name: "New Workflow",
  // Optimistic: UI update immediate
  optimisticUpdate: (localStore) => {
    localStore.workflows.push({ name: "New Workflow", ... });
  }
});
```

### 4. MCP Protocol (Abstraction des outils)

```typescript
// Interface uniforme pour tous les outils externes
interface MCPTool {
  name: string;
  execute: (params: unknown) => Promise<unknown>;
  schema: ZodSchema;
}

// Firecrawl, Claude, etc. implémentent cette interface
```

## 🔍 Comment naviguer dans le code

### Par fonctionnalité

| Fonctionnalité | Fichiers clés |
|----------------|---------------|
| **Authentication** | `app/(auth)/`, `middleware.ts`, `convex/auth.ts` |
| **Workflow Editor** | `app/dashboard/workflows/`, `components/workflow/` |
| **Workflow Execution** | `convex/workflows.ts`, `lib/langgraph/` |
| **MCP Tools** | `lib/mcp/servers/`, `convex/mcp.ts` |
| **UI Components** | `components/ui/`, `components/nodes/` |

### Par couche

```
Frontend Layer:
  app/              → Pages & routes
  components/       → React components
  hooks/            → Custom React hooks
  lib/utils.ts      → Client utilities

Backend Layer:
  convex/           → Convex functions
  lib/langgraph/    → LangGraph logic
  lib/mcp/          → MCP implementations

Configuration:
  *.config.*        → Configs (Next, Tailwind, TS, etc.)
  .env.local        → Environment variables
```

## 📚 Conventions de code

### Naming

```typescript
// Components: PascalCase
WorkflowEditor, NodeToolbar

// Functions: camelCase
executeWorkflow, validateNode

// Constants: SCREAMING_SNAKE_CASE
MAX_NODES, DEFAULT_TIMEOUT

// Types/Interfaces: PascalCase
type Workflow = {...}
interface NodeConfig {...}
```

### File Structure

```
components/
  workflow/
    workflow-canvas.tsx      # Main component
    workflow-canvas.test.tsx # Tests
    workflow-canvas.types.ts # Types
    index.ts                 # Re-export
```

## 🎓 Niveau de difficulté par chapitre

| Chapitre | Niveau | Prérequis |
|----------|--------|-----------|
| **1. Arborescence** | ⭐ | Notions de file system |
| **2. Next.js Router** | ⭐⭐ | React basics |
| **3. Frontend-Convex** | ⭐⭐⭐ | React hooks, async JS |
| **4. Auth Clerk+JWT** | ⭐⭐⭐ | JWT, auth concepts |
| **5. Workflows Convex** | ⭐⭐⭐⭐ | Convex, database design |
| **6. Executions Streaming** | ⭐⭐⭐⭐ | WebSocket, streaming |
| **7. LangGraph States** | ⭐⭐⭐⭐⭐ | State machines, graphs |
| **8. Sécurité** | ⭐⭐⭐ | Security best practices |

## 🛠️ Outils de développement recommandés

### Extensions VS Code

- **ESLint** : Linting TypeScript/React
- **Prettier** : Formatting automatique
- **Convex** : Convex functions autocomplete
- **Tailwind CSS IntelliSense** : Autocomplete Tailwind
- **Error Lens** : Erreurs inline
- **GitLens** : Git history

### Debugging

```bash
# Console browser (F12)
# Logs Convex
convex dev   # Terminal 2

# React DevTools
# Installer extension Chrome/Firefox
```

## ➡️ Prêt à commencer ?

Commencez par comprendre l'arborescence des fichiers pour vous familiariser avec la structure du projet.

**[Commencer par le Chapitre 1 : Arborescence des fichiers →](01-arborescence.md)**

---

<div align="center">

**[← Partie 2](../02-installation/README.md)** | **[Accueil](../../README.md)** | **[Chapitre 1 →](01-arborescence.md)**

</div>

