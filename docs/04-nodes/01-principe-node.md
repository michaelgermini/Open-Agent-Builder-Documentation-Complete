# Chapitre 1 : Principe d'un node (nœud de workflow)

> Comprenez la structure fondamentale d'un node et comment il s'intègre dans un workflow.

## 🎯 Qu'est-ce qu'un node ?

Un **node** (nœud) est une **unité atomique d'exécution** dans un workflow. C'est comme une fonction dans un programme : il prend des inputs, exécute une tâche spécifique, et produit des outputs.

### Analogie

```
Node = Boîte noire avec inputs/outputs

      Input(s)
         ↓
    ┌─────────┐
    │  NODE   │  ← Traitement interne
    │  Logic  │
    └─────────┘
         ↓
      Output(s)
```

## 🏗️ Structure d'un node

### TypeScript Interface

```typescript
interface WorkflowNode {
  // === Identifiants ===
  id: string;                       // UUID unique
  type: NodeType;                   // Type (agent, mcp_tool, etc.)
  
  // === Position visuelle (React Flow) ===
  position: {
    x: number;                      // Position X
    y: number;                      // Position Y
  };
  
  // === Données ===
  data: {
    label: string;                  // Nom affiché
    config: NodeSpecificConfig;     // Config spécifique au type
    
    // Optionnels
    description?: string;
    icon?: string;
    color?: string;
  };
  
  // === Métadonnées ===
  metadata?: {
    createdAt: number;
    updatedAt: number;
    version: string;
  };
}
```

### Exemple réel

```typescript
const scrapNode: WorkflowNode = {
  id: "node-123abc",
  type: "mcp_tool",
  position: { x: 200, y: 100 },
  data: {
    label: "Scrape Product Page",
    config: {
      server: "firecrawl",
      tool: "scrape",
      params: {
        url: "https://shop.com/product/123",
        formats: ["markdown"]
      }
    }
  },
  metadata: {
    createdAt: 1705847234567,
    updatedAt: 1705847234567,
    version: "1.0.0"
  }
};
```

## 🔄 Cycle de vie d'un node

### 1. Création (Frontend)

```typescript
// L'utilisateur glisse un node sur le canvas
const newNode = {
  id: generateId(),
  type: selectedNodeType,
  position: dropPosition,
  data: {
    label: "New Node",
    config: getDefaultConfig(selectedNodeType)
  }
};

// Ajouté à l'état React Flow
setNodes((prev) => [...prev, newNode]);
```

### 2. Configuration (Frontend)

```typescript
// L'utilisateur configure le node
updateNodeConfig(nodeId, {
  config: {
    url: "https://example.com",
    format: "markdown"
  }
});
```

### 3. Sauvegarde (Convex)

```typescript
// Workflow sauvegardé dans Convex
await ctx.db.insert("workflows", {
  name: "My Workflow",
  nodes: [node1, node2, node3],
  edges: [edge1, edge2],
  userId: identity.subject
});
```

### 4. Exécution (LangGraph)

```typescript
// À l'exécution du workflow
for (const node of sortedNodes) {
  const input = getPreviousOutput(node);
  const output = await executeNode(node, input, context);
  saveOutput(node.id, output);
}
```

## 📊 Types de nodes et leurs rôles

### Catégories

```typescript
type NodeType =
  // Control flow
  | "start"              // Point d'entrée
  | "end"                // Point de sortie
  
  // Execution
  | "agent"              // Exécution LLM
  | "mcp_tool"           // Outil externe (Firecrawl, etc.)
  | "transform"          // Transformation de données
  
  // Logic
  | "if_else"            // Branchement conditionnel
  | "while_loop"         // Boucle itérative
  
  // Human interaction
  | "user_approval";     // Validation humaine
```

### Matrice de capacités

| Node | Peut échouer | Async | Branching | Looping | External API |
|------|--------------|-------|-----------|---------|--------------|
| Start | Non | Non | Non | Non | Non |
| Agent | Oui | Oui | Non | Non | Oui (LLM) |
| MCP Tool | Oui | Oui | Non | Non | Oui |
| Transform | Non | Non | Non | Non | Non |
| If/Else | Non | Non | Oui | Non | Non |
| While Loop | Non | Non | Non | Oui | Non |
| User Approval | Non | Oui (wait) | Non | Non | Non |
| End | Non | Non | Non | Non | Non |

## 🔗 Connections entre nodes

### Edges (arêtes)

```typescript
interface Edge {
  id: string;
  source: string;        // ID du node source
  target: string;        // ID du node cible
  sourceHandle?: string; // Handle spécifique (pour if/else)
  targetHandle?: string;
  
  // Styling (React Flow)
  animated?: boolean;
  style?: Record<string, any>;
}
```

### Exemple

```typescript
const edge = {
  id: "edge-abc-def",
  source: "node-abc",    // Node A
  target: "node-def",    // Node B
  animated: true
};

// Signifie: Output de Node A → Input de Node B
```

### Règles de connection

```typescript
function isValidConnection(source: Node, target: Node): boolean {
  // 1. Pas de cycle (sauf while loop)
  if (createsCycle(source, target) && source.type !== 'while_loop') {
    return false;
  }
  
  // 2. Start ne peut avoir d'input
  if (target.type === 'start') {
    return false;
  }
  
  // 3. End ne peut avoir d'output
  if (source.type === 'end') {
    return false;
  }
  
  // 4. Max 1 input par node (sauf merge nodes)
  if (target.inputs.length >= 1 && !isMergeNode(target)) {
    return false;
  }
  
  return true;
}
```

## 💾 Configuration d'un node

### Structure générique

```typescript
interface NodeConfig {
  // Commun à tous les nodes
  label: string;
  description?: string;
  
  // Spécifique au type
  [key: string]: any;
}
```

### Exemples par type

**Agent Node** :
```typescript
{
  provider: "anthropic",
  model: "claude-3-5-sonnet-20241022",
  systemPrompt: "You are...",
  userPrompt: "Analyze: {{input}}",
  temperature: 0.7,
  maxTokens: 2000
}
```

**MCP Tool Node** :
```typescript
{
  server: "firecrawl",
  tool: "scrape",
  params: {
    url: "{{input.url}}",
    formats: ["markdown"]
  }
}
```

**Transform Node** :
```typescript
{
  code: `
    const result = {
      ...input,
      processed: true,
      timestamp: Date.now()
    };
    return result;
  `
}
```

## 🎯 Contexte d'exécution

Lors de l'exécution, chaque node reçoit un contexte :

```typescript
interface ExecutionContext {
  // Input direct du node précédent
  input: any;
  
  // Outputs de TOUS les nodes précédents
  previousOutputs: Map<string, any>;
  
  // Variables globales du workflow
  variables: {
    executionId: string;
    userId: string;
    startTime: number;
    [key: string]: any;
  };
  
  // Helpers
  helpers: {
    fetch: typeof fetch;
    delay: (ms: number) => Promise<void>;
    log: (message: string) => void;
  };
}
```

### Accès aux données précédentes

```typescript
// Dans un node
async function execute(context: ExecutionContext) {
  // Input direct
  const directInput = context.input;
  
  // Output d'un node spécifique (par son ID)
  const scrapeResult = context.previousOutputs.get('node-scrape-123');
  
  // Variable globale
  const userId = context.variables.userId;
  
  // Utilisation
  return {
    analysis: await analyzeData(directInput),
    sourceUrl: scrapeResult.url,
    processedBy: userId
  };
}
```

## 🔄 Flow de données

### Exemple de workflow

```
[Start]
  │ Output: { startTime: 1234567890 }
  ↓
[Scrape]
  │ Input: { startTime: 1234567890 }
  │ Output: { markdown: "...", url: "..." }
  ↓
[Agent Analyze]
  │ Input: { markdown: "...", url: "..." }
  │ Output: { sentiment: "positive", score: 0.85 }
  ↓
[Transform]
  │ Input: { sentiment: "positive", score: 0.85 }
  │ Output: { status: "success", data: {...} }
  ↓
[End]
  │ Input: { status: "success", data: {...} }
  │ Final Result saved
```

## 🛠️ Templating dans la configuration

### Syntaxe {{...}}

```typescript
// Config avec templates
{
  url: "{{input.url}}",                    // Input direct
  prompt: "Analyze: {{previous.markdown}}", // Output précédent
  apiKey: "{{env.API_KEY}}",               // Variable d'env
  timestamp: "{{Date.now()}}"              // Expression JS
}
```

### Résolution au runtime

```typescript
function resolveTemplate(template: string, context: ExecutionContext): string {
  return template.replace(/\{\{(.+?)\}\}/g, (match, expr) => {
    // Évaluer l'expression dans le contexte
    return evaluateExpression(expr, context);
  });
}

// Exemple
const url = resolveTemplate("{{input.url}}", context);
// → "https://example.com"
```

## 🧪 Validation d'un node

### Avant exécution

```typescript
function validateNode(node: WorkflowNode): ValidationResult {
  const errors: string[] = [];
  
  // 1. Config complète ?
  if (!node.data.config) {
    errors.push("Missing configuration");
  }
  
  // 2. Paramètres requis présents ?
  const requiredParams = getRequiredParams(node.type);
  for (const param of requiredParams) {
    if (!(param in node.data.config)) {
      errors.push(`Missing required parameter: ${param}`);
    }
  }
  
  // 3. Valeurs valides ?
  if (node.type === 'agent' && node.data.config.temperature > 2) {
    errors.push("Temperature must be <= 2");
  }
  
  return {
    valid: errors.length === 0,
    errors
  };
}
```

## 🔑 Points clés à retenir

1. ✅ Un node est une **unité atomique** avec inputs/outputs
2. ✅ Chaque node a un **type** qui définit son comportement
3. ✅ La **configuration** est spécifique au type de node
4. ✅ Les nodes sont **connectés** via des edges
5. ✅ Le **contexte d'exécution** donne accès aux données précédentes
6. ✅ Les **templates {{}}** permettent d'injecter des données dynamiques
7. ✅ La **validation** évite les erreurs d'exécution

## ➡️ Prochaine étape

Maintenant que vous comprenez le principe général, explorons le premier type de node : le **Start Node**.

**[Chapitre 2 : Start Node →](02-start-node.md)**

---

<div align="center">

**[← Sommaire](README.md)** | **[Suivant →](02-start-node.md)**

</div>

