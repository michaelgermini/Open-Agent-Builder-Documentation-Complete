# Chapitre 6 : Types TypeScript

> Système de types centralisé.

## 📦 Types principaux

### Workflow Types

```typescript
// types/workflow.ts
import { Node, Edge } from 'reactflow';

export type NodeType = 
  | 'start'
  | 'end'
  | 'agent'
  | 'mcp_tool'
  | 'transform'
  | 'if_else'
  | 'while_loop'
  | 'user_approval'
  | 'custom';

export interface WorkflowNode extends Node {
  type: NodeType;
  data: NodeData;
}

export interface NodeData {
  label: string;
  config?: Record<string, any>;
  [key: string]: any;
}

export interface WorkflowEdge extends Edge {
  sourceHandle?: string;
  targetHandle?: string;
}

export interface Workflow {
  _id: string;
  name: string;
  description?: string;
  nodes: WorkflowNode[];
  edges: WorkflowEdge[];
  userId: string;
  createdAt: number;
  updatedAt: number;
}
```

### Execution Types

```typescript
// types/execution.ts
export type ExecutionStatus = 
  | 'running'
  | 'completed'
  | 'failed'
  | 'paused';

export type LogLevel = 
  | 'debug'
  | 'info'
  | 'warn'
  | 'error';

export interface ExecutionLog {
  nodeId: string;
  timestamp: number;
  level: LogLevel;
  message: string;
  data?: any;
}

export interface Execution {
  _id: string;
  workflowId: string;
  status: ExecutionStatus;
  input: any;
  output?: any;
  error?: string;
  startedAt: number;
  completedAt?: number;
  logs: ExecutionLog[];
}
```

### Agent Types

```typescript
// types/agent.ts
export type LLMProvider = 'anthropic' | 'openai' | 'groq';

export interface AgentConfig {
  model: string;
  provider: LLMProvider;
  systemPrompt: string;
  temperature: number;
  maxTokens: number;
  tools?: Tool[];
}

export interface Tool {
  name: string;
  description: string;
  inputSchema: JSONSchema;
}
```

### MCP Types

```typescript
// types/mcp.ts
export interface MCPServer {
  _id: string;
  name: string;
  url: string;
  apiKey?: string;
  enabled: boolean;
  tools: MCPTool[];
}

export interface MCPTool {
  name: string;
  description: string;
  inputSchema: JSONSchema;
}

export interface JSONSchema {
  type: string;
  properties?: Record<string, any>;
  required?: string[];
  [key: string]: any;
}
```

## 🎯 Type Guards

```typescript
// lib/type-guards.ts
export function isAgentNode(node: WorkflowNode): node is WorkflowNode & { type: 'agent' } {
  return node.type === 'agent';
}

export function isMCPToolNode(node: WorkflowNode): node is WorkflowNode & { type: 'mcp_tool' } {
  return node.type === 'mcp_tool';
}

// Usage
if (isAgentNode(node)) {
  // TypeScript sait que node.data.config existe
  const config = node.data.config as AgentConfig;
}
```

## 🔑 Points clés

1. ✅ **Types centralisés** dans `/types`
2. ✅ **Type guards** pour narrowing
3. ✅ **Generics** pour réutilisabilité
4. ✅ **Strict mode** activé

## ➡️ Prochaine étape

**[→ Partie 4 : Le cœur du système](../04-nodes/README.md)**

---

<div align="center">

**[← Chapitre précédent](05-state-management.md)** | **[Sommaire](README.md)**

**🎊 Vous avez terminé la Partie 3 ! 🎊**

</div>

