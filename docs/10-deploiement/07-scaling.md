# Chapitre 7 : Scaling et gestion des limites

> Gérez la montée en charge de votre application.

## 📊 Limites par plan

### Vercel

| Plan | Bandwidth | Build Minutes | Serverless Invocations |
|------|-----------|---------------|----------------------|
| Hobby | 100 GB/mo | 100 min/mo | 100k/mo |
| Pro | 1 TB/mo | 400 min/mo | 1M/mo |
| Enterprise | Custom | Custom | Custom |

### Convex

| Plan | Storage | Bandwidth | Function Calls |
|------|---------|-----------|---------------|
| Free | 1 GB | 5 GB/mo | 1M/mo |
| Pro | 10 GB | 50 GB/mo | 10M/mo |
| Enterprise | Unlimited | Unlimited | Unlimited |

## 🚀 Auto-scaling

**Vercel** et **Convex** scalent automatiquement :
- ✅ Zero configuration
- ✅ Pay per use
- ✅ Global edge network

## 🔧 Optimisations pour scaling

### 1. Queue de jobs

```typescript
// Pour éviter surcharge
import { Queue } from 'bullmq';

const queue = new Queue('workflows');

await queue.add('execute', {
  workflowId,
  input
});
```

### 2. Rate limiting

```typescript
import { Ratelimit } from '@upstash/ratelimit';

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(10, '1m')
});

const { success } = await ratelimit.limit(userId);
if (!success) throw new Error('Rate limit exceeded');
```

## 🔑 Points clés

1. ✅ **Auto-scaling** par défaut
2. ✅ **Pay per use** pricing
3. ✅ **Rate limiting** pour protéger
4. ✅ **Queue** pour jobs longs

## ➡️ Prochaine étape

**[Chapitre 8 : Mise à jour et maintenance →](08-updates.md)**

---

<div align="center">

**[← Chapitre précédent](06-backup-restore.md)** | **[Sommaire](README.md)** | **[Suivant →](08-updates.md)**

</div>

