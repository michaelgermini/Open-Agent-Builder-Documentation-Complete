# Chapitre 2 : Convex en production

> Configurez Convex pour un environnement de production robuste.

## 🎯 Setup Production

### 1. Créer un projet production

```bash
# Development
npx convex dev

# Production
npx convex deploy --prod
```

### 2. Variables d'environnement

```bash
# Development (.env.local)
CONVEX_DEPLOYMENT=dev:...
NEXT_PUBLIC_CONVEX_URL=https://dev-....convex.cloud

# Production (Vercel)
CONVEX_DEPLOYMENT=prod:...
NEXT_PUBLIC_CONVEX_URL=https://prod-....convex.cloud
```

## 🔒 Authentification

### Configurer Clerk production

```typescript
// convex/auth.config.ts
export default {
  providers: [
    {
      domain: process.env.CLERK_ISSUER_URL,
      applicationID: "convex"
    }
  ]
};
```

## 📊 Monitoring

Dashboard Convex fournit :
- **Function logs**
- **Query/Mutation metrics**
- **Database size**
- **Active connections**

## 🔑 Points clés

1. ✅ **Production deployment** séparé
2. ✅ **Auth** configurée
3. ✅ **Monitoring** intégré
4. ✅ **Auto-scaling** inclus

## ➡️ Prochaine étape

**[Chapitre 3 : Variables d'environnement →](03-env-variables.md)**

---

<div align="center">

**[← Chapitre précédent](01-deploiement-vercel.md)** | **[Sommaire](README.md)** | **[Suivant →](03-env-variables.md)**

</div>

