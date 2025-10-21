# Chapitre 2 : SDK JavaScript/TypeScript

> Client officiel pour Node.js et navigateurs.

## 📦 Installation

```bash
npm install @openagentbuilder/sdk
# ou
yarn add @openagentbuilder/sdk
```

## 🚀 Quick Start

```typescript
import { OABClient } from '@openagentbuilder/sdk';

const client = new OABClient({
  apiKey: process.env.OAB_API_KEY!
});

// Exécuter un workflow
const execution = await client.workflows.execute('wf_abc123', {
  input: { topic: 'AI trends' }
});

console.log('Execution ID:', execution.id);
```

## 📚 API Complète

### Workflows

```typescript
// Lister les workflows
const workflows = await client.workflows.list();

// Obtenir un workflow
const workflow = await client.workflows.get('wf_abc123');

// Exécuter (async)
const exec = await client.workflows.execute('wf_abc123', {
  input: { key: 'value' },
  webhookUrl: 'https://...',
  async: true
});

// Exécuter (sync)
const result = await client.workflows.executeSync('wf_abc123', {
  input: { key: 'value' }
});
```

### Executions

```typescript
// Obtenir une exécution
const execution = await client.executions.get('exec_xyz789');

// Lister les exécutions
const executions = await client.executions.list({
  workflowId: 'wf_abc123',
  status: 'completed',
  page: 1,
  pageSize: 20
});

// Annuler une exécution
await client.executions.cancel('exec_xyz789');

// Attendre la fin
const result = await client.executions.waitForCompletion('exec_xyz789', {
  timeout: 60000,  // 60s
  pollInterval: 1000  // 1s
});
```

### Approvals

```typescript
// Lister les approbations en attente
const approvals = await client.approvals.list({ status: 'pending' });

// Approuver
await client.approvals.approve('approval_123');

// Rejeter
await client.approvals.reject('approval_123', {
  reason: 'Not ready'
});
```

## 🎨 Utilisation avancée

### Avec callback

```typescript
const execution = await client.workflows.execute('wf_abc123', {
  input: { topic: 'AI' }
}, {
  onProgress: (log) => {
    console.log(`[${log.nodeId}] ${log.message}`);
  },
  onComplete: (result) => {
    console.log('Done!', result);
  },
  onError: (error) => {
    console.error('Failed:', error);
  }
});
```

### Streaming

```typescript
const stream = await client.workflows.stream('wf_abc123', {
  input: { topic: 'AI' }
});

for await (const event of stream) {
  console.log('Event:', event);
}
```

## 🔑 Points clés

1. ✅ **SDK officiel** JavaScript/TypeScript
2. ✅ **Promise-based** API
3. ✅ **Streaming** support
4. ✅ **TypeScript** types inclus

## ➡️ Prochaine étape

**[Chapitre 3 : SDK Python →](03-sdk-python.md)**

---

<div align="center">

**[← Chapitre précédent](01-rest-api.md)** | **[Sommaire](README.md)** | **[Suivant →](03-sdk-python.md)**

</div>

