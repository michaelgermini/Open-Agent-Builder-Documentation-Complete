# Chapitre 6 : Authentification et sécurité

> Sécurisez vos intégrations API.

## 🔐 API Keys

### Générer une API Key

1. Dashboard → Settings → API Keys
2. Click "Create New Key"
3. Nommer la clé (ex: "Production API")
4. Copier immédiatement (affichée une seule fois)

### Types de clés

```
oab_test_...  // Test mode (données fictives)
oab_live_...  // Production
```

## 🔒 Best Practices

### 1. Ne jamais exposer les clés

❌ **Mauvais:**
```typescript
// Front-end code
const client = new OABClient({
  apiKey: 'oab_live_abc123...'  // Exposé au public !
});
```

✅ **Bon:**
```typescript
// Backend API route
export async function POST(req: Request) {
  const client = new OABClient({
    apiKey: process.env.OAB_API_KEY  // Sécurisé
  });
  
  const result = await client.workflows.execute(...);
  return Response.json(result);
}
```

### 2. Variables d'environnement

```bash
# .env (ne jamais commiter !)
OAB_API_KEY=oab_live_abc123...
OAB_WEBHOOK_SECRET=whsec_xyz789...
```

```bash
# .gitignore
.env
.env.local
```

### 3. Rotation des clés

Changez les clés régulièrement :

```typescript
// Supporter plusieurs clés simultanément
const primaryKey = process.env.OAB_API_KEY;
const fallbackKey = process.env.OAB_API_KEY_OLD;

async function callAPI(operation) {
  try {
    const client = new OABClient({ apiKey: primaryKey });
    return await operation(client);
  } catch (error) {
    if (error.status === 401 && fallbackKey) {
      const client = new OABClient({ apiKey: fallbackKey });
      return await operation(client);
    }
    throw error;
  }
}
```

## 🛡️ Webhook Security

### Vérifier les signatures

```typescript
import crypto from 'crypto';

function verifyWebhookSignature(
  payload: string,
  signature: string | null,
  secret: string
): boolean {
  if (!signature) return false;
  
  const hmac = crypto.createHmac('sha256', secret);
  const expectedSignature = hmac.update(payload).digest('hex');
  
  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(expectedSignature)
  );
}
```

### IP Whitelisting

```typescript
const ALLOWED_IPS = [
  '34.123.45.67',
  '34.123.45.68'
];

app.post('/webhook', (req, res) => {
  const clientIP = req.ip;
  
  if (!ALLOWED_IPS.includes(clientIP)) {
    return res.status(403).send('Forbidden');
  }
  
  // Traiter le webhook
});
```

## 🚨 Détecter les abus

### Rate limit par utilisateur

```typescript
import { RateLimiter } from 'limiter';

const limiters = new Map();

function getRateLimiter(userId: string) {
  if (!limiters.has(userId)) {
    limiters.set(userId, new RateLimiter({
      tokensPerInterval: 10,
      interval: 'minute'
    }));
  }
  return limiters.get(userId);
}

app.post('/api/execute', async (req, res) => {
  const limiter = getRateLimiter(req.user.id);
  
  if (!await limiter.tryRemoveTokens(1)) {
    return res.status(429).send('Too many requests');
  }
  
  // Exécuter
});
```

## 🔑 Points clés

1. ✅ **API Keys** sécurisées (jamais en front-end)
2. ✅ **Variables d'environnement**
3. ✅ **Signature** des webhooks
4. ✅ **Rotation** régulière des clés

## ➡️ Prochaine étape

**[Chapitre 7 : Exemples d'intégration →](07-integration-examples.md)**

---

<div align="center">

**[← Chapitre précédent](05-rate-limiting.md)** | **[Sommaire](README.md)** | **[Suivant →](07-integration-examples.md)**

</div>

