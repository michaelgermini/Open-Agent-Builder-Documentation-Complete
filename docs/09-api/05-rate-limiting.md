# Chapitre 5 : Rate limiting et quotas

> Gérez les limites d'utilisation de l'API.

## 📊 Limites par plan

| Plan | Requêtes/heure | Executions/jour | Concurrent |
|------|----------------|-----------------|------------|
| Free | 100 | 50 | 1 |
| Pro | 1,000 | 500 | 5 |
| Business | 10,000 | 5,000 | 20 |
| Enterprise | Illimité | Illimité | Illimité |

## 📡 Headers de rate limit

Chaque réponse inclut :

```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1640995200
X-RateLimit-Retry-After: 3600
```

## 🔄 Gérer les erreurs 429

### TypeScript

```typescript
async function executeWithRetry(fn: () => Promise<any>, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error) {
      if (error.status === 429) {
        const retryAfter = error.headers['x-ratelimit-retry-after'];
        await sleep(parseInt(retryAfter) * 1000);
        continue;
      }
      throw error;
    }
  }
}

// Usage
const result = await executeWithRetry(() =>
  client.workflows.execute('wf_abc123', { input: {...} })
);
```

### Python

```python
import time

def execute_with_retry(fn, max_retries=3):
    for attempt in range(1, max_retries + 1):
        try:
            return fn()
        except RateLimitError as e:
            if attempt == max_retries:
                raise
            retry_after = e.retry_after
            time.sleep(retry_after)

# Usage
result = execute_with_retry(
    lambda: client.workflows.execute('wf_abc123', input={})
)
```

## 🔑 Points clés

1. ✅ **Rate limits** par plan
2. ✅ **Headers** pour tracking
3. ✅ **429 errors** avec retry-after
4. ✅ **Exponential backoff** recommandé

## ➡️ Prochaine étape

**[Chapitre 6 : Authentification et sécurité →](06-auth-security.md)**

---

<div align="center">

**[← Chapitre précédent](04-webhooks.md)** | **[Sommaire](README.md)** | **[Suivant →](06-auth-security.md)**

</div>

