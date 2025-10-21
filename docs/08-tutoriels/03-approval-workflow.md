# Tutoriel 3 : Workflow avec validation humaine

> Intégrez la validation humaine dans un workflow automatisé.

## 🎯 Objectif

Créer un workflow qui :
1. Génère un email automatique
2. Demande l'approbation humaine
3. Envoie l'email si approuvé

## 📋 Structure

```
Start → Generate Email → User Approval → If Approved → Send Email → End
                                       → If Rejected → End
```

## 🔨 Étapes

### 1. Start Node

```json
{
  "recipient": "client@example.com",
  "topic": "Project Update"
}
```

### 2. Agent Node : Generate Email

```yaml
Label: Generate Email
Model: claude-3-5-sonnet
System Prompt: |
  Generate a professional email about: {{input.topic}}
  
  Include:
  - Friendly greeting
  - Brief update
  - Call to action
  - Professional closing
  
  Keep it under 200 words.

Temperature: 0.7
```

### 3. User Approval Node

```yaml
Label: Approve Email
Message: "Please review and approve the email before sending"
Timeout: 3600000  # 1 hour
```

### 4. If/Else Node : Check Approval

```yaml
Label: Check Approval
Condition: "{{approval.approved}} === true"
```

### 5a. MCP Tool Node : Send Email (if approved)

```yaml
Label: Send Email
Server: email
Tool: send_email
Parameters:
  to: "{{input.recipient}}"
  subject: "{{input.topic}}"
  body: "{{generate.response}}"
```

### 5b. End Node : Rejected

```json
{
  "status": "rejected",
  "message": "Email was not approved"
}
```

### 6. End Node : Sent

```json
{
  "status": "sent",
  "to": "{{input.recipient}}",
  "body": "{{generate.response}}"
}
```

## 📊 Workflow complet

```typescript
const workflow = {
  nodes: [
    {
      id: 'start',
      type: 'start',
      data: {
        input: {
          recipient: 'client@example.com',
          topic: 'Project Update'
        }
      }
    },
    {
      id: 'generate',
      type: 'agent',
      data: {
        label: 'Generate Email',
        config: {
          model: 'claude-3-5-sonnet',
          systemPrompt: 'Generate a professional email...',
          temperature: 0.7
        }
      }
    },
    {
      id: 'approval',
      type: 'user_approval',
      data: {
        label: 'Approve Email',
        message: 'Please review and approve',
        timeout: 3600000
      }
    },
    {
      id: 'check',
      type: 'if_else',
      data: {
        condition: '{{approval.approved}} === true'
      }
    },
    {
      id: 'send',
      type: 'mcp_tool',
      data: {
        label: 'Send Email',
        server: 'email',
        tool: 'send_email',
        parameters: {
          to: '{{input.recipient}}',
          subject: '{{input.topic}}',
          body: '{{generate.response}}'
        }
      }
    },
    {
      id: 'end-sent',
      type: 'end',
      data: { output: { status: 'sent' } }
    },
    {
      id: 'end-rejected',
      type: 'end',
      data: { output: { status: 'rejected' } }
    }
  ],
  edges: [
    { source: 'start', target: 'generate' },
    { source: 'generate', target: 'approval' },
    { source: 'approval', target: 'check' },
    { source: 'check', target: 'send', sourceHandle: 'true' },
    { source: 'check', target: 'end-rejected', sourceHandle: 'false' },
    { source: 'send', target: 'end-sent' }
  ]
};
```

## 🎨 UI pendant l'exécution

Lorsque le workflow atteint le User Approval node :

1. **Execution Status** passe à `paused`
2. **Approval Panel** s'affiche :

```tsx
┌─────────────────────────────────────┐
│ ⚠️  Approval Required               │
├─────────────────────────────────────┤
│ Please review and approve the email │
│ before sending                       │
│                                      │
│ ┌───────────────────────────────┐  │
│ │ Dear Client,                   │  │
│ │                                │  │
│ │ I wanted to provide a quick   │  │
│ │ update on our project...       │  │
│ └───────────────────────────────┘  │
│                                      │
│ [✓ Approve]  [✗ Reject]             │
└─────────────────────────────────────┘
```

## 🚀 Améliorations

### 1. Ajouter un retry si rejeté

```yaml
If Rejected:
  → Regenerate Email (with feedback)
  → User Approval (again)
```

### 2. Multi-niveau d'approbation

```yaml
First Approval: Manager
  → If Approved → Second Approval: Director
    → If Approved → Send Email
```

### 3. Notification quand approbation requise

```yaml
After User Approval Node:
  → Slack Notification
    Message: "@user Please approve email"
```

## 🔑 Points clés

1. ✅ **User Approval Node** pause l'exécution
2. ✅ **If/Else** pour vérifier l'approbation
3. ✅ **Timeout** pour éviter attente infinie
4. ✅ **Multiple End nodes** pour différents résultats

## ➡️ Prochaine étape

**[Tutoriel 4 : Pipeline de données avec boucle →](04-data-pipeline.md)**

---

<div align="center">

**[← Tutoriel précédent](02-web-research-agent.md)** | **[Sommaire](README.md)** | **[Suivant →](04-data-pipeline.md)**

</div>

