# Chapitre 6 : If/Else Node

> Créez des branchements conditionnels dans vos workflows.

## 🎯 Rôle

Le **If/Else Node** permet de créer des **branchements conditionnels** :
- ✅ Exécuter différentes actions selon une condition
- 🔀 Router le flow basé sur des données
- 🎯 Décisions intelligentes dans le workflow

## 🏗️ Structure

```typescript
{
  id: "if-else-xyz",
  type: "if_else",
  position: { x: 600, y: 300 },
  data: {
    label: "Check Price",
    config: {
      condition: "input.price > 100",  // Expression JavaScript
      // Ou fonction complexe:
      conditionFunction?: string
    }
  }
}
```

## 🎨 Apparence

```
        ┌─────────────┐
        │   IF/ELSE   │  ← Jaune (losange)
        │   Price>100?│
        └──────┬──────┘
           ↙      ↘
        TRUE      FALSE
          ↓         ↓
    [Node A]  [Node B]
```

## 🔄 Exécution

```typescript
async function executeIfElseNode(
  node: IfElseNode,
  input: any,
  context: ExecutionContext
): Promise<NodeExecutionResult> {
  
  const config = node.data.config;
  
  // Évaluer la condition
  const condition = config.condition;
  let result: boolean;
  
  try {
    const evalFunction = new Function('input', 'context', `
      return ${condition};
    `);
    
    result = evalFunction(input, context);
  } catch (error) {
    throw new Error(`Condition evaluation failed: ${error.message}`);
  }
  
  return {
    success: true,
    output: input,  // Pass through input
    branch: result ? 'true' : 'false',  // Quelle branche suivre
    metadata: {
      conditionResult: result,
      condition: config.condition
    }
  };
}
```

## 📝 Exemples de conditions

### Comparaisons simples

```javascript
// Nombres
"input.price > 100"
"input.score >= 0.8"
"input.count === 5"

// Strings
"input.status === 'completed'"
"input.category !== 'archived'"

// Booléens
"input.isValid"
"!input.hasErrors"
```

### Conditions complexes

```javascript
// ET logique
"input.price > 100 && input.inStock"

// OU logique
"input.category === 'electronics' || input.category === 'books'"

// Includes
"input.tags.includes('urgent')"

// Regex
"/urgent/i.test(input.text)"
```

### Fonctions avancées

```javascript
// Utiliser une fonction
conditionFunction: `
const { price, discount } = input;
const finalPrice = price * (1 - discount);
return finalPrice < 50;
`
```

## 🌐 Exemple de workflow

```
[Start]
  ↓
[Scrape Product]
  ↓
[If: price > 100?]
  ├─ TRUE  → [Alert: Expensive]
  └─ FALSE → [Add to Cart]
  ↓
[End]
```

## 🔑 Points clés

1. ✅ Branchement **conditionnel** (vrai/faux)
2. ✅ **Expression JavaScript** pour condition
3. ✅ **2 outputs** : true et false
4. ✅ Input **pass-through** (non modifié)

## ➡️ Prochaine étape

**[Chapitre 7 : While Loop Node →](07-while-loop-node.md)**

---

<div align="center">

**[← Chapitre précédent](05-transform-node.md)** | **[Sommaire](README.md)** | **[Suivant →](07-while-loop-node.md)**

</div>

