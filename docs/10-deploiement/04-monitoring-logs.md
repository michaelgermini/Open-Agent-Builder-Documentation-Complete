# Chapitre 4 : Monitoring et logs

> Surveillez votre application en production.

## 📊 Vercel Analytics

### Activer

1. Dashboard Vercel → Analytics
2. Enable Web Analytics

### Métriques

- **Real User Monitoring** (RUM)
- **Core Web Vitals**
- **Traffic analytics**

## 📝 Logs

### Vercel Logs

```bash
vercel logs
vercel logs --follow
vercel logs --since 1h
```

### Convex Logs

Dashboard → Functions → View logs

## 🔍 Sentry (Recommended)

### Installation

```bash
npm install @sentry/nextjs
```

### Configuration

```typescript
// sentry.client.config.ts
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 1.0
});
```

### Capture errors

```typescript
try {
  await executeWorkflow(id, input);
} catch (error) {
  Sentry.captureException(error);
  throw error;
}
```

## 🔑 Points clés

1. ✅ **Vercel Analytics** pour métriques
2. ✅ **Logs** centralisés
3. ✅ **Sentry** pour error tracking
4. ✅ **Alerts** sur erreurs critiques

## ➡️ Prochaine étape

**[Chapitre 5 : Performance et optimisation →](05-performance.md)**

---

<div align="center">

**[← Chapitre précédent](03-env-variables.md)** | **[Sommaire](README.md)** | **[Suivant →](05-performance.md)**

</div>

