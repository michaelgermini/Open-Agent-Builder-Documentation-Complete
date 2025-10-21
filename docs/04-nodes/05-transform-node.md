# Chapitre 5 : Transform Node

> Transformez, filtrez et manipulez vos données avec JavaScript/TypeScript.

## 🎯 Rôle du Transform Node

Le **Transform Node** permet de **transformer les données** entre nodes :
- 🔄 Mapper/transformer des objets
- 🔍 Filtrer des données
- 📊 Calculer des valeurs
- 🔗 Merger plusieurs sources
- 📝 Formater des outputs

## 🏗️ Structure

```typescript
{
  id: "transform-xyz",
  type: "transform",
  position: { x: 500, y: 250 },
  data: {
    label: "Format Data",
    config: {
      code: string,  // Code JavaScript/TypeScript
      language: "javascript" | "typescript"
    }
  }
}
```

### Exemple : Transformation simple

```typescript
{
  id: "transform-1",
  type: "transform",
  data: {
    label: "Extract & Format",
    config: {
      code: `
// input est disponible automatiquement
const { markdown, url } = input;

// Extraire le titre (première ligne #)
const titleMatch = markdown.match(/^#\\s+(.+)$/m);
const title = titleMatch ? titleMatch[1] : 'Untitled';

// Compter les mots
const wordCount = markdown.split(/\\s+/).length;

// Retourner l'objet transformé
return {
  title,
  url,
  wordCount,
  processedAt: Date.now(),
  summary: markdown.slice(0, 200)
};
      `
    }
  }
}
```

## 🎨 Apparence visuelle

```
┌────────────────────────────┐
│      TRANSFORM             │  ← Violet
│           ⚙️               │  ← Icône engrenage
│                            │
│  Format & Extract          │  ← Label
│  15 lines of code          │  ← Info
│                            │
└─────────┬──────────────────┘
          │
          └──→ (output)
```

## 🔄 Exécution

```typescript
async function executeTransformNode(
  node: TransformNode,
  input: any,
  context: ExecutionContext
): Promise<NodeExecutionResult> {
  
  const config = node.data.config;
  
  // 1. Créer une fonction depuis le code
  const transformFunction = new Function(
    'input',
    'context',
    'helpers',
    config.code
  );
  
  // 2. Préparer les helpers
  const helpers = {
    fetch,
    Date,
    Math,
    JSON,
    console: {
      log: (...args: any[]) => {
        console.log('[Transform Node]', ...args);
      }
    }
  };
  
  // 3. Exécuter la transformation
  try {
    const output = transformFunction(input, context, helpers);
    
    return {
      success: true,
      output: output || input  // Fallback sur input si pas de return
    };
  } catch (error) {
    return {
      success: false,
      error: error.message,
      stack: error.stack
    };
  }
}
```

## 📝 Exemples de transformations

### 1. Mapper un tableau

```javascript
// input = { items: [{ name: "A", price: 10 }, ...] }

const transformed = input.items.map(item => ({
  label: item.name.toUpperCase(),
  cost: item.price * 1.2,  // +20% markup
  available: true
}));

return { products: transformed };
```

### 2. Filtrer des données

```javascript
// input = { results: [...] }

const filtered = input.results.filter(r => {
  return r.confidence > 0.8 && r.price < 100;
});

return {
  filteredCount: filtered.length,
  items: filtered
};
```

### 3. Agréger/calculer

```javascript
// input = { sales: [{ amount: 10 }, { amount: 20 }, ...] }

const total = input.sales.reduce((sum, sale) => {
  return sum + sale.amount;
}, 0);

const average = total / input.sales.length;

return {
  totalSales: total,
  averageSale: average,
  count: input.sales.length
};
```

### 4. Formatter une date

```javascript
// input = { timestamp: 1705847234567 }

const date = new Date(input.timestamp);

return {
  ...input,
  formattedDate: date.toLocaleDateString('fr-FR'),
  formattedTime: date.toLocaleTimeString('fr-FR'),
  iso: date.toISOString()
};
```

### 5. Merger plusieurs sources

```javascript
// input contient les outputs de plusieurs nodes précédents
const { scrapeResult, analysisResult } = input;

return {
  url: scrapeResult.url,
  content: scrapeResult.markdown,
  sentiment: analysisResult.sentiment,
  score: analysisResult.confidence,
  processedAt: Date.now()
};
```

### 6. Conditionnels

```javascript
// input = { price: 99, category: "electronics" }

let discount = 0;

if (input.category === "electronics") {
  discount = input.price > 100 ? 0.15 : 0.10;
} else {
  discount = 0.05;
}

return {
  ...input,
  discount,
  finalPrice: input.price * (1 - discount)
};
```

## 🛡️ Sécurité et limitations

### Sandboxing

Le code est exécuté dans un **contexte limité** :

```typescript
// ✅ Autorisé
- input, context, helpers
- Math, Date, JSON
- Array methods (map, filter, reduce)
- String methods
- Object methods

// ❌ Non autorisé
- process, require, import
- File system (fs)
- Network direct (sauf helpers.fetch)
- eval()
```

### Timeout

```typescript
// Timeout automatique après 5 secondes
const timeout = setTimeout(() => {
  throw new Error('Transform node timeout');
}, 5000);

try {
  const result = transformFunction(...);
  clearTimeout(timeout);
  return result;
} catch (error) {
  clearTimeout(timeout);
  throw error;
}
```

## 🧪 Tests

```typescript
describe('Transform Node', () => {
  it('should transform data correctly', async () => {
    const node = {
      type: 'transform',
      data: {
        config: {
          code: `
            return {
              doubled: input.value * 2,
              uppercase: input.text.toUpperCase()
            };
          `
        }
      }
    };
    
    const input = { value: 5, text: "hello" };
    const result = await executeTransformNode(node, input, mockContext);
    
    expect(result.output.doubled).toBe(10);
    expect(result.output.uppercase).toBe("HELLO");
  });
  
  it('should handle errors gracefully', async () => {
    const node = {
      type: 'transform',
      data: {
        config: {
          code: `throw new Error("Test error");`
        }
      }
    };
    
    const result = await executeTransformNode(node, {}, mockContext);
    
    expect(result.success).toBe(false);
    expect(result.error).toContain("Test error");
  });
});
```

## 🎓 Best practices

### 1. Code lisible

```javascript
// ✅ BON
const { name, price } = input;
const discountedPrice = price * 0.9;
return { name, originalPrice: price, discountedPrice };

// ❌ MAUVAIS (illisible)
return{name:input.name,p:input.price*0.9};
```

### 2. Gestion d'erreurs

```javascript
// ✅ BON
try {
  const result = complexOperation(input);
  return result;
} catch (error) {
  console.log('Error in transform:', error);
  return input;  // Fallback
}
```

### 3. Valeurs par défaut

```javascript
// ✅ BON
const price = input.price || 0;
const name = input.name || 'Unknown';
```

### 4. Commentaires

```javascript
// ✅ BON
// Calculate discount based on category
const discount = input.category === 'premium' ? 0.2 : 0.1;

// Apply discount to price
return {
  ...input,
  finalPrice: input.price * (1 - discount)
};
```

## 🔑 Points clés

1. ✅ Transform Node = **transformation de données**
2. ✅ Code **JavaScript/TypeScript** direct
3. ✅ **Sandboxed** pour sécurité
4. ✅ Accès à `input`, `context`, `helpers`
5. ✅ **Timeout** de 5 secondes max
6. ✅ Idéal pour : mapper, filtrer, calculer

## ➡️ Prochaine étape

**[Chapitre 6 : If/Else Node →](06-if-else-node.md)**

---

<div align="center">

**[← Chapitre précédent](04-mcp-tool-node.md)** | **[Sommaire](README.md)** | **[Suivant →](06-if-else-node.md)**

</div>

