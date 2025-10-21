# Chapitre 3 : Gestion des variables d'environnement

> Organisez vos secrets et configurations.

## 📋 Variables nécessaires

### Next.js

```bash
# .env.local
NEXT_PUBLIC_CONVEX_URL=https://...
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_...
```

### Convex

```bash
# via dashboard ou CLI
CLERK_SECRET_KEY=sk_...
FIRECRAWL_API_KEY=fc_...
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...
GROQ_API_KEY=gsk_...
```

## 🔧 Configuration

### Vercel

1. Settings → Environment Variables
2. Add variable
3. Select scope: Production / Preview / Development

### Convex

```bash
# Via CLI
npx convex env set ANTHROPIC_API_KEY sk-ant-...
npx convex env set FIRECRAWL_API_KEY fc_...

# Via dashboard
Dashboard → Settings → Environment Variables
```

## 🔒 Sécurité

```bash
# .gitignore
.env
.env.local
.env.production
```

## 🔑 Points clés

1. ✅ **Jamais commiter** les secrets
2. ✅ **Scope** par environnement
3. ✅ **Rotation** régulière

## ➡️ Prochaine étape

**[Chapitre 4 : Monitoring et logs →](04-monitoring-logs.md)**

---

<div align="center">

**[← Chapitre précédent](02-convex-production.md)** | **[Sommaire](README.md)** | **[Suivant →](04-monitoring-logs.md)**

</div>

