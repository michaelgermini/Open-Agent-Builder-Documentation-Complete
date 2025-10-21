# Tutoriel 6 : Automation via API et Webhooks

> Déclenchez et automatisez vos workflows via l'API.

## 🎯 Objectif

Apprendre à :
1. Déclencher un workflow via API
2. Recevoir les résultats par webhook
3. Intégrer dans une application externe

## 📋 Architecture

```
External App → API Call → Workflow Execution → Webhook → External App
```

## 🔨 Configuration de l'API

### 1. Obtenir l'API Key

```bash
# Dashboard → Settings → API Keys → Create New Key
API_KEY=oab_live_abc123...
```

### 2. API Endpoint

```
POST https://api.openagentbuilder.com/v1/workflows/{workflowId}/execute
```

## 📡 Déclencher un workflow

### cURL

```bash
curl -X POST \
  https://api.openagentbuilder.com/v1/workflows/wf_abc123/execute \
  -H "Authorization: Bearer ${API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "input": {
      "topic": "AI trends 2024",
      "format": "summary"
    },
    "webhookUrl": "https://myapp.com/webhook/workflow-complete"
  }'
```

### JavaScript/TypeScript

```typescript
// lib/oab-client.ts
import axios from 'axios';

export class OABClient {
  constructor(private apiKey: string) {}
  
  async executeWorkflow(
    workflowId: string,
    input: any,
    options?: {
      webhookUrl?: string;
      async?: boolean;
    }
  ) {
    const response = await axios.post(
      `https://api.openagentbuilder.com/v1/workflows/${workflowId}/execute`,
      {
        input,
        webhookUrl: options?.webhookUrl,
        async: options?.async ?? true
      },
      {
        headers: {
          'Authorization': `Bearer ${this.apiKey}`,
          'Content-Type': 'application/json'
        }
      }
    );
    
    return response.data;
  }
  
  async getExecution(executionId: string) {
    const response = await axios.get(
      `https://api.openagentbuilder.com/v1/executions/${executionId}`,
      {
        headers: {
          'Authorization': `Bearer ${this.apiKey}`
        }
      }
    );
    
    return response.data;
  }
}

// Utilisation
const client = new OABClient(process.env.OAB_API_KEY!);

const execution = await client.executeWorkflow('wf_abc123', {
  topic: 'AI trends 2024'
}, {
  webhookUrl: 'https://myapp.com/webhook',
  async: true
});

console.log('Execution ID:', execution.id);
```

### Python

```python
# oab_client.py
import requests

class OABClient:
    def __init__(self, api_key: str):
        self.api_key = api_key
        self.base_url = "https://api.openagentbuilder.com/v1"
    
    def execute_workflow(
        self,
        workflow_id: str,
        input_data: dict,
        webhook_url: str = None,
        async_execution: bool = True
    ):
        response = requests.post(
            f"{self.base_url}/workflows/{workflow_id}/execute",
            json={
                "input": input_data,
                "webhookUrl": webhook_url,
                "async": async_execution
            },
            headers={
                "Authorization": f"Bearer {self.api_key}",
                "Content-Type": "application/json"
            }
        )
        response.raise_for_status()
        return response.json()
    
    def get_execution(self, execution_id: str):
        response = requests.get(
            f"{self.base_url}/executions/{execution_id}",
            headers={"Authorization": f"Bearer {self.api_key}"}
        )
        response.raise_for_status()
        return response.json()

# Usage
client = OABClient(api_key=os.getenv("OAB_API_KEY"))

execution = client.execute_workflow(
    workflow_id="wf_abc123",
    input_data={"topic": "AI trends 2024"},
    webhook_url="https://myapp.com/webhook"
)

print(f"Execution ID: {execution['id']}")
```

## 🎣 Recevoir les résultats par Webhook

### Next.js API Route

```typescript
// app/api/webhooks/workflow-complete/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { headers } from 'next/headers';

export async function POST(req: NextRequest) {
  // 1. Vérifier la signature (sécurité)
  const signature = headers().get('x-oab-signature');
  const isValid = verifyWebhookSignature(
    await req.text(),
    signature,
    process.env.OAB_WEBHOOK_SECRET!
  );
  
  if (!isValid) {
    return NextResponse.json({ error: 'Invalid signature' }, { status: 401 });
  }
  
  // 2. Parser le payload
  const payload = await req.json();
  
  // 3. Traiter selon le type d'événement
  switch (payload.event) {
    case 'execution.completed':
      await handleExecutionCompleted(payload.data);
      break;
    
    case 'execution.failed':
      await handleExecutionFailed(payload.data);
      break;
    
    case 'execution.paused':
      await handleExecutionPaused(payload.data);
      break;
  }
  
  return NextResponse.json({ received: true });
}

async function handleExecutionCompleted(data: any) {
  const { executionId, workflowId, output } = data;
  
  // Sauvegarder les résultats
  await db.results.create({
    executionId,
    workflowId,
    output,
    completedAt: new Date()
  });
  
  // Notifier l'utilisateur
  await sendNotification({
    type: 'workflow_completed',
    executionId,
    output
  });
}

function verifyWebhookSignature(
  payload: string,
  signature: string | null,
  secret: string
): boolean {
  if (!signature) return false;
  
  const hmac = crypto.createHmac('sha256', secret);
  const expectedSignature = hmac.update(payload).digest('hex');
  
  return signature === expectedSignature;
}
```

### Express.js

```typescript
// server.ts
import express from 'express';
import crypto from 'crypto';

const app = express();
app.use(express.json());

app.post('/webhook/workflow-complete', (req, res) => {
  // Vérifier signature
  const signature = req.headers['x-oab-signature'] as string;
  const isValid = verifyWebhookSignature(
    JSON.stringify(req.body),
    signature,
    process.env.OAB_WEBHOOK_SECRET!
  );
  
  if (!isValid) {
    return res.status(401).json({ error: 'Invalid signature' });
  }
  
  // Traiter l'événement
  const { event, data } = req.body;
  
  if (event === 'execution.completed') {
    console.log('Workflow completed:', data.executionId);
    console.log('Output:', data.output);
  }
  
  res.json({ received: true });
});

app.listen(3000);
```

## 🔐 Sécurité

### 1. Vérification de signature

```typescript
import crypto from 'crypto';

function verifyWebhookSignature(
  payload: string,
  signature: string,
  secret: string
): boolean {
  const hmac = crypto.createHmac('sha256', secret);
  const expectedSignature = hmac.update(payload).digest('hex');
  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(expectedSignature)
  );
}
```

### 2. IP Whitelisting

```typescript
const ALLOWED_IPS = ['34.123.45.67', '34.123.45.68'];

function isAllowedIP(ip: string): boolean {
  return ALLOWED_IPS.includes(ip);
}

// Dans le handler
if (!isAllowedIP(req.ip)) {
  return res.status(403).json({ error: 'Forbidden' });
}
```

## 📊 Cas d'usage complets

### 1. Monitoring de site web

```typescript
// Cron job (toutes les heures)
setInterval(async () => {
  await oabClient.executeWorkflow('wf_monitor', {
    url: 'https://mysite.com',
    checks: ['uptime', 'performance', 'seo']
  }, {
    webhookUrl: 'https://myapp.com/webhook/monitoring'
  });
}, 3600000);
```

### 2. Traitement de formulaires

```typescript
// Quand un formulaire est soumis
app.post('/forms/submit', async (req, res) => {
  const formData = req.body;
  
  // Déclencher workflow de traitement
  const execution = await oabClient.executeWorkflow('wf_process_form', {
    formData,
    userId: req.user.id
  }, {
    webhookUrl: `https://myapp.com/webhook/form-processed/${req.user.id}`
  });
  
  res.json({
    message: 'Form submitted',
    executionId: execution.id
  });
});
```

### 3. Pipeline CI/CD

```yaml
# .github/workflows/deploy.yml
name: Deploy
on: [push]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Trigger OAB Workflow
        run: |
          curl -X POST \
            https://api.openagentbuilder.com/v1/workflows/wf_deploy/execute \
            -H "Authorization: Bearer ${{ secrets.OAB_API_KEY }}" \
            -d '{"input": {"branch": "${{ github.ref }}", "commit": "${{ github.sha }}"}}'
```

## 🔑 Points clés

1. ✅ **API REST** pour déclencher workflows
2. ✅ **Webhooks** pour recevoir résultats
3. ✅ **Signature** pour sécurité
4. ✅ **Intégration** dans apps existantes

## 🎉 Félicitations !

Vous maîtrisez maintenant les tutoriels pratiques d'Open Agent Builder !

**[→ Partie 9 : API et automatisation](../09-api/README.md)**

---

<div align="center">

**[← Tutoriel précédent](05-complex-agent.md)** | **[Sommaire](README.md)**

**🎊 Vous avez terminé la Partie 8 ! 🎊**

</div>

