# Chapitre 7 : Exemples d'intégration

> Intégrez Open Agent Builder dans vos applications.

## 🎯 Next.js App

### API Route

```typescript
// app/api/workflows/execute/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { OABClient } from '@openagentbuilder/sdk';

const client = new OABClient({
  apiKey: process.env.OAB_API_KEY!
});

export async function POST(req: NextRequest) {
  try {
    const { workflowId, input } = await req.json();
    
    const execution = await client.workflows.execute(workflowId, {
      input,
      async: true
    });
    
    return NextResponse.json({ executionId: execution.id });
  } catch (error) {
    return NextResponse.json(
      { error: error.message },
      { status: 500 }
    );
  }
}
```

### React Component

```typescript
// components/workflow-trigger.tsx
'use client';

import { useState } from 'react';

export function WorkflowTrigger({ workflowId }: Props) {
  const [loading, setLoading] = useState(false);
  const [result, setResult] = useState(null);
  
  const handleExecute = async () => {
    setLoading(true);
    
    const res = await fetch('/api/workflows/execute', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        workflowId,
        input: { /* ... */ }
      })
    });
    
    const data = await res.json();
    setResult(data);
    setLoading(false);
  };
  
  return (
    <div>
      <button onClick={handleExecute} disabled={loading}>
        {loading ? 'Executing...' : 'Execute Workflow'}
      </button>
      {result && <pre>{JSON.stringify(result, null, 2)}</pre>}
    </div>
  );
}
```

## 🐍 Flask App

```python
# app.py
from flask import Flask, request, jsonify
from openagentbuilder import OABClient

app = Flask(__name__)
client = OABClient(api_key=os.getenv('OAB_API_KEY'))

@app.route('/api/workflows/execute', methods=['POST'])
def execute_workflow():
    data = request.get_json()
    workflow_id = data['workflowId']
    input_data = data['input']
    
    try:
        execution = client.workflows.execute(
            workflow_id=workflow_id,
            input=input_data,
            async_execution=True
        )
        return jsonify({'executionId': execution.id})
    except Exception as e:
        return jsonify({'error': str(e)}), 500

@app.route('/webhook', methods=['POST'])
def webhook():
    # Vérifier signature
    signature = request.headers.get('X-OAB-Signature')
    payload = request.get_data(as_text=True)
    
    if not verify_signature(payload, signature):
        return jsonify({'error': 'Invalid signature'}), 401
    
    # Traiter l'événement
    event = request.get_json()
    handle_event(event)
    
    return jsonify({'received': True})

if __name__ == '__main__':
    app.run()
```

## 🔗 Zapier Integration

```typescript
// zapier/triggers/execution-completed.ts
export default {
  key: 'execution_completed',
  noun: 'Execution',
  display: {
    label: 'Execution Completed',
    description: 'Triggers when a workflow execution completes.'
  },
  
  operation: {
    type: 'hook',
    
    performSubscribe: async (z, bundle) => {
      const response = await z.request({
        url: 'https://api.openagentbuilder.com/v1/webhooks',
        method: 'POST',
        body: {
          url: bundle.targetUrl,
          event: 'execution.completed'
        }
      });
      
      return response.data;
    },
    
    performUnsubscribe: async (z, bundle) => {
      await z.request({
        url: `https://api.openagentbuilder.com/v1/webhooks/${bundle.subscribeData.id}`,
        method: 'DELETE'
      });
    },
    
    perform: async (z, bundle) => {
      return [bundle.cleanedRequest];
    }
  }
};
```

## 📱 n8n Workflow

```json
{
  "nodes": [
    {
      "name": "Trigger",
      "type": "n8n-nodes-base.webhook",
      "position": [250, 300]
    },
    {
      "name": "Execute OAB Workflow",
      "type": "n8n-nodes-base.httpRequest",
      "parameters": {
        "method": "POST",
        "url": "https://api.openagentbuilder.com/v1/workflows/{{$node.Trigger.json.workflowId}}/execute",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpHeaderAuth",
        "headers": {
          "Authorization": "Bearer {{$credentials.oabApiKey}}"
        },
        "body": {
          "input": "={{$node.Trigger.json.input}}"
        }
      }
    }
  ]
}
```

## 🔑 Points clés

1. ✅ **Backend uniquement** pour API calls
2. ✅ **Webhooks** pour événements
3. ✅ **SDK** pour simplifier
4. ✅ **Intégrations** tierces (Zapier, n8n, etc.)

## 🎉 Félicitations !

Vous maîtrisez maintenant l'API d'Open Agent Builder !

**[→ Partie 10 : Déploiement](../10-deploiement/README.md)**

---

<div align="center">

**[← Chapitre précédent](06-auth-security.md)** | **[Sommaire](README.md)**

**🎊 Vous avez terminé la Partie 9 ! 🎊**

</div>

