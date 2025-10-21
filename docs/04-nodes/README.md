# Partie 4 : Le cœur du système — les Nodes

> Maîtrisez les 8 types de nodes et créez vos propres nodes personnalisés.

## 📋 Dans cette partie

1. [Principe d'un node (nœud de workflow)](01-principe-node.md)
2. [Node 1 : Start Node](02-start-node.md)
3. [Node 2 : Agent Node (IA)](03-agent-node.md)
4. [Node 3 : MCP Tool Node](04-mcp-tool-node.md)
5. [Node 4 : Transform Node](05-transform-node.md)
6. [Node 5 : If/Else Node](06-if-else-node.md)
7. [Node 6 : While Loop Node](07-while-loop-node.md)
8. [Node 7 : User Approval Node](08-user-approval-node.md)
9. [Node 8 : End Node](09-end-node.md)
10. [Représentation dans Convex](10-convex-representation.md)
11. [Interaction front (React Flow) ↔ back (Convex)](11-front-back-interaction.md)
12. [Création d'un node personnalisé (Custom Node)](12-custom-node.md)

## 🎯 Objectifs d'apprentissage

À la fin de cette partie, vous serez capable de :

- ✅ **Comprendre** la structure et le rôle de chaque type de node
- ✅ **Configurer** tous les types de nodes via l'interface
- ✅ **Créer** des workflows complexes avec conditionnels et boucles
- ✅ **Développer** vos propres nodes personnalisés
- ✅ **Débugger** les problèmes d'exécution de nodes
- ✅ **Optimiser** les performances des workflows

## ⏱️ Temps de lecture estimé

**2-3 heures** pour une lecture complète avec pratique.

## 🧩 Les 8 types de nodes

### Vue d'ensemble

```
┌─────────────────────────────────────────────────────────────┐
│                    TYPES DE NODES                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. START NODE       →  Point d'entrée du workflow         │
│                                                             │
│  2. AGENT NODE       →  Exécution LLM (Claude, GPT)        │
│                                                             │
│  3. MCP TOOL NODE    →  Outils externes (Firecrawl, etc.)  │
│                                                             │
│  4. TRANSFORM NODE   →  Transformation de données          │
│                                                             │
│  5. IF/ELSE NODE     →  Branchement conditionnel           │
│                                                             │
│  6. WHILE LOOP NODE  →  Boucle itérative                   │
│                                                             │
│  7. USER APPROVAL    →  Validation humaine                 │
│                                                             │
│  8. END NODE         →  Point de sortie du workflow        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Catégorisation par fonction

| Catégorie | Nodes | Utilisation |
|-----------|-------|-------------|
| **Flux de contrôle** | Start, End | Début et fin |
| **Exécution** | Agent, MCP Tool | Actions concrètes |
| **Traitement** | Transform | Manipulation de données |
| **Logique** | If/Else, While Loop | Conditionnels, boucles |
| **Human-in-the-loop** | User Approval | Validation manuelle |

## 🏗️ Anatomie d'un node

### Structure générique

```typescript
interface Node {
  // Identifiants
  id: string;                    // Unique ID
  type: NodeType;                // Type de node
  
  // Position (React Flow)
  position: { x: number; y: number };
  
  // Données de configuration
  data: {
    label: string;               // Nom affiché
    config: NodeConfig;          // Configuration spécifique
    
    // Connections
    inputs?: string[];           // IDs des nodes précédents
    outputs?: string[];          // IDs des nodes suivants
  };
  
  // Métadonnées
  metadata?: {
    createdAt: number;
    updatedAt: number;
    description?: string;
  };
}
```

### Exemple concret : Agent Node

```typescript
{
  id: "agent-abc123",
  type: "agent",
  position: { x: 250, y: 100 },
  data: {
    label: "Analyze Content",
    config: {
      provider: "anthropic",
      model: "claude-3-5-sonnet-20241022",
      systemPrompt: "You are a helpful analyst",
      userPrompt: "Analyze: {{previous.output}}",
      temperature: 0.7,
      maxTokens: 2000
    }
  }
}
```

## 🔄 Flow d'exécution

### Ordre d'exécution

```
[Start Node]
    ↓
[Node A] ──→ Output A
    ↓
[Node B] ──→ Input: Output A → Process → Output B
    ↓
[If/Else]
    ├─ TRUE  → [Node C]
    └─ FALSE → [Node D]
    ↓
[End Node]
```

### Gestion des états

Chaque node a accès à :

```typescript
interface NodeExecutionContext {
  // Output du node précédent
  input: any;
  
  // Outputs de TOUS les nodes précédents
  previousOutputs: Record<string, any>;
  
  // Variables globales du workflow
  variables: Record<string, any>;
  
  // Métadonnées d'exécution
  executionId: string;
  userId: string;
  timestamp: number;
}
```

## 📊 Comparatif des nodes

| Node | Inputs | Outputs | Async | Peut échouer | Use Case principal |
|------|--------|---------|-------|--------------|-------------------|
| **Start** | 0 | 1 | Non | Non | Initialisation |
| **Agent** | 1+ | 1 | Oui | Oui | Analyse IA |
| **MCP Tool** | 1+ | 1 | Oui | Oui | Scraping, APIs |
| **Transform** | 1+ | 1 | Non | Non | Transformation |
| **If/Else** | 1 | 2 | Non | Non | Branchement |
| **While Loop** | 1 | 1+ | Non | Non | Itération |
| **User Approval** | 1 | 1 | Oui (wait) | Non | Validation |
| **End** | 1+ | 0 | Non | Non | Finalisation |

## 🎨 Représentation visuelle (React Flow)

### Apparence par type

```
┌──────────────────┐
│   START NODE     │  ← Vert, rond
│      ⚡         │
└──────────────────┘

┌──────────────────┐
│   AGENT NODE     │  ← Bleu, avec icône 🤖
│   Claude 3.5     │
└──────────────────┘

┌──────────────────┐
│  MCP TOOL NODE   │  ← Orange, avec icône 🔧
│   Firecrawl      │
└──────────────────┘

┌──────────────────┐
│ TRANSFORM NODE   │  ← Violet, avec icône ⚙️
│   JSON to CSV    │
└──────────────────┘

       ╱───────╲
      │ IF/ELSE │     ← Jaune, losange
       ╲───────╱
         ↙   ↘
       YES    NO

┌──────────────────┐
│  WHILE LOOP      │  ← Cyan, avec icône 🔄
│   Max: 10 iter   │
└──────────────────┘

┌──────────────────┐
│ USER APPROVAL    │  ← Rose, avec icône 👤
│  Waiting...      │
└──────────────────┘

┌──────────────────┐
│    END NODE      │  ← Rouge, rond
│      ✓          │
└──────────────────┘
```

## 🧪 Workflow d'exemple complet

### Scraper + Analyse + Conditions

```
[START]
  ↓
[MCP Tool: Firecrawl Scrape]
  │ URL: https://example.com
  │ Output: { markdown: "..." }
  ↓
[Agent: Analyze Sentiment]
  │ Input: {{previous.markdown}}
  │ Output: { sentiment: "positive", score: 0.85 }
  ↓
[If/Else: Score > 0.7?]
  ├─ TRUE  → [Transform: Format Success]
  │           │ Output: { status: "success", ... }
  │           ↓
  │         [End]
  │
  └─ FALSE → [While Loop: Retry max 3x]
              │ Condition: retries < 3
              │ ↓
              │ [MCP Tool: Scrape Again]
              │   ↓
              │ [Agent: Re-analyze]
              │   ↓
              └─ [If better] → Exit loop
              ↓
            [User Approval: Review Results]
              ↓
            [End]
```

## 💡 Best practices

### 1. Nommage des nodes

```
✅ BON:
- "Scrape Product Page"
- "Analyze Sentiment (Claude)"
- "Transform to JSON"

❌ MAUVAIS:
- "Node 1"
- "Scrape"
- "Transform"
```

### 2. Gestion des erreurs

```typescript
// Chaque node devrait gérer ses erreurs
try {
  const result = await executeNode(node, context);
  return { success: true, data: result };
} catch (error) {
  return {
    success: false,
    error: error.message,
    retryable: isRetryableError(error)
  };
}
```

### 3. Limitation des boucles

```typescript
// TOUJOURS mettre une limite max
{
  type: "while",
  config: {
    condition: "count < target",
    maxIterations: 100,  // ⚠️ IMPORTANT
    timeout: 300000      // 5 min max
  }
}
```

## 🔍 Debugging des nodes

### Logs par node

```typescript
// Chaque node log son exécution
console.log('[Node: agent-abc123] Starting execution');
console.log('[Node: agent-abc123] Input:', input);
console.log('[Node: agent-abc123] Output:', output);
console.log('[Node: agent-abc123] Duration: 2.3s');
```

### Visualisation d'exécution

```
Execution Timeline:
──────────────────────────────────────
0s    [Start] ✓
0.1s  [Scrape] ⏳
2.4s  [Scrape] ✓
2.5s  [Agent] ⏳
7.8s  [Agent] ✓
7.9s  [If/Else] ✓
8.0s  [Transform] ✓
8.1s  [End] ✓
──────────────────────────────────────
Total: 8.1s
```

## 🎓 Par où commencer ?

### Parcours recommandé

1. **Débutant** : Start → MCP Tool → End
2. **Intermédiaire** : + Agent + Transform
3. **Avancé** : + If/Else + While Loop
4. **Expert** : + User Approval + Custom Nodes

### Premier workflow à créer

```
[Start]
  ↓
[MCP Tool: Scrape "https://example.com"]
  ↓
[Agent: "Summarize in 3 bullet points"]
  ↓
[End]
```

**Temps** : 5 minutes  
**Difficulté** : ⭐

## ➡️ Prêt à commencer ?

Commencez par comprendre le **principe général d'un node** avant de plonger dans chaque type spécifique.

**[Commencer par le Chapitre 1 : Principe d'un node →](01-principe-node.md)**

---

<div align="center">

**[← Partie 3](../03-architecture/README.md)** | **[Accueil](../../README.md)** | **[Chapitre 1 →](01-principe-node.md)**

</div>

