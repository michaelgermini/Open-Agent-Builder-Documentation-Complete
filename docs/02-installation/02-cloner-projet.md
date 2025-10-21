# Chapitre 2 : Cloner et lancer le projet Open Agent Builder

> Obtenez le code source et lancez votre premier serveur de développement.

## 🎯 Objectif

À la fin de ce chapitre, vous aurez :
- ✅ Code source **cloné** depuis GitHub
- ✅ Dépendances **installées** (npm install)
- ✅ Structure du projet **comprise**
- ✅ Serveur de développement **lancé** (localhost:3000)

## ⏱️ Temps estimé : 10-15 minutes

## 📁 Cloner le repository

### Option 1 : Via HTTPS (recommandé pour débutants)

```bash
# Créer un dossier pour vos projets (optionnel)
mkdir ~/projects
cd ~/projects

# Cloner le repository
git clone https://github.com/mendableai/open-agent-builder.git

# Entrer dans le dossier
cd open-agent-builder
```

### Option 2 : Via SSH (si vous avez configuré des clés SSH)

```bash
git clone git@github.com:mendableai/open-agent-builder.git
cd open-agent-builder
```

### Option 3 : Fork puis clone (recommandé pour contributions)

1. Visitez [https://github.com/mendableai/open-agent-builder](https://github.com/mendableai/open-agent-builder)
2. Cliquez sur **Fork** (en haut à droite)
3. Clonez **votre fork** :

```bash
git clone https://github.com/VOTRE-USERNAME/open-agent-builder.git
cd open-agent-builder

# Ajouter l'upstream pour sync ultérieur
git remote add upstream https://github.com/mendableai/open-agent-builder.git
```

## 📂 Structure du projet

Une fois cloné, voici ce que vous verrez :

```
open-agent-builder/
├── app/                    # Code Next.js (App Router)
│   ├── (dashboard)/        # Routes protégées
│   ├── (auth)/             # Pages auth (login, signup)
│   ├── api/                # API routes
│   └── layout.tsx          # Layout principal
├── components/             # Composants React réutilisables
│   ├── ui/                 # Composants UI (Shadcn)
│   ├── nodes/              # Nodes React Flow
│   └── workflow/           # Workflow editor
├── convex/                 # Backend Convex
│   ├── workflows.ts        # Gestion workflows
│   ├── executions.ts       # Exécutions
│   ├── auth.ts             # Auth avec Clerk
│   └── schema.ts           # Schéma de base de données
├── lib/                    # Utilitaires
│   ├── langgraph/          # LangGraph integration
│   ├── mcp/                # MCP servers
│   └── utils.ts            # Helpers
├── public/                 # Assets statiques
├── .env.example            # Template des variables d'env
├── .env.local              # Vos variables (à créer)
├── package.json            # Dépendances npm
├── convex.json             # Config Convex
├── tsconfig.json           # Config TypeScript
├── tailwind.config.ts      # Config Tailwind CSS
└── next.config.mjs         # Config Next.js
```

### Fichiers clés à connaître

| Fichier | Rôle |
|---------|------|
| `package.json` | Définit les dépendances et scripts npm |
| `.env.local` | Variables d'environnement (clés API) |
| `convex.json` | Configuration du backend Convex |
| `app/layout.tsx` | Layout React principal |
| `convex/workflows.ts` | Logique métier des workflows |

## 📦 Installation des dépendances

### Installer les packages npm

```bash
# Depuis la racine du projet
npm install
```

**Ce que fait cette commande** :
- Lit `package.json`
- Télécharge toutes les dépendances
- Crée le dossier `node_modules/` (ignoré par Git)
- Génère `package-lock.json` (lock des versions)

**Temps d'installation** : 2-5 minutes selon votre connexion internet.

**Sortie attendue** :
```
added 1247 packages, and audited 1248 packages in 2m

found 0 vulnerabilities
```

### En cas d'erreur

**Erreur : `npm ERR! ERESOLVE unable to resolve dependency tree`**

**Solution** :
```bash
# Forcer l'installation (legacy peer deps)
npm install --legacy-peer-deps
```

**Erreur : `gyp ERR! build error`**

**Solution Windows** :
```powershell
# Installer les build tools Windows
npm install --global --production windows-build-tools
```

**Solution macOS** :
```bash
# Installer Xcode Command Line Tools
xcode-select --install
```

## 🔧 Configuration initiale

### Créer le fichier `.env.local`

```bash
# Copier le template
cp .env.example .env.local

# Ou sur Windows PowerShell:
copy .env.example .env.local
```

**Ouvrez `.env.local` dans votre éditeur** :

```bash
# VS Code
code .env.local

# Ou autre éditeur
nano .env.local
```

**Contenu initial** (ne remplissez pas encore les valeurs) :

```env
# Convex
CONVEX_DEPLOYMENT=
NEXT_PUBLIC_CONVEX_URL=

# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

# Firecrawl
FIRECRAWL_API_KEY=

# LLMs (optionnel)
ANTHROPIC_API_KEY=
OPENAI_API_KEY=
GROQ_API_KEY=

# App URL
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

**Note** : Nous remplirons ces valeurs dans les prochains chapitres. Pour l'instant, laissez-les vides.

## 🚀 Premier lancement (mode dégradé)

Même sans configuration complète, vous pouvez lancer le serveur pour vérifier que tout fonctionne.

```bash
npm run dev
```

**Sortie attendue** :

```
  ▲ Next.js 16.0.0
  - Local:        http://localhost:3000
  - Network:      http://192.168.1.100:3000

 ✓ Ready in 3.2s
```

**Ouvrez votre navigateur** : [http://localhost:3000](http://localhost:3000)

### Ce que vous devriez voir

**Scénario 1 : Page d'authentification**
```
┌─────────────────────────────────┐
│  Open Agent Builder             │
│                                 │
│  [Sign In] [Sign Up]            │
│                                 │
│  (Clerk auth widgets)           │
└─────────────────────────────────┘
```

✅ **C'est normal** ! L'authentification n'est pas encore configurée.

**Scénario 2 : Erreur de connexion Convex**
```
Error: Convex deployment URL not configured
```

✅ **C'est normal** ! Nous configurerons Convex au prochain chapitre.

**Scénario 3 : Page blanche ou erreur 500**

❌ **Problème** : Vérifiez :
1. Les erreurs dans le terminal
2. La console du navigateur (F12)
3. Que le port 3000 n'est pas déjà utilisé

## 🔍 Explorer le code

### Ouvrir le projet dans VS Code

```bash
# Depuis le dossier du projet
code .
```

### Fichiers à explorer

**1. `app/page.tsx`** - Page d'accueil

```typescript
// Regardez comment la page est structurée
export default function Home() {
  return (
    <main>
      {/* Code de la landing page */}
    </main>
  );
}
```

**2. `components/workflow/workflow-canvas.tsx`** - Éditeur de workflows

```typescript
// Le canvas React Flow où vous créerez vos workflows
import ReactFlow from 'reactflow';
// ...
```

**3. `convex/workflows.ts`** - Backend des workflows

```typescript
// Les mutations et queries Convex
import { mutation, query } from "./_generated/server";
// ...
```

## 📝 Scripts npm disponibles

Le fichier `package.json` définit ces scripts :

```json
{
  "scripts": {
    "dev": "next dev",           // Lancer en développement
    "build": "next build",        // Build production
    "start": "next start",        // Serveur production
    "lint": "next lint",          // Linter
    "convex:dev": "convex dev"    // Convex en mode dev
  }
}
```

**Utilisation** :

```bash
# Développement
npm run dev

# Build production
npm run build

# Linter (vérifier le code)
npm run lint

# Convex (nous verrons ça au chapitre 3)
npm run convex:dev
```

## 🎨 Personnalisation (optionnel)

### Changer le port par défaut

Si le port 3000 est déjà utilisé :

**Méthode 1 : Variable d'environnement**

```bash
# Ajouter à .env.local
PORT=3001
```

**Méthode 2 : Dans le script**

```bash
# macOS/Linux
PORT=3001 npm run dev

# Windows PowerShell
$env:PORT=3001; npm run dev
```

### Changer le nom de l'app

Éditez `package.json` :

```json
{
  "name": "mon-agent-builder",  // Votre nom
  "version": "1.0.0",
  // ...
}
```

## ✅ Vérification

**Checklist de fin de chapitre** :

- [ ] Repository **cloné** avec succès ✅
- [ ] `npm install` **exécuté** sans erreur ✅
- [ ] Fichier `.env.local` **créé** (même vide) ✅
- [ ] `npm run dev` **lance le serveur** ✅
- [ ] Page accessible sur **http://localhost:3000** ✅
- [ ] Projet **ouvert dans VS Code** ✅

**Commande de vérification finale** :

```bash
# Doit afficher la structure du projet
ls -la

# Doit exister
ls node_modules/
ls .env.local
```

## 🐛 Troubleshooting

### Port 3000 déjà utilisé

**Erreur** :
```
Error: listen EADDRINUSE: address already in use :::3000
```

**Solution** :
```bash
# Trouver et tuer le processus
# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# macOS/Linux
lsof -ti:3000 | xargs kill -9

# Ou changer de port (voir ci-dessus)
```

### `npm install` échoue

**Solution 1 : Nettoyer le cache**
```bash
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

**Solution 2 : Utiliser une version Node.js différente**
```bash
# Avec nvm
nvm install 20
nvm use 20
npm install
```

### Module not found après install

**Solution** :
```bash
# Réinstaller les dépendances
rm -rf node_modules
npm install
```

## 🎓 Commandes Git utiles

```bash
# Vérifier la branche actuelle
git branch

# Voir les changements
git status

# Mettre à jour depuis upstream
git pull upstream main

# Créer une branche pour vos modifications
git checkout -b ma-feature
```

## ➡️ Prochaine étape

Le projet est cloné et fonctionnel localement ! Il est temps de configurer **Convex**, le backend temps réel qui alimentera vos workflows.

**[Chapitre 3 : Configuration du projet Convex →](03-convex.md)**

---

<div align="center">

**[← Chapitre précédent](01-prerequis.md)** | **[Sommaire](README.md)** | **[Suivant →](03-convex.md)**

</div>

