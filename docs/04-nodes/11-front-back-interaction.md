# Chapitre 11 : Interaction front (React Flow) ↔ back (Convex)

> Comment le frontend et le backend communiquent pour gérer les workflows.

## 🎯 Objectif

Comprendre :
- 🔄 Flow de données frontend → backend
- 📡 Communication temps réel
- 💾 Sauvegarde automatique (auto-save)
- ▶️ Exécution de workflows

## 🏗️ Architecture

```
┌──────────────────────────────────────────┐
│         FRONTEND (React + React Flow)    │
│                                          │
│  [Canvas] → [State] → [Hooks]            │
│     ↓          ↓          ↓              │
└─────┼──────────┼──────────┼──────────────┘
      │          │          │
      │ WebSocket│          │ HTTP
      │          │          │
┌─────▼──────────▼──────────▼──────────────┐
│         BACKEND (Convex)                 │
│                                          │
│  [Database] ← [Mutations] ← [Queries]    │
└──────────────────────────────────────────┘
```

## 📡 Communication via Convex Hooks

### useQuery : Lire des données

```typescript
// components/workflow/workflow-list.tsx
import { useQuery } from "convex/react";
import { api } from "@/convex/_generated/api";

function WorkflowList() {
  // ✨ Auto-update en temps réel
  const workflows = useQuery(api.workflows.list);
  
  if (workflows === undefined) {
    return <Skeleton />;  // Loading
  }
  
  return (
    <div className="grid gap-4">
      {workflows.map(workflow => (
        <WorkflowCard key={workflow._id} workflow={workflow} />
      ))}
    </div>
  );
}
```

### useMutation : Écrire des données

```typescript
// components/workflow/workflow-canvas.tsx
import { useMutation } from "convex/react";
import { api } from "@/convex/_generated/api";

function WorkflowCanvas() {
  const [nodes, setNodes] = useState([]);
  const [edges, setEdges] = useState([]);
  
  // Mutation pour sauvegarder
  const updateWorkflow = useMutation(api.workflows.update);
  
  const handleSave = async () => {
    try {
      await updateWorkflow({
        workflowId,
        nodes,
        edges
      });
      
      toast.success("Workflow saved!");
    } catch (error) {
      toast.error("Failed to save");
    }
  };
  
  return (
    <div>
      <ReactFlow nodes={nodes} edges={edges} />
      <Button onClick={handleSave}>Save</Button>
    </div>
  );
}
```

## 💾 Auto-save intelligent

### Debounced save

```typescript
// hooks/use-auto-save.ts
import { useMutation } from "convex/react";
import { useDebounce } from "./use-debounce";
import { useEffect } from "react";

export function useAutoSave(
  workflowId: Id<"workflows">,
  nodes: Node[],
  edges: Edge[]
) {
  const updateWorkflow = useMutation(api.workflows.update);
  
  // Debounce pour éviter trop de saves
  const debouncedNodes = useDebounce(nodes, 1000);  // 1 seconde
  const debouncedEdges = useDebounce(edges, 1000);
  
  useEffect(() => {
    // Auto-save quand nodes/edges changent
    if (debouncedNodes && debouncedEdges) {
      updateWorkflow({
        workflowId,
        nodes: debouncedNodes,
        edges: debouncedEdges
      });
    }
  }, [debouncedNodes, debouncedEdges]);
  
  return { saving: false };  // TODO: track saving state
}
```

### Utilisation

```typescript
function WorkflowEditor({ workflowId }: Props) {
  const [nodes, setNodes] = useState([]);
  const [edges, setEdges] = useState([]);
  
  // ✨ Auto-save automatique !
  useAutoSave(workflowId, nodes, edges);
  
  return (
    <ReactFlow
      nodes={nodes}
      edges={edges}
      onNodesChange={(changes) => {
        setNodes(applyNodeChanges(changes, nodes));
      }}
      onEdgesChange={(changes) => {
        setEdges(applyEdgeChanges(changes, edges));
      }}
    />
  );
}
```

## ▶️ Exécution de workflow

### useAction : Actions asynchrones

```typescript
// components/workflow/workflow-toolbar.tsx
import { useAction } from "convex/react";
import { api } from "@/convex/_generated/api";

function WorkflowToolbar({ workflowId }: Props) {
  const [isRunning, setIsRunning] = useState(false);
  
  // Action pour exécuter le workflow
  const executeWorkflow = useAction(api.workflows.execute);
  
  const handleRun = async () => {
    setIsRunning(true);
    
    try {
      const result = await executeWorkflow({
        workflowId,
        input: { url: "https://example.com" }
      });
      
      toast.success("Workflow completed!");
      console.log("Result:", result);
    } catch (error) {
      toast.error("Execution failed");
      console.error(error);
    } finally {
      setIsRunning(false);
    }
  };
  
  return (
    <Button 
      onClick={handleRun} 
      disabled={isRunning}
    >
      {isRunning ? "Running..." : "Run Workflow"}
    </Button>
  );
}
```

## 🔄 Streaming en temps réel

### Server-Sent Events (SSE)

```typescript
// convex/executions.ts (Backend)
export const streamExecution = action({
  args: { executionId: v.id("executions") },
  handler: async (ctx, args) => {
    const execution = await ctx.runQuery(api.executions.get, {
      executionId: args.executionId
    });
    
    // Stream les logs en temps réel
    for await (const log of execution.logs) {
      // Envoyer au client via SSE
      yield {
        type: "log",
        data: log,
        timestamp: Date.now()
      };
    }
  }
});

// Frontend
import { useAction } from "convex/react";

function ExecutionLogs({ executionId }: Props) {
  const [logs, setLogs] = useState([]);
  const streamLogs = useAction(api.executions.streamExecution);
  
  useEffect(() => {
    const stream = streamLogs({ executionId });
    
    // Écouter les logs en temps réel
    stream.on("data", (log) => {
      setLogs(prev => [...prev, log]);
    });
    
    return () => stream.close();
  }, [executionId]);
  
  return (
    <div className="logs">
      {logs.map(log => (
        <LogEntry key={log.timestamp} log={log} />
      ))}
    </div>
  );
}
```

## 🎨 Gestion de l'état React Flow

### Provider de state

```typescript
// components/workflow/workflow-provider.tsx
import { createContext, useContext } from "react";

const WorkflowContext = createContext<{
  nodes: Node[];
  edges: Edge[];
  setNodes: (nodes: Node[]) => void;
  setEdges: (edges: Edge[]) => void;
  addNode: (node: Node) => void;
  deleteNode: (nodeId: string) => void;
  updateNode: (nodeId: string, data: Partial<Node>) => void;
}>(null);

export function WorkflowProvider({ children }: Props) {
  const [nodes, setNodes] = useState<Node[]>([]);
  const [edges, setEdges] = useState<Edge[]>([]);
  
  const addNode = (node: Node) => {
    setNodes(prev => [...prev, node]);
  };
  
  const deleteNode = (nodeId: string) => {
    setNodes(prev => prev.filter(n => n.id !== nodeId));
    setEdges(prev => prev.filter(e => 
      e.source !== nodeId && e.target !== nodeId
    ));
  };
  
  const updateNode = (nodeId: string, data: Partial<Node>) => {
    setNodes(prev => prev.map(n => 
      n.id === nodeId ? { ...n, ...data } : n
    ));
  };
  
  return (
    <WorkflowContext.Provider value={{
      nodes,
      edges,
      setNodes,
      setEdges,
      addNode,
      deleteNode,
      updateNode
    }}>
      {children}
    </WorkflowContext.Provider>
  );
}
```

## 📦 Optimistic Updates

### Mise à jour instantanée

```typescript
const updateWorkflow = useMutation(api.workflows.update);

const handleUpdateNode = async (nodeId: string, newData: Partial<Node>) => {
  // 1. Update local state immédiatement (optimistic)
  setNodes(prev => prev.map(n => 
    n.id === nodeId ? { ...n, ...newData } : n
  ));
  
  // 2. Envoyer au backend (asynchrone)
  try {
    await updateWorkflow({
      workflowId,
      nodes: nodes  // Updated nodes
    });
  } catch (error) {
    // 3. Rollback si échec
    toast.error("Failed to save");
    // TODO: Revert local changes
  }
};
```

## 🔔 Notifications et feedback

### Toast notifications

```typescript
// lib/notifications.ts
import { toast } from "sonner";

export const notify = {
  success: (message: string) => {
    toast.success(message);
  },
  
  error: (message: string) => {
    toast.error(message);
  },
  
  loading: (message: string) => {
    return toast.loading(message);
  },
  
  promise: <T,>(
    promise: Promise<T>,
    messages: {
      loading: string;
      success: string;
      error: string;
    }
  ) => {
    return toast.promise(promise, messages);
  }
};

// Usage
await notify.promise(
  updateWorkflow({ ... }),
  {
    loading: "Saving workflow...",
    success: "Workflow saved!",
    error: "Failed to save"
  }
);
```

## 🧪 Tests d'intégration

### Test frontend ↔ backend

```typescript
// __tests__/workflow-integration.test.tsx
import { render, screen, waitFor } from "@testing-library/react";
import { ConvexProvider } from "convex/react";
import { mockConvexClient } from "./__mocks__/convex";

describe("Workflow Integration", () => {
  it("should save workflow to Convex", async () => {
    const mockUpdate = jest.fn();
    mockConvexClient.mutation.mockImplementation(mockUpdate);
    
    render(
      <ConvexProvider client={mockConvexClient}>
        <WorkflowEditor workflowId="test-id" />
      </ConvexProvider>
    );
    
    // Add a node
    const addButton = screen.getByText("Add Node");
    fireEvent.click(addButton);
    
    // Wait for auto-save
    await waitFor(() => {
      expect(mockUpdate).toHaveBeenCalledWith(
        expect.objectContaining({
          workflowId: "test-id",
          nodes: expect.arrayContaining([
            expect.objectContaining({ type: "start" })
          ])
        })
      );
    }, { timeout: 2000 });
  });
});
```

## 🔑 Points clés

1. ✅ **useQuery** pour lire (auto-update)
2. ✅ **useMutation** pour écrire
3. ✅ **useAction** pour exécuter workflows
4. ✅ **Auto-save** avec debounce
5. ✅ **Optimistic updates** pour UX fluide
6. ✅ **Streaming** temps réel pour logs
7. ✅ Pas de WebSocket manuel (Convex gère tout)

## ➡️ Prochaine étape

**[Chapitre 12 : Création d'un node personnalisé →](12-custom-node.md)**

---

<div align="center">

**[← Chapitre précédent](10-convex-representation.md)** | **[Sommaire](README.md)** | **[Suivant →](12-custom-node.md)**

</div>

