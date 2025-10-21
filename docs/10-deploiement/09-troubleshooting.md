# Chapitre 9 : Troubleshooting en production

> Résolvez les problèmes courants en production.

## 🚨 Problèmes fréquents

### 1. Build Failure

**Symptôme:** Le build échoue sur Vercel

**Solutions:**
```bash
# Vérifier localement
npm run build

# Vérifier les types
npm run type-check

# Check logs Vercel
vercel logs --since 1h
```

### 2. Convex Connection Failed

**Symptôme:** "ConvexReactClient: Could not reach Convex backend"

**Solutions:**
```bash
# Vérifier les variables d'environnement
echo $NEXT_PUBLIC_CONVEX_URL

# Vérifier le deployment Convex
npx convex dev --once

# Redéployer
npx convex deploy --prod
```

### 3. Rate Limit Exceeded

**Symptôme:** 429 errors

**Solutions:**
```typescript
// Implémenter retry avec backoff
async function withRetry(fn, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn();
    } catch (error) {
      if (error.status === 429 && i < maxRetries - 1) {
        await sleep(Math.pow(2, i) * 1000);
        continue;
      }
      throw error;
    }
  }
}
```

### 4. Slow Queries

**Symptôme:** Timeout errors

**Solutions:**
```typescript
// Ajouter des indexes
export const workflows = defineTable({...})
  .index('by_user_and_created', ['userId', 'createdAt']);

// Limiter les résultats
.take(100)  // Au lieu de .collect()
```

### 5. Memory Issues

**Symptôme:** Out of memory

**Solutions:**
```typescript
// Streaming au lieu de charger tout
for await (const chunk of data) {
  process(chunk);
}

// Cleanup
data = null;
```

## 🔍 Debugging

### Logs

```bash
# Vercel
vercel logs --follow

# Convex
# Dashboard → Functions → Select function → Logs
```

### Sentry

```typescript
Sentry.captureException(error, {
  contexts: {
    workflow: {
      id: workflowId,
      nodeId: currentNode
    }
  }
});
```

## 📊 Health Checks

```typescript
// app/api/health/route.ts
export async function GET() {
  try {
    // Check Convex
    await convex.query(api.health.ping);
    
    return Response.json({ status: 'ok' });
  } catch (error) {
    return Response.json(
      { status: 'error', error: error.message },
      { status: 500 }
    );
  }
}
```

## 🔑 Points clés

1. ✅ **Logs** pour diagnostiquer
2. ✅ **Retry** avec backoff
3. ✅ **Indexes** pour performance
4. ✅ **Health checks** réguliers

## 🎉 Félicitations !

Vous avez terminé toute la documentation d'Open Agent Builder ! 🎊

**[→ Annexes](../annexes/README.md)**

---

<div align="center">

**[← Chapitre précédent](08-updates.md)** | **[Sommaire](README.md)**

**🎊 Vous avez terminé la Partie 10 ! 🎊**

</div>

