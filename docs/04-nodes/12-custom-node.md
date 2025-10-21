# Chapitre 12 : Création d'un node personnalisé (Custom Node)

> Étendez Open Agent Builder en créant vos propres types de nodes.

## 🎯 Objectif

Apprendre à créer un **node personnalisé** de A à Z :
- 🎨 Interface visuelle (React Flow)
- ⚙️ Configuration
- 🔄 Logique d'exécution
- 💾 Persistance
- 🧪 Tests

## 📋 Exemple : Node de génération d'images

Nous allons créer un node qui génère des images avec DALL-E.

## 🏗️ Étape 1 : Définir le type

```typescript
// types/nodes.ts

export type ImageGenNodeConfig = {
  provider: "dalle" | "midjourney" | "stable-diffusion";
  prompt: string;
  size: "256x256" | "512x512" | "1024x1024";
  quality: "standard" | "hd";
  style?: "vivid" | "natural";
};

export type ImageGenNode = {
  id: string;
  type: "image_gen";
  position: { x: number; y: number };
  data: {
    label: string;
    config: ImageGenNodeConfig;
  };
};

// Ajouter au type union des nodes
export type NodeType = 
  | "start"
  | "end"
  | "agent"
  | "mcp_tool"
  | "transform"
  | "if_else"
  | "while_loop"
  | "user_approval"
  | "image_gen";  // ← Nouveau type
```

## 🎨 Étape 2 : Créer le composant React

```typescript
// components/nodes/image-gen-node.tsx
import { Handle, Position, NodeProps } from 'reactflow';
import { Image, Settings } from 'lucide-react';
import { cn } from '@/lib/utils';
import { ImageGenNode } from '@/types/nodes';

export function ImageGenNode({ data, selected }: NodeProps<ImageGenNode>) {
  const config = data.config;
  
  return (
    <div className={cn(
      "px-4 py-3 rounded-lg shadow-lg min-w-[220px]",
      "bg-purple-500 text-white",
      "border-2",
      selected ? "border-purple-700" : "border-purple-600"
    )}>
      {/* Header */}
      <div className="flex items-center justify-between mb-2">
        <div className="flex items-center gap-2">
          <Image className="w-5 h-5" />
          <span className="font-semibold">{data.label}</span>
        </div>
        <Settings className="w-4 h-4 opacity-70" />
      </div>
      
      {/* Info */}
      <div className="text-xs space-y-1 opacity-90">
        <div>🎨 {config.provider}</div>
        <div>📏 {config.size}</div>
        <div className="truncate" title={config.prompt}>
          {config.prompt.slice(0, 30)}...
        </div>
      </div>
      
      {/* Handles */}
      <Handle 
        type="target" 
        position={Position.Left}
        className="w-3 h-3 bg-purple-700"
      />
      <Handle 
        type="source" 
        position={Position.Right}
        className="w-3 h-3 bg-purple-700"
      />
    </div>
  );
}
```

## ⚙️ Étape 3 : Panel de configuration

```typescript
// components/nodes/config/image-gen-config.tsx
import { Label } from '@/components/ui/label';
import { Input } from '@/components/ui/input';
import { Select } from '@/components/ui/select';
import { Textarea } from '@/components/ui/textarea';

interface Props {
  config: ImageGenNodeConfig;
  onChange: (config: Partial<ImageGenNodeConfig>) => void;
}

export function ImageGenConfigPanel({ config, onChange }: Props) {
  return (
    <div className="space-y-4">
      {/* Provider */}
      <div>
        <Label>Provider</Label>
        <Select
          value={config.provider}
          onValueChange={(value) => onChange({ provider: value })}
        >
          <option value="dalle">DALL-E (OpenAI)</option>
          <option value="midjourney">Midjourney</option>
          <option value="stable-diffusion">Stable Diffusion</option>
        </Select>
      </div>
      
      {/* Prompt */}
      <div>
        <Label>Prompt</Label>
        <Textarea
          value={config.prompt}
          onChange={(e) => onChange({ prompt: e.target.value })}
          placeholder="A beautiful sunset over mountains..."
          rows={4}
        />
        <p className="text-xs text-muted-foreground mt-1">
          Supports templates: {{'{{'}}input.description{{'}}'}}
        </p>
      </div>
      
      {/* Size */}
      <div>
        <Label>Image Size</Label>
        <Select
          value={config.size}
          onValueChange={(value) => onChange({ size: value })}
        >
          <option value="256x256">256x256 (Fast)</option>
          <option value="512x512">512x512 (Balanced)</option>
          <option value="1024x1024">1024x1024 (HD)</option>
        </Select>
      </div>
      
      {/* Quality (if DALL-E) */}
      {config.provider === 'dalle' && (
        <div>
          <Label>Quality</Label>
          <Select
            value={config.quality}
            onValueChange={(value) => onChange({ quality: value })}
          >
            <option value="standard">Standard</option>
            <option value="hd">HD (2x cost)</option>
          </Select>
        </div>
      )}
      
      {/* Style */}
      <div>
        <Label>Style</Label>
        <Select
          value={config.style || "vivid"}
          onValueChange={(value) => onChange({ style: value })}
        >
          <option value="vivid">Vivid</option>
          <option value="natural">Natural</option>
        </Select>
      </div>
    </div>
  );
}
```

## 🔄 Étape 4 : Logique d'exécution

```typescript
// lib/nodes/executors/image-gen-executor.ts
import OpenAI from 'openai';
import { ImageGenNode } from '@/types/nodes';
import { ExecutionContext, NodeExecutionResult } from '@/types/execution';

export async function executeImageGenNode(
  node: ImageGenNode,
  input: any,
  context: ExecutionContext
): Promise<NodeExecutionResult> {
  
  const config = node.data.config;
  
  // 1. Résoudre le prompt (templates)
  const resolvedPrompt = resolveTemplate(config.prompt, { input, context });
  
  // 2. Appeler l'API selon le provider
  let imageUrl: string;
  let metadata: any;
  
  try {
    switch (config.provider) {
      case 'dalle':
        const result = await generateWithDALLE(resolvedPrompt, config);
        imageUrl = result.url;
        metadata = result.metadata;
        break;
        
      case 'midjourney':
        // TODO: Implement Midjourney
        throw new Error('Midjourney not implemented yet');
        
      case 'stable-diffusion':
        // TODO: Implement Stable Diffusion
        throw new Error('Stable Diffusion not implemented yet');
        
      default:
        throw new Error(`Unknown provider: ${config.provider}`);
    }
  } catch (error) {
    return {
      success: false,
      error: error.message
    };
  }
  
  // 3. Retourner le résultat
  return {
    success: true,
    output: {
      imageUrl,
      prompt: resolvedPrompt,
      provider: config.provider,
      size: config.size,
      metadata
    },
    metadata: {
      provider: config.provider,
      cost: metadata.cost,
      duration: metadata.duration
    }
  };
}

// Helper : DALL-E
async function generateWithDALLE(
  prompt: string,
  config: ImageGenNodeConfig
) {
  const openai = new OpenAI({
    apiKey: process.env.OPENAI_API_KEY!
  });
  
  const startTime = Date.now();
  
  const response = await openai.images.generate({
    model: "dall-e-3",
    prompt,
    size: config.size,
    quality: config.quality,
    style: config.style,
    n: 1
  });
  
  const duration = Date.now() - startTime;
  
  // Calculate cost (example prices)
  const costs = {
    "256x256": { standard: 0.016, hd: 0.018 },
    "512x512": { standard: 0.018, hd: 0.020 },
    "1024x1024": { standard: 0.020, hd: 0.040 }
  };
  
  const cost = costs[config.size][config.quality];
  
  return {
    url: response.data[0].url,
    metadata: {
      revisedPrompt: response.data[0].revised_prompt,
      cost,
      duration
    }
  };
}
```

## 📦 Étape 5 : Enregistrer le node

```typescript
// lib/nodes/node-registry.ts

import { ImageGenNode } from '@/components/nodes/image-gen-node';
import { executeImageGenNode } from './executors/image-gen-executor';

export const nodeTypes = {
  start: StartNode,
  end: EndNode,
  agent: AgentNode,
  mcp_tool: MCPToolNode,
  transform: TransformNode,
  if_else: IfElseNode,
  while_loop: WhileLoopNode,
  user_approval: UserApprovalNode,
  image_gen: ImageGenNode  // ← Register
};

export const nodeExecutors = {
  start: executeStartNode,
  end: executeEndNode,
  agent: executeAgentNode,
  mcp_tool: executeMCPToolNode,
  transform: executeTransformNode,
  if_else: executeIfElseNode,
  while_loop: executeWhileLoopNode,
  user_approval: executeUserApprovalNode,
  image_gen: executeImageGenNode  // ← Register
};

// Config defaults
export const defaultNodeConfigs = {
  image_gen: {
    provider: 'dalle',
    prompt: 'A beautiful image',
    size: '1024x1024',
    quality: 'standard',
    style: 'vivid'
  }
};
```

## 🎨 Étape 6 : Ajouter à la palette

```typescript
// components/workflow/workflow-sidebar.tsx

const nodeCategories = [
  {
    title: "Control Flow",
    nodes: [
      { type: "start", icon: Zap, label: "Start" },
      { type: "end", icon: CheckCircle, label: "End" }
    ]
  },
  {
    title: "AI & Processing",
    nodes: [
      { type: "agent", icon: Bot, label: "Agent (LLM)" },
      { type: "image_gen", icon: Image, label: "Image Generation" },  // ← Nouveau
      { type: "transform", icon: Settings, label: "Transform" }
    ]
  },
  // ...
];
```

## 🧪 Étape 7 : Tests

```typescript
// __tests__/nodes/image-gen-node.test.ts

describe('Image Gen Node', () => {
  it('should generate image with DALL-E', async () => {
    const node: ImageGenNode = {
      id: 'img-1',
      type: 'image_gen',
      position: { x: 0, y: 0 },
      data: {
        label: 'Generate Image',
        config: {
          provider: 'dalle',
          prompt: 'A sunset over mountains',
          size: '1024x1024',
          quality: 'standard',
          style: 'vivid'
        }
      }
    };
    
    const input = {};
    const result = await executeImageGenNode(node, input, mockContext);
    
    expect(result.success).toBe(true);
    expect(result.output.imageUrl).toBeDefined();
    expect(result.output.provider).toBe('dalle');
    expect(result.metadata.cost).toBeGreaterThan(0);
  });
  
  it('should resolve templates in prompt', async () => {
    const node: ImageGenNode = {
      // ...
      data: {
        config: {
          prompt: 'Generate image of {{input.subject}}'
        }
      }
    };
    
    const input = { subject: 'a cat' };
    const result = await executeImageGenNode(node, input, mockContext);
    
    expect(result.output.prompt).toBe('Generate image of a cat');
  });
});
```

## 📚 Workflow d'exemple

```
[Start]
  ↓
[Agent: Describe Product]
  │ Output: { description: "Modern minimalist chair..." }
  ↓
[Image Gen: Create Product Visual]
  │ Prompt: "Product photography: {{input.description}}"
  │ Output: { imageUrl: "https://...", ... }
  ↓
[Transform: Format Result]
  │ Output: { product: {...}, image: "..." }
  ↓
[End]
```

## 🔑 Points clés

1. ✅ **4 éléments** à créer : Type, Composant, Config Panel, Executor
2. ✅ **Enregistrer** dans `nodeTypes` et `nodeExecutors`
3. ✅ **Ajouter à la palette** pour drag & drop
4. ✅ **Templates** supportés dans la config
5. ✅ **Tester** unitairement
6. ✅ **Documenter** l'utilisation

## 🎓 Best practices

### 1. Types stricts

```typescript
// ✅ BON - Types TypeScript complets
export type MyNodeConfig = {
  param1: string;
  param2: number;
  param3?: boolean;
};
```

### 2. Validation

```typescript
// Valider la config avant exécution
function validateImageGenConfig(config: ImageGenNodeConfig): ValidationResult {
  if (!config.prompt || config.prompt.length === 0) {
    return { valid: false, errors: ['Prompt is required'] };
  }
  
  if (!['dalle', 'midjourney', 'stable-diffusion'].includes(config.provider)) {
    return { valid: false, errors: ['Invalid provider'] };
  }
  
  return { valid: true };
}
```

### 3. Error handling

```typescript
try {
  const result = await generateImage(...);
  return { success: true, output: result };
} catch (error) {
  return {
    success: false,
    error: error.message,
    retryable: error.status === 429  // Rate limit
  };
}
```

### 4. Documentation

```typescript
/**
 * Image Generation Node
 * 
 * Generates images using AI (DALL-E, Midjourney, Stable Diffusion)
 * 
 * Config:
 * - provider: "dalle" | "midjourney" | "stable-diffusion"
 * - prompt: Text description (supports templates)
 * - size: Image dimensions
 * - quality: "standard" | "hd"
 * 
 * Input: Any (prompt can reference {{input.field}})
 * Output: { imageUrl: string, prompt: string, metadata: {...} }
 * 
 * Cost: $0.020-0.040 per image (DALL-E pricing)
 */
```

## 🎉 Félicitations !

Vous savez maintenant créer des **nodes personnalisés** ! Vous pouvez étendre Open Agent Builder avec n'importe quelle fonctionnalité.

**Idées de nodes personnalisés** :
- 📹 Génération de vidéos
- 🎵 Génération de musique
- 🗣️ Text-to-speech
- 📊 Génération de graphiques
- 📧 Envoi d'emails avancé
- 💬 Intégration Slack/Discord
- 🗄️ Queries SQL custom
- 🔐 Chiffrement/déchiffrement

---

<div align="center">

**[← Chapitre précédent](11-front-back-interaction.md)** | **[Sommaire](README.md)**

**🎊 Vous avez terminé la Partie 4 ! 🎊**

**[→ Partie 5 : Interface React Flow](../05-interface/README.md)**

</div>

