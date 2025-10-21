# Chapitre 5 : Configuration de Firecrawl et des clés API

> Configurez Firecrawl pour activer le scraping web intelligent dans vos workflows.

## 🎯 Objectif

À la fin de ce chapitre, vous aurez :
- ✅ Compte **Firecrawl créé**
- ✅ Clé API **générée** et configurée
- ✅ **Crédits gratuits** activés (500 scrapes/mois)
- ✅ Premier **test de scraping** réussi
- ✅ Firecrawl **intégré** dans Open Agent Builder

## ⏱️ Temps estimé : 10 minutes

## 📚 Rappel : Qu'est-ce que Firecrawl ?

Firecrawl est une **API de scraping web** qui :
- 🌐 Rend le **JavaScript** automatiquement
- 🧹 **Nettoie** le HTML (enlève ads, menus, etc.)
- 📄 Retourne du **Markdown** propre (optimisé pour LLMs)
- 🔍 Offre **Search** (scraper des résultats de recherche)
- 🕷️ Offre **Crawl** (navigation multi-pages)
- 🛡️ Gère l'**anti-bot** et les **proxies**

**Alternative à** : BeautifulSoup + Selenium + Proxies + Nettoyage HTML manuel

## 🆕 Créer un compte Firecrawl

### Étape 1 : Inscription

1. Visitez [firecrawl.dev](https://firecrawl.dev) (ou [mendable.ai/firecrawl](https://mendable.ai/firecrawl))
2. Cliquez sur **"Get Started"** ou **"Try for Free"**
3. **Inscrivez-vous** avec :
   - Email + mot de passe
   - Ou GitHub

**Formulaire d'inscription** :

```
┌──────────────────────────────────────────┐
│  Sign up for Firecrawl                   │
│                                          │
│  Email: [your@email.com             ]   │
│  Password: [****************       ]   │
│                                          │
│  [Continue with Email]                   │
│                                          │
│  Or:                                     │
│  [Continue with GitHub]                  │
└──────────────────────────────────────────┘
```

### Étape 2 : Vérifier l'email

Vérifiez votre boîte email et cliquez sur le lien de vérification.

### Étape 3 : Dashboard Firecrawl

Après vérification, vous accédez au dashboard :

```
┌──────────────────────────────────────────┐
│  Firecrawl Dashboard                     │
├──────────────────────────────────────────┤
│  Free Plan                               │
│  • 500 credits/month                     │
│  • 1 concurrent scrape                   │
│                                          │
│  Usage this month: 0 / 500               │
│                                          │
│  [Upgrade to Pro]                        │
└──────────────────────────────────────────┘
```

**Plan gratuit** :
- ✅ 500 crédits/mois (1 crédit = 1 page scrapée)
- ✅ Parfait pour prototypage et tests
- ✅ Toutes les features (scrape, search, crawl)

## 🔑 Obtenir la clé API

### Dashboard → API Keys

1. Dans le dashboard Firecrawl, allez dans **"API Keys"** (menu gauche)
2. Vous verrez une clé par défaut déjà générée :

```
┌──────────────────────────────────────────┐
│  API Keys                                │
├──────────────────────────────────────────┤
│                                          │
│  Default Key                             │
│  fc_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx     │
│  [Copy] [Regenerate] [Delete]            │
│                                          │
│  [Create new API key]                    │
└──────────────────────────────────────────┘
```

3. **Cliquez sur "Copy"** pour copier la clé

### Ajouter à `.env.local`

**Ouvrez `.env.local`** :

```bash
code .env.local
```

**Ajoutez la clé Firecrawl** :

```env
# Firecrawl
FIRECRAWL_API_KEY=fc_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

**Exemple complet de `.env.local` à ce stade** :

```env
# Convex
CONVEX_DEPLOYMENT=prod:open-agent-builder-123456
NEXT_PUBLIC_CONVEX_URL=https://amazing-turtle-456.convex.cloud

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_bXl0ZXN0a2V5MTIzNDU2Nzg5MA==
CLERK_SECRET_KEY=sk_test_c2VjcmV0a2V5MTIzNDU2Nzg5MDEy

# Firecrawl
FIRECRAWL_API_KEY=fc_1234567890abcdefghijklmnopqrstuvwxyz

# LLMs (à remplir au chapitre suivant)
ANTHROPIC_API_KEY=
OPENAI_API_KEY=
GROQ_API_KEY=

# App URL
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## 🧪 Tester Firecrawl

### Option 1 : Test depuis le dashboard Firecrawl

Dans le dashboard Firecrawl, allez dans **"Playground"** :

```
┌──────────────────────────────────────────┐
│  Playground                              │
│                                          │
│  URL: [https://example.com          ]   │
│                                          │
│  Mode: (•) Scrape  ( ) Crawl  ( ) Search│
│                                          │
│  [Run]                                   │
└──────────────────────────────────────────┘
```

**Testez** :
1. Entrez `https://news.ycombinator.com`
2. Sélectionnez **"Scrape"**
3. Cliquez **"Run"**
4. ✅ Vous devriez voir le contenu en Markdown

### Option 2 : Test depuis votre terminal

Créez un fichier de test :

```bash
touch test-firecrawl.js
```

**Contenu** :

```javascript
// test-firecrawl.js
const FirecrawlApp = require('@mendable/firecrawl-js');

const app = new FirecrawlApp({
  apiKey: process.env.FIRECRAWL_API_KEY
});

async function test() {
  try {
    const result = await app.scrapeUrl('https://news.ycombinator.com', {
      formats: ['markdown']
    });
    
    console.log('✅ Firecrawl works!');
    console.log('Markdown length:', result.markdown.length);
    console.log('First 200 chars:', result.markdown.substring(0, 200));
  } catch (error) {
    console.error('❌ Error:', error.message);
  }
}

test();
```

**Exécuter** :

```bash
# Installer le package Firecrawl (si pas déjà fait)
npm install @mendable/firecrawl-js

# Lancer le test
node test-firecrawl.js
```

**Sortie attendue** :

```
✅ Firecrawl works!
Markdown length: 15234
First 200 chars: # Hacker News

New | Past | Comments | Ask | Show | Jobs | Submit

1. Example Article Title (example.com)
   123 points by user | 45 comments

2. Another Article...
```

### Option 3 : Test dans Open Agent Builder

**Redémarrez le serveur** :

```bash
npm run dev
```

**Créez un workflow de test** :

1. Visitez [http://localhost:3000/dashboard](http://localhost:3000/dashboard)
2. Cliquez **"New Workflow"**
3. Ajoutez un **MCP Tool Node** :
   - Server: **Firecrawl**
   - Tool: **scrape**
   - URL: `https://example.com`
   - Format: `markdown`
4. Connectez **Start → Firecrawl → End**
5. Cliquez **"Run Workflow"**
6. ✅ Vous devriez voir le résultat en Markdown dans les logs

## 📊 Comprendre l'utilisation et les crédits

### Dashboard Firecrawl → Usage

```
┌──────────────────────────────────────────┐
│  Usage Statistics                        │
├──────────────────────────────────────────┤
│  This month:                             │
│  • Scrapes: 12 / 500                     │
│  • Searches: 3                           │
│  • Crawls: 1 (150 pages)                 │
│                                          │
│  Total credits used: 165 / 500           │
│                                          │
│  [View detailed logs]                    │
└──────────────────────────────────────────┘
```

### Coût par opération

| Opération | Coût (crédits) |
|-----------|----------------|
| **Scrape** (1 page) | 1 crédit |
| **Search** (1 query) | 1 crédit |
| **Crawl** (N pages) | N crédits |

**Exemple de calcul** :

```
Workflow quotidien:
• 10 scrapes/jour × 30 jours = 300 crédits/mois ✅ OK
• 5 searches/jour × 30 jours = 150 crédits/mois ✅ OK
• 1 crawl de 20 pages/semaine × 4 = 80 crédits/mois ✅ OK
────────────────────────────────────────────────────
Total: 530 crédits/mois → ⚠️ Dépassement léger
Solution: Plan Pro ($49/mois = 10K crédits)
```

## 🚀 Features avancées de Firecrawl

### 1. Extraction structurée avec schema

```javascript
const result = await firecrawl.scrapeUrl('https://shop.com/product', {
  formats: ['extract'],
  extract: {
    schema: {
      type: 'object',
      properties: {
        name: { type: 'string' },
        price: { type: 'number' },
        inStock: { type: 'boolean' }
      }
    }
  }
});

// Résultat structuré :
{
  name: "iPhone 15",
  price: 999,
  inStock: true
}
```

### 2. Search avec scraping automatique

```javascript
const results = await firecrawl.search({
  query: 'best AI tools 2025',
  limit: 10,
  scrapeOptions: {
    formats: ['markdown']
  }
});

// Retourne top 10 résultats avec contenu scrapé
```

### 3. Crawl multi-pages

```javascript
const crawlResult = await firecrawl.crawlUrl('https://docs.example.com', {
  limit: 100,
  maxDepth: 3,
  includePaths: ['/docs/**'],
  excludePaths: ['/blog/**']
});

// Scrape 100 pages max, profondeur 3 niveaux
```

### 4. Wait for JavaScript

```javascript
const result = await firecrawl.scrapeUrl('https://spa-app.com', {
  waitFor: 3000, // Attendre 3 secondes
  formats: ['markdown']
});
```

## 🔐 Sécurité des clés API

### ⚠️ JAMAIS commiter les clés

**Vérifiez `.gitignore`** :

```gitignore
# .gitignore (déjà présent dans le projet)
.env.local
.env
.env*.local
```

### Rotation des clés

Si vous pensez qu'une clé a été compromise :

1. **Dashboard Firecrawl** → **API Keys**
2. Cliquez **"Regenerate"** sur la clé concernée
3. Mettez à jour `.env.local` avec la nouvelle clé
4. Redémarrez le serveur

### Variables d'environnement par utilisateur (avancé)

Dans Open Agent Builder, les utilisateurs peuvent ajouter **leurs propres clés Firecrawl** :

```typescript
// Workflow execution avec clé utilisateur
const userApiKey = await getUserFirecrawlKey(userId);

const firecrawl = new FirecrawlApp({
  apiKey: userApiKey || process.env.FIRECRAWL_API_KEY // Fallback
});
```

Cela permet :
- ✅ Utilisateurs apportent leurs propres quotas
- ✅ Pas de limite sur votre clé globale
- ✅ Billing séparé par utilisateur

## 📈 Plans et pricing

| Plan | Prix/mois | Crédits | Use Case |
|------|-----------|---------|----------|
| **Free** | $0 | 500 | Tests, prototypes |
| **Starter** | $49 | 10,000 | Petits projets |
| **Pro** | $199 | 50,000 | Production |
| **Enterprise** | Custom | Illimité | Scale |

**Recommandation** :
- Développement : **Free** (largement suffisant)
- MVP/Beta : **Starter**
- Production avec users : **Pro** ou user-bring-own-key

## ✅ Vérification

**Checklist de fin de chapitre** :

- [ ] Compte Firecrawl **créé** ✅
- [ ] Clé API **générée** ✅
- [ ] Clé **ajoutée** à `.env.local` ✅
- [ ] Test scraping **réussi** (dashboard ou terminal) ✅
- [ ] Test dans Open Agent Builder **fonctionnel** ✅
- [ ] Crédits gratuits **activés** (500/mois) ✅

**Commande de vérification** :

```bash
# Vérifier que la clé est bien dans .env.local
grep FIRECRAWL .env.local

# Doit afficher:
# FIRECRAWL_API_KEY=fc_xxxxxxx
```

## 🐛 Troubleshooting

### `401 Unauthorized`

**Solution** :
- Vérifier que la clé dans `.env.local` est correcte
- Copier-coller depuis le dashboard Firecrawl (pas d'espace en trop)
- Redémarrer le serveur (`npm run dev`)

### `429 Too Many Requests`

**Solution** :
- Vous avez dépassé les 500 crédits/mois
- Dashboard Firecrawl → Usage → Voir détails
- Solutions :
  1. Attendre le reset mensuel
  2. Upgrade vers plan payant
  3. Optimiser workflows (moins de scrapes)

### `Timeout error`

**Solution** :
```javascript
// Augmenter le timeout
await firecrawl.scrapeUrl(url, {
  timeout: 30000, // 30 secondes
  waitFor: 5000    // Attendre le JS
});
```

### `Blocked by anti-bot`

**Solution** :
- Firecrawl gère normalement l'anti-bot
- Si problème persiste : contacter support Firecrawl
- Certains sites (ex: banking) bloquent systématiquement

## 🎓 Best practices

### 1. Caching des résultats

```javascript
// Éviter de scraper la même page plusieurs fois
const cacheKey = `scrape:${url}`;
let result = cache.get(cacheKey);

if (!result) {
  result = await firecrawl.scrapeUrl(url);
  cache.set(cacheKey, result, { ttl: 3600 }); // 1h
}
```

### 2. Rate limiting côté client

```javascript
// Ne pas scraper trop vite
const delay = (ms) => new Promise(resolve => setTimeout(resolve, ms));

for (const url of urls) {
  await firecrawl.scrapeUrl(url);
  await delay(1000); // 1 seconde entre chaque
}
```

### 3. Error handling

```javascript
try {
  const result = await firecrawl.scrapeUrl(url);
} catch (error) {
  if (error.status === 429) {
    // Quota exceeded
    await handleQuotaExceeded();
  } else if (error.status === 404) {
    // Page not found
    console.log('Page does not exist');
  } else {
    // Other error
    throw error;
  }
}
```

## 📚 Ressources

- [Documentation Firecrawl](https://docs.firecrawl.dev)
- [API Reference](https://docs.firecrawl.dev/api-reference)
- [Firecrawl SDK (JS)](https://github.com/mendableai/firecrawl-js)
- [Pricing](https://firecrawl.dev/pricing)

## ➡️ Prochaine étape

Firecrawl est maintenant configuré ! Passons à la configuration des **LLMs** (Claude, GPT, Groq) pour ajouter l'intelligence artificielle à vos workflows.

**[Chapitre 6 : Configuration des LLMs →](06-llms.md)**

---

<div align="center">

**[← Chapitre précédent](04-clerk.md)** | **[Sommaire](README.md)** | **[Suivant →](06-llms.md)**

</div>

