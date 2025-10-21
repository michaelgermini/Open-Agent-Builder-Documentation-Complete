# Chapitre 3 : Agent Node (IA)

> Exploitez la puissance des LLMs (Claude, GPT, Groq) pour analyser, transformer et générer du contenu.

## 🎯 Rôle de l'Agent Node

L'**Agent Node** est le cœur intelligent du workflow. Il utilise des **Large Language Models** pour :
- 📊 Analyser du contenu
- ✍️ Générer du texte
- 🔍 Extraire des informations structurées
- 💭 Raisonner et prendre des décisions
- 🌐 Traduire ou reformuler

## 🏗️ Structure

### Configuration complète

```typescript
{
  id: "agent-abc123",
  type: "agent",
  position: { x: 300, y: 150 },
  data: {
    label: "Analyze Content",
    config: {
      // Provider LLM
      provider: "anthropic" | "openai" | "groq",
      
      // Modèle spécifique
      model: string,
      
      // Prompts
      systemPrompt: string,
      userPrompt: string,
      
      // Paramètres d'inférence
      temperature: number,      // 0-2 (créativité)
      maxTokens: number,        // Max tokens output
      topP?: number,            // 0-1 (diversité)
      frequencyPenalty?: number,// Éviter répétitions
      presencePenalty?: number, // Encourager nouveaux topics
      
      // Gestion des erreurs
      retryOnError: boolean,
      maxRetries: number,
      timeout: number           // ms
    }
  }
}
```

### Exemple : Analyse de sentiment

```typescript
{
  id: "sentiment-agent",
  type: "agent",
  data: {
    label: "Sentiment Analysis",
    config: {
      provider: "anthropic",
      model: "claude-3-5-sonnet-20241022",
      
      systemPrompt: `You are a sentiment analysis expert.
Analyze the given text and return a JSON object with:
- sentiment: "positive" | "negative" | "neutral"
- confidence: number between 0 and 1
- reasoning: brief explanation`,
      
      userPrompt: `Analyze the sentiment of this text:

{{input.text}}

Return only valid JSON.`,
      
      temperature: 0.3,  // Basse pour cohérence
      maxTokens: 500
    }
  }
}
```

## 🤖 Providers et modèles disponibles

### Anthropic Claude

```typescript
{
  provider: "anthropic",
  model: "claude-3-5-sonnet-20241022",  // Recommandé
  // Alternatives:
  // "claude-3-opus-20240229"    // Plus puissant, plus lent
  // "claude-3-haiku-20240307"   // Plus rapide, moins cher
}
```

**Caractéristiques** :
- ✅ Excellent raisonnement
- ✅ 200K context window
- ✅ Très bon pour extraction structurée
- 💰 $3/M input, $15/M output

### OpenAI GPT

```typescript
{
  provider: "openai",
  model: "gpt-4o",  // Recommandé
  // Alternatives:
  // "gpt-4o-mini"              // Moins cher
  // "gpt-4-turbo"              // Plus puissant
}
```

**Caractéristiques** :
- ✅ Très polyvalent
- ✅ 128K context window
- ✅ Vision (images)
- 💰 $5/M input, $15/M output

### Groq (Llama)

```typescript
{
  provider: "groq",
  model: "llama-3.1-70b-versatile",  // Recommandé
  // Alternatives:
  // "llama-3.1-8b-instant"     // Plus rapide
  // "mixtral-8x7b-32768"       // Alternatif
}
```

**Caractéristiques** :
- ✅ **GRATUIT** (rate limits)
- ✅ Ultra-rapide (300+ tokens/s)
- ⚠️ Moins précis que Claude/GPT
- 💰 Gratuit jusqu'à 6K req/day

## 🎨 Apparence visuelle

### Dans React Flow

```
┌────────────────────────────┐
│          AGENT             │  ← Bleu
│           🤖               │  ← Icône robot
│                            │
│  Claude 3.5 Sonnet         │  ← Nom du modèle
│  Temperature: 0.7          │  ← Paramètres
│                            │
└─────────┬──────────────────┘
          │
          └──→ (output)
```

### Composant React

```tsx
// components/nodes/agent-node.tsx
const AgentNode = ({ data, selected }: NodeProps) => {
  const config = data.config as AgentNodeConfig;
  
  return (
    <div className={cn(
      "px-4 py-3 rounded-lg shadow-lg",
      "bg-blue-500 text-white",
      "border-2",
      selected ? "border-blue-700" : "border-blue-600",
      "min-w-[200px]"
    )}>
      {/* Header */}
      <div className="flex items-center gap-2 mb-2">
        <Bot className="w-5 h-5" />
        <span className="font-semibold">{data.label}</span>
      </div>
      
      {/* Model info */}
      <div className="text-xs opacity-90">
        {config.provider === 'anthropic' && '🟣 Claude'}
        {config.provider === 'openai' && '🟢 GPT'}
        {config.provider === 'groq' && '⚡ Groq'}
        {' '}{config.model}
      </div>
      
      {/* Temperature badge */}
      <div className="text-xs mt-1">
        🌡️ {config.temperature}
      </div>
      
      {/* Handles */}
      <Handle type="target" position={Position.Left} />
      <Handle type="source" position={Position.Right} />
    </div>
  );
};
```

## 🔄 Exécution

### Flow d'exécution

```typescript
async function executeAgentNode(
  node: AgentNode,
  input: any,
  context: ExecutionContext
): Promise<NodeExecutionResult> {
  
  const config = node.data.config;
  
  // 1. Résoudre les templates dans les prompts
  const resolvedSystemPrompt = resolveTemplate(
    config.systemPrompt,
    { input, context }
  );
  const resolvedUserPrompt = resolveTemplate(
    config.userPrompt,
    { input, context }
  );
  
  // 2. Appeler le LLM
  let result;
  try {
    result = await callLLM({
      provider: config.provider,
      model: config.model,
      messages: [
        { role: 'system', content: resolvedSystemPrompt },
        { role: 'user', content: resolvedUserPrompt }
      ],
      temperature: config.temperature,
      max_tokens: config.maxTokens,
      timeout: config.timeout || 30000
    });
  } catch (error) {
    if (config.retryOnError && config.maxRetries > 0) {
      // Retry avec backoff
      result = await retryWithBackoff(
        () => callLLM({ ... }),
        config.maxRetries
      );
    } else {
      throw error;
    }
  }
  
  // 3. Parser la réponse (si JSON attendu)
  let output = result.content;
  try {
    output = JSON.parse(result.content);
  } catch {
    // Pas du JSON, garder tel quel
  }
  
  // 4. Retourner le résultat
  return {
    success: true,
    output,
    metadata: {
      provider: config.provider,
      model: config.model,
      tokensUsed: result.usage.total_tokens,
      duration: result.duration,
      cost: calculateCost(result.usage, config.provider)
    }
  };
}
```

### Exemple d'appel LLM (Anthropic)

```typescript
// lib/llm/anthropic.ts
async function callClaude(params: LLMParams) {
  const anthropic = new Anthropic({
    apiKey: process.env.ANTHROPIC_API_KEY!
  });
  
  const startTime = Date.now();
  
  const message = await anthropic.messages.create({
    model: params.model,
    max_tokens: params.max_tokens,
    temperature: params.temperature,
    system: params.messages.find(m => m.role === 'system')?.content,
    messages: params.messages.filter(m => m.role !== 'system')
  });
  
  return {
    content: message.content[0].text,
    usage: {
      input_tokens: message.usage.input_tokens,
      output_tokens: message.usage.output_tokens,
      total_tokens: message.usage.input_tokens + message.usage.output_tokens
    },
    duration: Date.now() - startTime
  };
}
```

## 📝 Templating dans les prompts

### Syntaxe {{...}}

```typescript
// Accès à l'input direct
userPrompt: "Analyze: {{input.text}}"

// Accès à un output précédent spécifique
userPrompt: "Based on: {{previous.scrape_result.markdown}}"

// Accès aux variables globales
userPrompt: "Use API key: {{context.variables.apiKey}}"

// Expressions JavaScript
userPrompt: "Current date: {{new Date().toISOString()}}"
```

### Exemples de prompts

**Extraction structurée** :
```typescript
systemPrompt: `You are a data extraction expert.
Extract information and return valid JSON only.`,

userPrompt: `Extract from this text:
{{input.markdown}}

Return JSON with:
{
  "title": string,
  "price": number,
  "inStock": boolean,
  "description": string
}`
```

**Résumé** :
```typescript
systemPrompt: "You are a concise summarizer.",

userPrompt: `Summarize this article in 3 bullet points:

{{input.content}}

Focus on key facts only.`
```

**Analyse comparative** :
```typescript
systemPrompt: "You are an analyst comparing products.",

userPrompt: `Compare these two products:

Product A:
{{input.productA}}

Product B:
{{input.productB}}

Return JSON:
{
  "winner": "A" | "B",
  "reasoning": string,
  "scoreA": number (0-10),
  "scoreB": number (0-10)
}`
```

## ⚙️ Paramètres d'inférence

### Temperature (0-2)

```typescript
// Basse (0-0.3) : Précis, déterministe
temperature: 0.2
// Use case: Extraction de données, classification

// Moyenne (0.4-0.8) : Équilibré
temperature: 0.7
// Use case: Résumés, analyses générales

// Haute (0.9-2) : Créatif, varié
temperature: 1.5
// Use case: Génération créative, brainstorming
```

### Max Tokens

```typescript
// Court (< 500)
maxTokens: 300
// Use case: Réponses courtes, extraction simple

// Moyen (500-2000)
maxTokens: 1500
// Use case: Analyses, résumés

// Long (> 2000)
maxTokens: 4000
// Use case: Rapports détaillés, génération longue
```

### Top P (0-1)

```typescript
topP: 0.9  // Considère 90% des tokens les plus probables
// Plus bas = plus focus
// Plus haut = plus de diversité
```

## 🧪 Tests de l'Agent Node

### Test unitaire

```typescript
describe('Agent Node', () => {
  it('should analyze sentiment correctly', async () => {
    const agentNode = {
      type: 'agent',
      data: {
        config: {
          provider: 'anthropic',
          model: 'claude-3-5-sonnet-20241022',
          systemPrompt: 'Analyze sentiment',
          userPrompt: 'Text: {{input.text}}',
          temperature: 0.3,
          maxTokens: 500
        }
      }
    };
    
    const input = {
      text: 'This product is amazing! I love it!'
    };
    
    const result = await executeAgentNode(agentNode, input, mockContext);
    
    expect(result.success).toBe(true);
    expect(result.output.sentiment).toBe('positive');
    expect(result.output.confidence).toBeGreaterThan(0.8);
  });
  
  it('should retry on error', async () => {
    // Mock d'erreur puis succès
    const mockCall = jest.fn()
      .mockRejectedValueOnce(new Error('Rate limit'))
      .mockResolvedValueOnce({ content: 'Success' });
    
    const config = {
      ...defaultConfig,
      retryOnError: true,
      maxRetries: 3
    };
    
    const result = await executeAgentNode(node, input, context);
    
    expect(mockCall).toHaveBeenCalledTimes(2);
    expect(result.success).toBe(true);
  });
});
```

## 💰 Gestion des coûts

### Calcul du coût

```typescript
function calculateCost(usage: TokenUsage, provider: string): number {
  const prices = {
    anthropic: {
      'claude-3-5-sonnet-20241022': {
        input: 3 / 1_000_000,   // $3 per 1M tokens
        output: 15 / 1_000_000  // $15 per 1M tokens
      }
    },
    openai: {
      'gpt-4o': {
        input: 5 / 1_000_000,
        output: 15 / 1_000_000
      }
    },
    groq: {
      // Gratuit
      input: 0,
      output: 0
    }
  };
  
  const modelPrices = prices[provider][model];
  return (
    usage.input_tokens * modelPrices.input +
    usage.output_tokens * modelPrices.output
  );
}
```

### Monitoring des coûts

```typescript
// Dashboard des coûts
{
  executions: [
    {
      id: "exec-123",
      nodes: [
        {
          type: "agent",
          provider: "anthropic",
          tokensUsed: 1500,
          cost: 0.0225  // $0.02
        }
      ],
      totalCost: 0.0225
    }
  ],
  monthlyCost: 45.67
}
```

## 🎓 Best practices

### 1. Prompts clairs et spécifiques

```typescript
// ✅ BON
systemPrompt: `You are a product data extractor.
Extract ONLY these fields: name, price, availability.
Return valid JSON only, no additional text.`

// ❌ MAUVAIS
systemPrompt: "Extract data"
```

### 2. Gestion des erreurs

```typescript
config: {
  retryOnError: true,
  maxRetries: 3,
  timeout: 30000,  // 30 secondes max
}
```

### 3. Optimisation des coûts

```typescript
// Utiliser des modèles moins chers pour tâches simples
{
  provider: "anthropic",
  model: "claude-3-haiku-20240307",  // 10x moins cher
  // Pour: classification, extraction simple
}

// Réserver les gros modèles pour tâches complexes
{
  provider: "anthropic",
  model: "claude-3-opus-20240229",
  // Pour: raisonnement complexe, longues analyses
}
```

### 4. Validation des outputs

```typescript
// Valider avec Zod
const outputSchema = z.object({
  sentiment: z.enum(['positive', 'negative', 'neutral']),
  confidence: z.number().min(0).max(1)
});

try {
  const validated = outputSchema.parse(result.output);
} catch (error) {
  // Output invalide, retry ou erreur
}
```

## 🔑 Points clés à retenir

1. ✅ L'Agent Node utilise des **LLMs** pour l'intelligence
2. ✅ Supporte **Claude, GPT, Groq** avec config facile
3. ✅ Les **prompts** utilisent des templates `{{...}}`
4. ✅ **Temperature** contrôle la créativité
5. ✅ **Retry** automatique en cas d'erreur
6. ✅ **Coût** calculé automatiquement par token
7. ✅ Idéal pour : analyse, extraction, génération

## ➡️ Prochaine étape

Découvrez le **MCP Tool Node** qui permet d'utiliser des outils externes comme Firecrawl.

**[Chapitre 4 : MCP Tool Node →](04-mcp-tool-node.md)**

---

<div align="center">

**[← Chapitre précédent](02-start-node.md)** | **[Sommaire](README.md)** | **[Suivant →](04-mcp-tool-node.md)**

</div>

