# Chapitre 8 : Déploiement local et sur Vercel

> Déployez Open Agent Builder en production sur Vercel pour un accès mondial 24/7.

## 🎯 Objectif

À la fin de ce chapitre, vous aurez :
- ✅ **Optimisé** l'application pour la production
- ✅ **Déployé** sur Vercel (gratuit)
- ✅ **Configuré** les variables d'environnement en production
- ✅ **Convex en mode production** déployé
- ✅ Application **accessible publiquement** via URL https://

## ⏱️ Temps estimé : 15-20 minutes

## 🏗️ Préparation au déploiement

### Vérification pré-déploiement

**Checklist** :

- [ ] Tous les tests locaux passent ✅
- [ ] `.env.local` complet avec toutes les clés ✅
- [ ] `.gitignore` inclut `.env.local` ✅
- [ ] Code commité sur Git ✅
- [ ] Aucune erreur dans la console ✅

### Build local

Testez que le build fonctionne :

```bash
npm run build
```

**Sortie attendue** :

```
Route (app)                              Size     First Load JS
┌ ○ /                                    5.2 kB         95.3 kB
├ ○ /_not-found                          871 B           91 kB
├ ○ /dashboard                           12.4 kB        102.5 kB
├ ○ /sign-in                             3.1 kB         93.2 kB
└ ○ /sign-up                             3.1 kB         93.2 kB

○  (Static)  prerendered as static HTML
●  (SSG)     prerendered as static HTML (uses getStaticProps)
λ  (Server)  server-side renders at runtime

✓ Compiled successfully in 45.2s
```

✅ **Si le build réussit**, vous êtes prêt à déployer.

❌ **Si des erreurs** : Corrigez-les avant de continuer.

### Optimisations recommandées

**1. Next.js Config**

Vérifiez `next.config.mjs` :

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  
  // Optimisations images
  images: {
    domains: ['img.clerk.com', 'images.unsplash.com'],
    formats: ['image/avif', 'image/webp'],
  },
  
  // Optimisations bundle
  experimental: {
    optimizeCss: true,
  },
};

export default nextConfig;
```

**2. Environment Variables Check**

Créez `.env.production` (optionnel) pour des valeurs spécifiques à la production :

```env
# .env.production
NEXT_PUBLIC_APP_URL=https://your-app.vercel.app
```

## 🚀 Déploiement sur Vercel

### Étape 1 : Créer un compte Vercel

1. Visitez [vercel.com](https://vercel.com)
2. Cliquez **"Sign Up"**
3. **Choisissez** : "Continue with GitHub" (recommandé)
4. Autorisez Vercel à accéder à vos repositories

### Étape 2 : Importer le projet

**Option A : Depuis le dashboard Vercel**

1. Dashboard Vercel → **"Add New..."** → **"Project"**
2. **Import Git Repository**
3. Sélectionnez votre repo `open-agent-builder`
4. Cliquez **"Import"**

**Option B : Depuis la CLI Vercel**

```bash
# Installer Vercel CLI
npm install -g vercel

# Login
vercel login

# Déployer
vercel
```

### Étape 3 : Configuration du projet

**Configure Project** :

```
┌────────────────────────────────────────┐
│  Configure Project                     │
├────────────────────────────────────────┤
│  Framework Preset: Next.js             │
│  Root Directory: ./                    │
│  Build Command: npm run build          │
│  Output Directory: .next              │
│  Install Command: npm install          │
└────────────────────────────────────────┘
```

✅ **Les valeurs par défaut sont correctes**, cliquez **"Deploy"** (pas encore)

### Étape 4 : Variables d'environnement

**IMPORTANT** : Avant de déployer, ajoutez les variables d'environnement.

**Vercel Dashboard** → **Project Settings** → **Environment Variables**

**Ajoutez une par une** :

| Name | Value | Environment |
|------|-------|-------------|
| `NEXT_PUBLIC_CONVEX_URL` | `https://xxxxx.convex.cloud` | Production |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | `pk_live_xxxxx` (⚠️ voir ci-dessous) | Production |
| `CLERK_SECRET_KEY` | `sk_live_xxxxx` (⚠️ voir ci-dessous) | Production |
| `FIRECRAWL_API_KEY` | `fc_xxxxx` | Production |
| `ANTHROPIC_API_KEY` | `sk-ant-xxxxx` | Production |
| `OPENAI_API_KEY` | `sk-proj-xxxxx` | Production (optionnel) |
| `GROQ_API_KEY` | `gsk_xxxxx` | Production (optionnel) |
| `NEXT_PUBLIC_APP_URL` | `https://your-app.vercel.app` | Production |

#### ⚠️ Clerk : Production vs Development Keys

**Clerk utilise des clés différentes pour production !**

1. **Dashboard Clerk** → Sélectionnez votre app
2. En haut à droite : **Switcher** de "Development" à **"Production"**
3. **API Keys** → Copiez les nouvelles clés :
   - `pk_live_xxxxx` (Publishable)
   - `sk_live_xxxxx` (Secret)

**IMPORTANT** : Les clés `pk_test_*` et `sk_test_*` ne fonctionnent QUE en développement !

### Étape 5 : Convex en production

**Déployer Convex en mode production** :

```bash
# Depuis votre terminal local
convex deploy --prod
```

**Questions** :

```
? Deploy to which project?
  › open-agent-builder (select)

? Deploy to production?
  › Yes

✓ Deploying to production...
✓ Deployment complete

Production URL: https://amazing-turtle-456.convex.cloud
```

**Copiez cette URL** et mettez-la à jour dans Vercel :

**Vercel** → **Settings** → **Environment Variables** → **NEXT_PUBLIC_CONVEX_URL**

**Remplacez** par l'URL de production Convex (si différente).

### Étape 6 : Déployer !

**Vercel Dashboard** → **Deployments** → **"Deploy"**

**Ou via CLI** :

```bash
vercel --prod
```

**Processus** :

```
Building...
[████████████████████] 100%
✓ Build completed in 2m 34s

Deploying...
✓ Deployment ready

Deployed to:
https://open-agent-builder-abc123.vercel.app
```

🎉 **Votre application est maintenant en ligne !**

## 🌐 Configuration du domaine (Optionnel)

### Domaine personnalisé

**Vercel Dashboard** → **Settings** → **Domains**

**Ajouter un domaine** :

```
1. Entrez votre domaine: myapp.com
2. Vercel fournit les DNS records à configurer
3. Ajoutez ces records chez votre registrar (Namecheap, GoDaddy, etc.)
4. Attendez propagation DNS (5-30 min)
5. ✓ SSL automatique via Let's Encrypt
```

**Résultat** :

```
https://myapp.com → Votre Open Agent Builder
```

## 🔧 Configuration post-déploiement

### 1. Mettre à jour Clerk Redirect URLs

**Dashboard Clerk** → **Paths** :

```
Authorized redirect URLs:
• https://your-app.vercel.app/*
• https://your-app.vercel.app/dashboard

Authorized origins:
• https://your-app.vercel.app
```

### 2. Mettre à jour Convex Environment Variables

**Dashboard Convex** → **Settings** → **Environment Variables** :

```
CLERK_JWT_ISSUER_DOMAIN = https://your-app.clerk.accounts.dev
```

(Même valeur qu'en développement normalement)

### 3. Tester l'application en production

1. **Visitez** `https://your-app.vercel.app`
2. **Sign up** avec un nouvel email (test production)
3. **Créez un workflow**
4. **Exécutez-le**
5. ✅ Tout devrait fonctionner !

## 📊 Monitoring et logs

### Vercel Logs

**Vercel Dashboard** → **Deployments** → Sélectionnez un déploiement → **"Function Logs"**

```
[2025-01-21 18:45:23] GET /dashboard - 200 (124ms)
[2025-01-21 18:45:25] POST /api/workflows - 200 (234ms)
```

### Convex Logs

**Dashboard Convex** → **Logs** :

```
[18:45:23] workflows:execute started
[18:45:28] workflows:execute completed (5.2s)
```

### Analytics Vercel (optionnel)

**Vercel Dashboard** → **Analytics** :

```
Page Views
Performance (Web Vitals)
Edge Network Requests
```

## 🔄 Workflow de développement continu

### Git Flow recommandé

```
main (production)
 ↑
 │ merge after testing
 │
develop (staging)
 ↑
 │ feature branches
 │
feature/my-feature
```

### Déploiement automatique

**Vercel déploie automatiquement** à chaque push sur `main` !

```bash
# Développement local
git checkout -b feature/new-node
# ... code changes ...
git commit -m "Add new custom node"
git push origin feature/new-node

# Créer une Pull Request sur GitHub
# Review, merge dans main
# → Vercel auto-deploy en production !
```

### Preview deployments

**Chaque Pull Request** génère un **deployment preview** :

```
https://open-agent-builder-pr-42-abc.vercel.app
```

→ Testez les changements avant de merger !

## 🎯 Optimisations de performance

### 1. Enable caching

```typescript
// app/api/some-route/route.ts
export const revalidate = 3600; // Cache 1h
```

### 2. Image optimization

```tsx
import Image from 'next/image';

<Image
  src="/logo.png"
  width={200}
  height={50}
  alt="Logo"
  priority // Pour images above-the-fold
/>
```

### 3. Code splitting

```typescript
// Lazy load composants lourds
import dynamic from 'next/dynamic';

const HeavyComponent = dynamic(() => import('@/components/HeavyComponent'), {
  loading: () => <p>Loading...</p>,
});
```

### 4. Convex query caching

```typescript
// Utiliser useQuery avec caching automatique
const workflows = useQuery(api.workflows.list);
// Re-fetch automatique uniquement si données changent
```

## 💰 Coûts de production

### Vercel

**Plan Hobby (Gratuit)** :

```
✅ 100 GB bandwidth/mois
✅ Serverless functions illimitées
✅ SSL automatique
✅ 1 team member
✅ Largement suffisant pour MVP
```

**Pro ($20/mois)** :

```
✅ 1 TB bandwidth
✅ Analytics avancées
✅ Team collaboration
✅ Priority support
```

### Convex

**Free Tier** :

```
✅ 1M function calls/mois
✅ 1 GB storage
✅ Parfait pour prototypage
```

**Production (à partir de $25/mois)** :

```
✅ 10M function calls
✅ 5 GB storage
✅ Production support
```

### Total mensuel estimé

| Service | Plan | Coût |
|---------|------|------|
| **Vercel** | Hobby | $0 |
| **Convex** | Free | $0 |
| **Clerk** | Free | $0 (jusqu'à 10K users) |
| **Firecrawl** | Starter | $49 |
| **Claude** | Pay-as-you-go | ~$50-200 (selon usage) |
| **Total** | - | **$100-250/mois** |

(Pour un MVP avec trafic modéré)

## ✅ Checklist finale de déploiement

### Configuration

- [ ] Variables d'environnement **ajoutées dans Vercel** ✅
- [ ] Clerk **clés production** configurées ✅
- [ ] Convex **déployé en prod** (`convex deploy --prod`) ✅
- [ ] Clerk **redirect URLs** mis à jour ✅
- [ ] Build local **réussi** (`npm run build`) ✅

### Déploiement

- [ ] Projet **déployé sur Vercel** ✅
- [ ] URL de production **accessible** ✅
- [ ] Authentification **fonctionne en prod** ✅
- [ ] Workflows **s'exécutent en prod** ✅
- [ ] Logs **accessibles** (Vercel + Convex) ✅

### Monitoring

- [ ] **Vercel Analytics** configuré (optionnel) ✅
- [ ] **Error tracking** en place (Sentry optionnel) ✅
- [ ] **Uptime monitoring** (UptimeRobot optionnel) ✅

## 🐛 Troubleshooting production

### Build failed sur Vercel

**Erreur** : `Module not found`

**Solution** :

```bash
# Localement, tester le build
npm run build

# Si ça passe, vérifier les variables d'env Vercel
```

### 401 Unauthorized en production

**Cause** : Clés Clerk test au lieu de production

**Solution** :

1. Dashboard Clerk → Switch to **Production**
2. Copier les clés `pk_live_*` et `sk_live_*`
3. Mettre à jour dans Vercel Environment Variables
4. Redéployer (Vercel → Deployments → "Redeploy")

### Convex connection error

**Erreur** : `Failed to connect to Convex`

**Solution** :

```bash
# Vérifier que Convex est déployé en prod
convex deploy --prod

# Vérifier NEXT_PUBLIC_CONVEX_URL dans Vercel
# Doit être l'URL de production Convex
```

### Functions timeout

**Erreur** : `Function execution timed out`

**Solution** :

```typescript
// Augmenter timeout dans Vercel config
// vercel.json
{
  "functions": {
    "app/api/**/*.ts": {
      "maxDuration": 60
    }
  }
}
```

## 🎉 Félicitations !

Votre application **Open Agent Builder** est maintenant :

```
✅ En production sur Vercel
✅ Accessible 24/7 au monde entier
✅ Avec SSL/HTTPS automatique
✅ Auto-déployée à chaque git push
✅ Monitorée et observable
✅ Scalable automatiquement
```

**URL de production** : `https://your-app.vercel.app`

## ➡️ Prochaines étapes

Maintenant que l'installation est complète, plongez dans l'**architecture interne** pour comprendre comment tout fonctionne sous le capot.

**[Partie 3 : Architecture interne du projet →](../03-architecture/README.md)**

---

<div align="center">

**[← Chapitre précédent](07-verification.md)** | **[Sommaire](README.md)** | **[Partie 3 →](../03-architecture/README.md)**

**🎊 Vous avez terminé la Partie 2 ! 🎊**

</div>

