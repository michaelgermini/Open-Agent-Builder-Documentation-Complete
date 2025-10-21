# Tutoriel 1 : Créer un chatbot simple

> Construisez votre premier agent conversationnel avec Open Agent Builder.

## 🎯 Objectif

Créer un chatbot simple qui répond aux questions en utilisant Claude.

## 📋 Prérequis

- ✅ Open Agent Builder installé
- ✅ API Key Claude configurée

## 🔨 Étapes

### 1. Créer un nouveau workflow

```typescript
// Depuis l'UI : Dashboard → New Workflow
const workflow = {
  name: 'Simple Chatbot',
  description: 'A basic conversational agent'
};
```

### 2. Ajouter le Start node

1. Drag & drop **Start** depuis la palette
2. Configurer l'input :

```json
{
  "message": "Hello, how are you?"
}
```

### 3. Ajouter l'Agent node

1. Drag & drop **Agent** depuis la palette
2. Connecter **Start** → **Agent**
3. Configurer l'agent :

```yaml
Label: Chatbot Agent
Model: claude-3-5-sonnet
System Prompt: |
  You are a friendly and helpful assistant.
  Answer questions concisely and politely.
Temperature: 0.7
Max Tokens: 1000
Input: {{input.message}}
```

### 4. Ajouter le End node

1. Drag & drop **End**
2. Connecter **Agent** → **End**
3. Configurer l'output :

```json
{
  "response": "{{agent.response}}"
}
```

### 5. Tester le workflow

1. Cliquer sur **Run Workflow**
2. Observer la réponse dans l'execution panel
3. Vérifier l'output :

```json
{
  "response": "Hello! I'm doing well, thank you for asking. How can I assist you today?"
}
```

## 🎨 Structure finale

```
┌─────────┐      ┌─────────┐      ┌─────────┐
│  Start  │ ───▶ │  Agent  │ ───▶ │   End   │
└─────────┘      └─────────┘      └─────────┘
```

## 🚀 Améliorations possibles

### 1. Ajouter de la mémoire (conversation history)

```yaml
Agent Node:
  System Prompt: |
    You are a helpful assistant.
    Previous conversation:
    {{input.history}}
  
  Input: {{input.message}}
```

### 2. Ajouter une personnalité

```yaml
System Prompt: |
  You are a pirate assistant who speaks in pirate language.
  Always add "Arr!" to your responses.
```

### 3. Limiter la longueur des réponses

```yaml
System Prompt: |
  You are a concise assistant.
  Keep all responses under 50 words.
```

## 📊 Code équivalent

```typescript
// Si vous vouliez le faire avec l'API
const result = await anthropic.messages.create({
  model: 'claude-3-5-sonnet-20241022',
  max_tokens: 1000,
  temperature: 0.7,
  system: 'You are a friendly and helpful assistant.',
  messages: [
    { role: 'user', content: 'Hello, how are you?' }
  ]
});

console.log(result.content[0].text);
```

## 🔑 Points clés

1. ✅ **Start** → **Agent** → **End** = structure de base
2. ✅ **System Prompt** définit la personnalité
3. ✅ **Temperature** contrôle la créativité
4. ✅ **Templating** `{{input.message}}` pour inputs dynamiques

## ➡️ Prochaine étape

**[Tutoriel 2 : Agent de recherche web →](02-web-research-agent.md)**

---

<div align="center">

**[← Sommaire](README.md)** | **[Suivant →](02-web-research-agent.md)**

</div>

