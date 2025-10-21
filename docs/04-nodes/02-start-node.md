# Chapitre 2 : Start Node

> Le point d'entrée de chaque workflow - simple mais essentiel.

## 🎯 Rôle du Start Node

Le **Start Node** est le **point d'entrée unique** de tout workflow. C'est le premier node exécuté et il initialise le contexte d'exécution.

### Analogie

```
Start Node = main() en programmation
            = Point de départ d'une recette de cuisine
            = Feu vert d'un feu tricolore
```

## 🏗️ Structure

### Configuration minimale

```typescript
{
  id: "start-node-1",
  type: "start",
  position: { x: 100, y: 100 },
  data: {
    label: "Start",
    config: {
      // Optionnel : inputs initiaux
      initialInput?: any;
      
      // Optionnel : variables globales
      globalVariables?: Record<string, any>;
    }
  }
}
```

### Exemple avec input initial

```typescript
{
  id: "start-1",
  type: "start",
  position: { x: 100, y: 100 },
  data: {
    label: "Start",
    config: {
      initialInput: {
        targetUrl: "https://example.com",
        format: "markdown"
      },
      globalVariables: {
        maxRetries: 3,
        timeout: 30000
      }
    }
  }
}
```

## 🔄 Comportement

### Au lancement du workflow

```typescript
async function executeStartNode(node: StartNode, context: ExecutionContext) {
  // 1. Initialiser le contexte
  const executionContext = {
    executionId: generateId(),
    workflowId: workflow.id,
    userId: user.id,
    startTime: Date.now(),
    variables: node.data.config.globalVariables || {}
  };
  
  // 2. Préparer l'output initial
  const output = {
    ...node.data.config.initialInput,
    _startTime: Date.now(),
    _executionId: executionContext.executionId
  };
  
  // 3. Logger le début
  console.log('[Start Node] Workflow execution started', {
    executionId: executionContext.executionId,
    workflowId: workflow.id
  });
  
  return {
    success: true,
    output,
    context: executionContext
  };
}
```

### Output du Start Node

```typescript
// L'output du Start Node devient l'input du node suivant
{
  targetUrl: "https://example.com",
  format: "markdown",
  _startTime: 1705847234567,
  _executionId: "exec-abc123"
}
```

## 🎨 Apparence visuelle

### Dans React Flow

```
┌────────────────────┐
│                    │
│       START        │  ← Vert
│         ⚡         │  ← Icône éclair
│                    │
└─────────┬──────────┘
          │
          └──→ (1 output handle)
```

### Style CSS

```typescript
// components/nodes/start-node.tsx
const StartNode = ({ data }: NodeProps) => {
  return (
    <div className={cn(
      "px-6 py-4 rounded-lg shadow-lg",
      "bg-green-500 text-white",
      "border-2 border-green-600",
      "min-w-[150px]"
    )}>
      <div className="flex items-center gap-2">
        <Zap className="w-5 h-5" />
        <span className="font-semibold">{data.label}</span>
      </div>
      
      {/* Output handle */}
      <Handle
        type="source"
        position={Position.Right}
        id="output"
        className="w-3 h-3 bg-green-700"
      />
    </div>
  );
};
```

## 🔗 Connections

### Règles de connection

```typescript
// Validation des connections
function validateStartNodeConnection(edge: Edge): boolean {
  const { source, target } = edge;
  
  // ✅ Start peut UNIQUEMENT avoir des outputs
  if (target === startNode.id) {
    return false; // ❌ Start ne peut pas recevoir d'input
  }
  
  // ✅ Start peut se connecter à n'importe quel node (sauf End sans autre node)
  return true;
}
```

### Exemple de workflow valide

```
✅ VALIDE:
[Start] → [Scrape] → [Agent] → [End]

❌ INVALIDE:
[Scrape] → [Start] → [Agent]
           ↑ Start ne peut pas recevoir d'input

❌ INVALIDE:
[Start] → [End]
         ↑ Workflow vide (inutile)
```

## ⚙️ Configuration avancée

### Avec inputs dynamiques

Si vous voulez permettre à l'utilisateur de fournir des inputs au moment de l'exécution :

```typescript
// Configuration du Start Node
{
  config: {
    acceptsRuntimeInput: true,
    inputSchema: {
      type: "object",
      properties: {
        url: { type: "string", required: true },
        depth: { type: "number", default: 3 }
      }
    }
  }
}

// À l'exécution via API
POST /api/workflows/abc123/execute
{
  "input": {
    "url": "https://shop.com/product",
    "depth": 5
  }
}
```

### Avec validation

```typescript
// Validation des inputs
function validateStartNodeInput(input: any, schema: any): ValidationResult {
  // Utiliser Zod pour validation
  const zodSchema = generateZodSchema(schema);
  
  try {
    zodSchema.parse(input);
    return { valid: true };
  } catch (error) {
    return {
      valid: false,
      errors: error.errors
    };
  }
}
```

## 🧪 Tests du Start Node

### Test unitaire

```typescript
describe('Start Node', () => {
  it('should initialize execution context', async () => {
    const startNode = {
      id: 'start-1',
      type: 'start',
      data: {
        config: {
          initialInput: { test: true }
        }
      }
    };
    
    const result = await executeStartNode(startNode, mockContext);
    
    expect(result.success).toBe(true);
    expect(result.output.test).toBe(true);
    expect(result.output._startTime).toBeDefined();
    expect(result.output._executionId).toBeDefined();
  });
  
  it('should set global variables', async () => {
    const startNode = {
      id: 'start-1',
      type: 'start',
      data: {
        config: {
          globalVariables: {
            apiKey: 'test-key'
          }
        }
      }
    };
    
    const result = await executeStartNode(startNode, mockContext);
    
    expect(result.context.variables.apiKey).toBe('test-key');
  });
});
```

## 📊 Métriques et monitoring

### Logs du Start Node

```typescript
// Au début de l'exécution
{
  level: "info",
  message: "Workflow execution started",
  data: {
    executionId: "exec-abc123",
    workflowId: "workflow-xyz",
    userId: "user-123",
    timestamp: 1705847234567,
    initialInput: { ... }
  }
}
```

### Dashboard Convex

```
Executions:
┌────────────────────────────────────────┐
│ Execution ID: exec-abc123              │
│ Status: running                        │
│ Started: 2025-01-21 18:45:23           │
│                                        │
│ Nodes:                                 │
│  ✓ Start (0.001s)                     │
│  ⏳ Scrape (running...)                │
└────────────────────────────────────────┘
```

## 🎓 Best practices

### 1. Un seul Start Node par workflow

```typescript
// ✅ BON
const workflow = {
  nodes: [
    { id: 'start-1', type: 'start' },
    { id: 'node-2', type: 'agent' },
    { id: 'end-1', type: 'end' }
  ]
};

// ❌ MAUVAIS - Plusieurs Start Nodes
const workflow = {
  nodes: [
    { id: 'start-1', type: 'start' },
    { id: 'start-2', type: 'start' }, // ❌
    { id: 'node-3', type: 'agent' }
  ]
};
```

### 2. Nommer clairement

```typescript
// ✅ BON
data: {
  label: "Start: Product Scraper",
  description: "Initialize product scraping workflow"
}

// ⚠️ Moins bon
data: {
  label: "Start"
}
```

### 3. Documenter les inputs attendus

```typescript
data: {
  config: {
    inputSchema: {
      description: "This workflow expects a product URL",
      properties: {
        url: {
          type: "string",
          description: "URL of the product page to scrape",
          example: "https://shop.com/product/123"
        }
      }
    }
  }
}
```

## 🔑 Points clés à retenir

1. ✅ Le Start Node est **obligatoire** et **unique** par workflow
2. ✅ Il **initialise** le contexte d'exécution
3. ✅ Il peut accepter des **inputs initiaux** (statiques ou dynamiques)
4. ✅ Il peut définir des **variables globales**
5. ✅ Il **ne peut pas recevoir** d'input d'un autre node
6. ✅ Son output devient l'**input du premier node** du workflow

## ➡️ Prochaine étape

Maintenant que vous comprenez le Start Node, découvrons le **Agent Node** qui permet d'utiliser des LLMs pour analyser et traiter des données.

**[Chapitre 3 : Agent Node (IA) →](03-agent-node.md)**

---

<div align="center">

**[← Chapitre précédent](01-principe-node.md)** | **[Sommaire](README.md)** | **[Suivant →](03-agent-node.md)**

</div>

