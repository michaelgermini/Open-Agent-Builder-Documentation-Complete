# Chapitre 1 : Déployer sur Vercel

> Guide complet pour déployer Open Agent Builder sur Vercel.

## 🎯 Prérequis

- ✅ Compte Vercel
- ✅ Compte GitHub
- ✅ Projet Open Agent Builder

## 🚀 Déploiement

### 1. Push sur GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/username/my-oab-project.git
git push -u origin main
```

### 2. Importer dans Vercel

1. Aller sur [vercel.com](https://vercel.com)
2. Click **"Import Project"**
3. Sélectionner votre repo GitHub
4. Framework Preset: **Next.js**

### 3. Configurer les variables d'environnement

```bash
# Build Variables
NEXT_PUBLIC_CONVEX_URL=https://...
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_...

# Server Variables
CLERK_SECRET_KEY=sk_...
FIRECRAWL_API_KEY=fc_...
ANTHROPIC_API_KEY=sk-ant-...
GROQ_API_KEY=gsk_...
```

### 4. Déployer

Click **"Deploy"** → Vercel va :
1. Build le projet
2. Déployer sur edge network
3. Fournir une URL: `https://my-oab-project.vercel.app`

## ⚙️ Configuration Vercel

### vercel.json

```json
{
  "buildCommand": "npm run build",
  "devCommand": "npm run dev",
  "installCommand": "npm install",
  "framework": "nextjs",
  "regions": ["iad1"],
  "env": {
    "NEXT_PUBLIC_CONVEX_URL": "@convex-url"
  }
}
```

## 🔧 CI/CD

Vercel redéploie automatiquement à chaque push :

```bash
git add .
git commit -m "Update workflow"
git push
# → Automatic deployment on Vercel
```

## 🌍 Domaine personnalisé

1. Settings → Domains
2. Add Domain: `myagentbuilder.com`
3. Configurer DNS:
   - Type: `A`
   - Name: `@`
   - Value: `76.76.21.21`

## 🔑 Points clés

1. ✅ **Vercel** = déploiement en un clic
2. ✅ **CI/CD** automatique
3. ✅ **Edge Network** global
4. ✅ **Domaine** personnalisé gratuit

## ➡️ Prochaine étape

**[Chapitre 2 : Configurer Convex Production →](02-convex-production.md)**

---

<div align="center">

**[← Sommaire](README.md)** | **[Suivant →](02-convex-production.md)**

</div>

