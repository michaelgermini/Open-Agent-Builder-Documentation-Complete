# Chapitre 4 : Webhooks et événements

> Recevez les notifications en temps réel.

## 🎯 Types d'événements

### execution.started

```json
{
  "event": "execution.started",
  "timestamp": "2024-01-01T00:00:00Z",
  "data": {
    "executionId": "exec_xyz789",
    "workflowId": "wf_abc123",
    "input": {...}
  }
}
```

### execution.progress

```json
{
  "event": "execution.progress",
  "timestamp": "2024-01-01T00:00:01Z",
  "data": {
    "executionId": "exec_xyz789",
    "nodeId": "node1",
    "message": "Processing...",
    "progress": 0.5
  }
}
```

### execution.completed

```json
{
  "event": "execution.completed",
  "timestamp": "2024-01-01T00:00:05Z",
  "data": {
    "executionId": "exec_xyz789",
    "workflowId": "wf_abc123",
    "output": {...},
    "duration": 5432
  }
}
```

### execution.failed

```json
{
  "event": "execution.failed",
  "timestamp": "2024-01-01T00:00:03Z",
  "data": {
    "executionId": "exec_xyz789",
    "error": {
      "message": "...",
      "nodeId": "node2"
    }
  }
}
```

### execution.paused

```json
{
  "event": "execution.paused",
  "timestamp": "2024-01-01T00:00:02Z",
  "data": {
    "executionId": "exec_xyz789",
    "approvalId": "approval_123",
    "message": "Approval required"
  }
}
```

## 🔐 Sécurité

### Vérifier la signature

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

// Handler
app.post('/webhook', (req, res) => {
  const signature = req.headers['x-oab-signature'];
  const isValid = verifyWebhookSignature(
    JSON.stringify(req.body),
    signature,
    process.env.OAB_WEBHOOK_SECRET
  );
  
  if (!isValid) {
    return res.status(401).send('Invalid signature');
  }
  
  // Traiter l'événement
  handleWebhookEvent(req.body);
  res.send('OK');
});
```

## 🔁 Retry automatique

En cas d'échec, Open Agent Builder retry automatiquement :
- Tentative 1 : immédiatement
- Tentative 2 : après 1 minute
- Tentative 3 : après 5 minutes
- Tentative 4 : après 15 minutes
- Tentative 5 : après 1 heure

## 🔑 Points clés

1. ✅ **Événements** en temps réel
2. ✅ **Signature HMAC** pour sécurité
3. ✅ **Retry automatique** en cas d'échec
4. ✅ **Multiple événements** (start, progress, complete, etc.)

## ➡️ Prochaine étape

**[Chapitre 5 : Rate limiting et quotas →](05-rate-limiting.md)**

---

<div align="center">

**[← Chapitre précédent](03-sdk-python.md)** | **[Sommaire](README.md)** | **[Suivant →](05-rate-limiting.md)**

</div>

