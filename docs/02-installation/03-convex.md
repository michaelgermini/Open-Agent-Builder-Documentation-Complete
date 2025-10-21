# Chapitre 3 : Configuration du projet Convex

> Configurez Convex, le backend temps réel qui gère vos workflows, base de données et exécutions.

## 🎯 Objectif

À la fin de ce chapitre, vous aurez :
- ✅ Compte **Convex créé** (gratuit)
- ✅ Projet Convex **initialisé**
- ✅ Convex CLI **installé**
- ✅ Backend **déployé** et connecté
- ✅ Variables d'environnement **configurées**

## ⏱️ Temps estimé : 10-15 minutes

## 📚 Qu'est-ce que Convex ?

**Convex** est une plateforme backend qui combine :
- 🗄️ **Base de données** (temps réel, reactive)
- ⚡ **Serverless functions** (queries, mutations, actions)
- 🔄 **Real-time sync** (changements instantanés dans l'UI)
- 🔐 **Authentication** (intégration Clerk)
- 📊 **File storage** (optionnel)

**Pourquoi Convex pour Open Agent Builder ?**

```
Traditional Backend          vs          Convex
─────────────────────                   ──────
Express + PostgreSQL                    Convex (tout-en-un)
Redis (cache)                           → Real-time intégré
WebSockets (real-time)                  → Reactive queries
Auth middleware                         → Auth built-in
Deployment complexe                     → Deploy en 1 commande
```

## 🆕 Créer un compte Convex

### Étape 1 : Inscription

1. Visitez [convex.dev](https://convex.dev)
2. Cliquez sur **"Get Started Free"**
3. **Choisissez une méthode de connexion** :
   - GitHub (recommandé)
   - Google
   - Email

**Avec GitHub** (recommandé) :
- Cliquez sur "Sign in with GitHub"
- Autorisez Convex à accéder à votre compte
- ✅ Compte créé !

### Étape 2 : Dashboard Convex

Vous êtes maintenant sur le dashboard Convex :

```
┌──────────────────────────────────────────┐
│  Convex Dashboard                        │
├──────────────────────────────────────────┤
│  No projects yet                         │
│                                          │
│  [Create a new project]                  │
└──────────────────────────────────────────┘
```

**Note** : Ne créez PAS encore de projet manuellement. Nous le ferons via la CLI.

## 🛠️ Installation de Convex CLI

La CLI (Command Line Interface) permet de gérer Convex depuis le terminal.

### Installation globale

```bash
npm install -g convex
```

**Vérification** :

```bash
convex --version
# Attendu: convex 1.14.0 (ou supérieur)
```

### Authentification CLI

```bash
convex login
```

**Ce qui se passe** :
1. Une page web s'ouvre automatiquement
2. Vous êtes invité à autoriser la CLI
3. Cliquez sur **"Authorize"**
4. Retour au terminal → ✅ "Successfully logged in"

**Sortie attendue** :

```
? Authorize this device? Yes
✓ Successfully logged in as your-email@example.com
```

## 🚀 Initialiser Convex dans le projet

### Depuis la racine du projet

```bash
# Assurez-vous d'être dans le dossier du projet
cd open-agent-builder

# Initialiser Convex
convex dev --once
```

**Questions interactives** :

#### Question 1 : "Create a new project or link to existing?"

```
? Create a new project or link to an existing one?
  › Create a new project
    Link to an existing project
```

**Réponse** : Sélectionnez **"Create a new project"** (flèches + Entrée)

#### Question 2 : "Project name"

```
? What would you like to name your project?
  › open-agent-builder
```

**Réponse** : Appuyez sur **Entrée** (nom par défaut OK) ou entrez votre nom personnalisé.

#### Question 3 : "Team"

```
? Which team should this project belong to?
  › Personal (default)
    Create a new team
```

**Réponse** : Sélectionnez **"Personal"** (ou créez une équipe si vous travaillez en groupe).

### Ce qui se passe après

```
✓ Created project open-agent-builder
✓ Saved credentials to .env.local
✓ Deploying convex/ directory...
✓ Deployment complete
```

**Convex a automatiquement** :
1. ✅ Créé le projet sur le cloud Convex
2. ✅ Déployé les fonctions dans `convex/`
3. ✅ Ajouté les variables d'environnement à `.env.local`
4. ✅ Créé `convex.json`

## 🔐 Variables d'environnement

### Vérifier `.env.local`

Ouvrez `.env.local` :

```bash
code .env.local
```

**Vous devriez voir** (ajouté automatiquement par Convex) :

```env
# Convex
CONVEX_DEPLOYMENT=prod:open-agent-builder-123456
NEXT_PUBLIC_CONVEX_URL=https://amazing-turtle-456.convex.cloud

# ... autres variables (Clerk, Firecrawl, etc.)
```

**Détails** :

| Variable | Description |
|----------|-------------|
| `CONVEX_DEPLOYMENT` | Identifiant unique de votre déploiement |
| `NEXT_PUBLIC_CONVEX_URL` | URL publique pour le client Convex |

**Important** : `NEXT_PUBLIC_*` signifie que la variable est **accessible côté client** (navigateur).

## 🗄️ Explorer le schéma de base de données

### Fichier `convex/schema.ts`

```typescript
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";

export default defineSchema({
  // Table des workflows
  workflows: defineTable({
    name: v.string(),
    description: v.optional(v.string()),
    nodes: v.array(v.any()),
    edges: v.array(v.any()),
    userId: v.string(),
    createdAt: v.number(),
    updatedAt: v.number(),
  }),

  // Table des exécutions
  executions: defineTable({
    workflowId: v.id("workflows"),
    status: v.union(
      v.literal("pending"),
      v.literal("running"),
      v.literal("completed"),
      v.literal("failed")
    ),
    startedAt: v.number(),
    completedAt: v.optional(v.number()),
    result: v.optional(v.any()),
    error: v.optional(v.string()),
  }),

  // Table des API keys utilisateurs
  apiKeys: defineTable({
    userId: v.string(),
    name: v.string(),
    key: v.string(), // hashed
    createdAt: v.number(),
  }),
});
```

**Tables créées** :

| Table | Contenu |
|-------|---------|
| `workflows` | Workflows créés par les utilisateurs |
| `executions` | Historique des exécutions de workflows |
| `apiKeys` | Clés API des utilisateurs (pour API REST) |

## 🌐 Dashboard Convex

### Accéder au dashboard

```bash
convex dashboard
```

**Ou manuellement** :
1. Visitez [dashboard.convex.dev](https://dashboard.convex.dev)
2. Sélectionnez votre projet **"open-agent-builder"**

### Ce que vous pouvez faire

```
┌───────────────────────────────────────────┐
│  Dashboard Convex                         │
├───────────────────────────────────────────┤
│  • Data: Explorer les tables              │
│  • Functions: Voir les mutations/queries  │
│  • Logs: Logs en temps réel               │
│  • Settings: Config et variables d'env    │
└───────────────────────────────────────────┘
```

**Fonctionnalités utiles** :

1. **Data tab** : Voir/éditer les données (comme phpMyAdmin)
2. **Logs tab** : Debugging en temps réel
3. **Functions tab** : Tester les mutations manuellement

### Exemple : Tester une query

Dans le dashboard → **Functions** → Sélectionnez `workflows:list`

**Arguments** :
```json
{}
```

**Cliquez "Run"** → Vous verrez les workflows (vide pour l'instant).

## 🔄 Mode développement Convex

### Lancer Convex en mode watch

Dans un **nouveau terminal** (gardez `npm run dev` dans l'autre) :

```bash
convex dev
```

**Ce que ça fait** :
- 📁 **Watch** les fichiers `convex/**/*.ts`
- 🔄 **Redéploie automatiquement** à chaque changement
- 📊 **Affiche les logs** en temps réel

**Sortie attendue** :

```
✓ Convex functions ready
  watching for file changes...

   Logs streaming from https://amazing-turtle-456.convex.cloud
```

**Note** : Gardez ce terminal ouvert pendant le développement.

### Workflow de développement recommandé

**Terminal 1** :
```bash
npm run dev          # Next.js
```

**Terminal 2** :
```bash
convex dev           # Convex
```

**Ou avec un seul terminal** (tmux/split) :

```bash
# Dans un split
npm run dev & convex dev
```

## 🧪 Tester la connexion Convex

### Depuis l'application Next.js

Relancez le serveur si nécessaire :

```bash
npm run dev
```

**Ouvrez** [http://localhost:3000](http://localhost:3000)

**Dans la console du navigateur** (F12) :

```javascript
// Le client Convex devrait être initialisé
console.log(window);
// Pas d'erreur de connexion Convex
```

**Vérification dans le code** :

Ouvrez `app/layout.tsx` :

```typescript
import { ConvexProvider } from "convex/react";
import { convexClient } from "@/lib/convex";

// Le client Convex est configuré
<ConvexProvider client={convexClient}>
  {children}
</ConvexProvider>
```

## 📊 Comprendre les Convex Functions

### Types de fonctions

| Type | Utilisation | Exemple |
|------|-------------|---------|
| **Query** | Lire des données (reactive) | Lister les workflows |
| **Mutation** | Écrire des données | Créer un workflow |
| **Action** | Appels externes (API, etc.) | Exécuter un workflow |

### Exemple : Query

`convex/workflows.ts` :

```typescript
import { query } from "./_generated/server";

// Lister les workflows de l'utilisateur
export const list = query({
  handler: async (ctx) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error("Not authenticated");

    return await ctx.db
      .query("workflows")
      .filter((q) => q.eq(q.field("userId"), identity.subject))
      .collect();
  },
});
```

**Utilisation côté client** :

```typescript
import { useQuery } from "convex/react";
import { api } from "@/convex/_generated/api";

function WorkflowList() {
  const workflows = useQuery(api.workflows.list);
  // workflows se met à jour automatiquement (reactive)
  
  return <div>{workflows?.map(w => ...)}</div>;
}
```

## ✅ Vérification

**Checklist de fin de chapitre** :

- [ ] Compte Convex **créé** ✅
- [ ] Convex CLI **installé** et **authentifié** ✅
- [ ] Projet Convex **initialisé** (`convex dev --once`) ✅
- [ ] Variables dans `.env.local` **générées automatiquement** ✅
- [ ] Dashboard Convex **accessible** ✅
- [ ] `convex dev` **fonctionne** ✅
- [ ] Connexion depuis Next.js **sans erreur** ✅

**Commande de vérification** :

```bash
# Doit afficher votre projet
convex projects list

# Doit afficher les fonctions déployées
convex functions
```

## 🐛 Troubleshooting

### `convex: command not found`

**Solution** :
```bash
# Réinstaller globalement
npm install -g convex

# Ou utiliser npx
npx convex dev
```

### `Error: Not authenticated`

**Solution** :
```bash
# Se reconnecter
convex logout
convex login
```

### `Error: CONVEX_DEPLOYMENT not found`

**Solution** :
```bash
# Régénérer les variables
convex dev --once

# Vérifier .env.local
cat .env.local
```

### Deployment failed

**Solution** :
```bash
# Nettoyer et redéployer
rm -rf .convex
convex dev --once
```

### Changes not reflecting

**Solution** :
```bash
# Redémarrer Convex dev
# Ctrl+C puis
convex dev
```

## 🎓 Commandes Convex utiles

```bash
# Lister les projets
convex projects list

# Voir les fonctions déployées
convex functions

# Voir les logs en temps réel
convex logs --tail

# Ouvrir le dashboard
convex dashboard

# Déployer manuellement
convex deploy

# Voir l'état du déploiement
convex status
```

## 📚 Ressources

- [Documentation Convex](https://docs.convex.dev)
- [Convex + Next.js Guide](https://docs.convex.dev/quickstart/nextjs)
- [Convex + Clerk Auth](https://docs.convex.dev/auth/clerk)

## ➡️ Prochaine étape

Convex est maintenant configuré ! Passons à l'intégration de **Clerk** pour gérer l'authentification des utilisateurs.

**[Chapitre 4 : Intégration de Clerk pour l'authentification →](04-clerk.md)**

---

<div align="center">

**[← Chapitre précédent](02-cloner-projet.md)** | **[Sommaire](README.md)** | **[Suivant →](04-clerk.md)**

</div>

