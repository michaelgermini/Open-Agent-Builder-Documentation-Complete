# Chapitre 7 : Vérification du setup complet

> Testez l'ensemble de votre installation et créez votre premier workflow fonctionnel.

## 🎯 Objectif

À la fin de ce chapitre, vous aurez :
- ✅ **Vérifié** que tous les services fonctionnent
- ✅ **Créé et testé** un premier workflow complet
- ✅ **Validé** l'intégration Convex + Clerk + Firecrawl + LLM
- ✅ **Résolu** les éventuels problèmes
- ✅ Un système **100% opérationnel** prêt à l'emploi

## ⏱️ Temps estimé : 15-20 minutes

## 📋 Checklist pré-vérification

Avant de commencer les tests, assurez-vous d'avoir :

### Services configurés

- [ ] **Node.js** >= 18.0 installé
- [ ] **Projet cloné** et `npm install` effectué
- [ ] **Convex** : Projet créé, déployé, variables dans `.env.local`
- [ ] **Clerk** : Application créée, clés dans `.env.local`
- [ ] **Firecrawl** : Clé API dans `.env.local`
- [ ] **LLM** : Au moins 1 clé (Claude/GPT/Groq) dans `.env.local`

### Fichier `.env.local` complet

```bash
cat .env.local
```

**Doit contenir** (avec vos vraies valeurs) :

```env
# Convex
CONVEX_DEPLOYMENT=prod:open-agent-builder-xxxxx
NEXT_PUBLIC_CONVEX_URL=https://xxxxx.convex.cloud

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_xxxxx
CLERK_SECRET_KEY=sk_test_xxxxx

# Firecrawl
FIRECRAWL_API_KEY=fc_xxxxx

# LLMs (au moins 1)
ANTHROPIC_API_KEY=sk-ant-xxxxx
# OPENAI_API_KEY=sk-proj-xxxxx
# GROQ_API_KEY=gsk_xxxxx

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## 🚀 Test 1 : Démarrage des serveurs

### Lancer les serveurs

**Terminal 1 : Next.js**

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

**Terminal 2 : Convex (optionnel mais recommandé)**

```bash
convex dev
```

**Sortie attendue** :

```
✓ Convex functions ready
  watching for file changes...

   Logs streaming from https://xxxxx.convex.cloud
```

### Vérifier l'accès

**Ouvrez** [http://localhost:3000](http://localhost:3000)

✅ **Success** : Page charge sans erreur  
❌ **Échec** : Voir [Troubleshooting](#-troubleshooting)

## 🔐 Test 2 : Authentification Clerk

### Créer un compte test

1. Visitez [http://localhost:3000/sign-up](http://localhost:3000/sign-up)
2. **Remplissez le formulaire** :
   ```
   Email: test@example.com
   Password: TestPassword123!
   ```
3. **Vérifiez l'email** (lien de vérification)
4. ✅ **Redirigé vers** `/dashboard`

### Vérifier la session

**Dans la console du navigateur (F12)** :

```javascript
// Devrait afficher les infos utilisateur
console.log(window.Clerk?.user);
```

**Sortie attendue** :

```json
{
  "id": "user_xxxxx",
  "firstName": "Test",
  "emailAddress": "test@example.com",
  ...
}
```

### Test de déconnexion

1. Cliquez sur **avatar utilisateur** (en haut à droite)
2. Cliquez **"Sign out"**
3. ✅ Redirigé vers `/sign-in`

### Dashboard Clerk

**Vérifiez dans le dashboard Clerk** :
1. Visitez [dashboard.clerk.com](https://dashboard.clerk.com)
2. Sélectionnez votre app "Open Agent Builder"
3. **Users** → Vous devriez voir `test@example.com`

✅ **Test réussi** si l'utilisateur apparaît.

## 🗄️ Test 3 : Convex Database

### Accéder au dashboard Convex

```bash
convex dashboard
```

**Ou manuellement** : [dashboard.convex.dev](https://dashboard.convex.dev)

### Vérifier les tables

**Dashboard Convex** → **Data** :

```
Tables:
├─ workflows (0 documents)
├─ executions (0 documents)
└─ apiKeys (0 documents)
```

✅ **Les tables existent** (même vides pour l'instant)

### Tester une mutation depuis le dashboard

**Dashboard Convex** → **Functions** → Sélectionnez `workflows:create`

**Arguments** :

```json
{
  "name": "Test Workflow",
  "description": "Mon premier workflow",
  "nodes": [],
  "edges": []
}
```

**Cliquez "Run"**

**Résultat attendu** :

```json
{
  "_id": "j123abc...",
  "_creationTime": 1705847234567
}
```

### Vérifier dans Data

**Dashboard Convex** → **Data** → **workflows**

✅ Vous devriez voir votre workflow "Test Workflow"

## 🔥 Test 4 : Firecrawl

### Test depuis l'application

1. **Connectez-vous** à [http://localhost:3000/dashboard](http://localhost:3000/dashboard)
2. Cliquez **"New Workflow"** ou **"Create Workflow"**

### Créer un workflow de test

**Configuration** :

```
Workflow Name: Test Firecrawl Scraping
Description: Test de scraping avec Firecrawl
```

### Ajouter des nodes

**Node 1 : Start Node**
- Déjà présent par défaut

**Node 2 : MCP Tool Node (Firecrawl)**
1. **Glisser** un **MCP Tool Node** sur le canvas
2. **Configuration** :
   ```
   Server: Firecrawl
   Tool: scrape
   URL: https://example.com
   Formats: ["markdown"]
   ```
3. **Connecter** : Start → Firecrawl Node

**Node 3 : End Node**
1. **Glisser** un **End Node**
2. **Connecter** : Firecrawl Node → End

**Workflow visuel** :

```
[Start] → [Firecrawl: Scrape example.com] → [End]
```

### Exécuter le workflow

1. Cliquez **"Save Workflow"**
2. Cliquez **"Run"** ou **"Execute"**

### Vérifier le résultat

**Dans l'interface** :

```
Execution Status: ✓ Completed

Results:
┌─────────────────────────────────────┐
│  Node: Firecrawl Scrape             │
│  Status: Success                    │
│  Output:                            │
│  # Example Domain                   │
│                                     │
│  This domain is for use in         │
│  illustrative examples...           │
│  ...                                │
└─────────────────────────────────────┘
```

✅ **Test réussi** si vous voyez le contenu markdown de example.com

## 🤖 Test 5 : Agent IA (LLM)

### Créer un workflow avec IA

**Créez un nouveau workflow** : "Test AI Analysis"

### Ajouter des nodes

**Node 1 : Start**
- Déjà présent

**Node 2 : MCP Tool (Firecrawl)**
- Server: Firecrawl
- Tool: scrape
- URL: `https://news.ycombinator.com`
- Formats: `["markdown"]`

**Node 3 : Agent Node (Claude/GPT)**
1. **Glisser** un **Agent Node**
2. **Configuration** :
   ```
   Provider: Anthropic (ou celui que vous avez configuré)
   Model: claude-3-5-sonnet-20241022
   
   System Prompt:
   You are a helpful assistant that summarizes content.
   
   User Prompt:
   Summarize the following content in 3 bullet points:
   
   {{previous.output.markdown}}
   
   Temperature: 0.7
   Max Tokens: 500
   ```
3. **Connecter** : Firecrawl → Agent Node

**Node 4 : End**
- Connecter : Agent Node → End

**Workflow visuel** :

```
[Start] → [Firecrawl: Scrape HN] → [Agent: Summarize] → [End]
```

### Exécuter et vérifier

**Cliquez "Run"**

**Résultat attendu** :

```
Execution Status: ✓ Completed

Agent Node Output:
┌─────────────────────────────────────┐
│  Here are 3 key points:             │
│                                     │
│  • Top story discusses AI advances  │
│  • Discussion on new programming    │
│    languages                        │
│  • Job postings for engineers       │
└─────────────────────────────────────┘
```

✅ **Test réussi** si l'IA a généré un résumé cohérent

## 🔄 Test 6 : Workflow complexe (Optionnel)

### Workflow avec conditionnels

**Créez** : "Test Advanced Workflow"

**Nodes** :

```
[Start]
  ↓
[Firecrawl: Scrape article]
  ↓
[Agent: Analyze sentiment]
  ↓
[If Node: Sentiment positive?]
  ├─ YES → [Log: "Positive article"]
  └─ NO  → [Log: "Negative article"]
  ↓
[End]
```

**Configuration If Node** :

```javascript
// Condition
input.sentiment === "positive"
```

**Exécutez** et vérifiez que le workflow suit le bon branchement.

## 📊 Dashboard de monitoring

### Voir les exécutions

**Dashboard Convex** → **Data** → **executions**

Vous devriez voir :

```
┌────────────────────────────────────────────┐
│  Executions (4)                            │
├────────────────────────────────────────────┤
│  • Test Firecrawl Scraping                 │
│    Status: completed                       │
│    Duration: 2.3s                          │
│                                            │
│  • Test AI Analysis                        │
│    Status: completed                       │
│    Duration: 5.7s                          │
│                                            │
│  • ...                                     │
└────────────────────────────────────────────┘
```

### Logs en temps réel

**Terminal 2 (convex dev)** affiche les logs :

```
[18:45:23] workflows:execute started
[18:45:24] → Executing node: firecrawl_scrape
[18:45:25] → Firecrawl API called successfully
[18:45:25] → Executing node: agent_analyze
[18:45:28] → Claude API called successfully
[18:45:28] workflows:execute completed (5.2s)
```

## ✅ Checklist finale de vérification

### Services backend

- [ ] **Convex** : Connexion réussie, tables créées ✅
- [ ] **Clerk** : Authentification fonctionne, utilisateur créé ✅
- [ ] **Firecrawl** : Scraping réussi, markdown retourné ✅
- [ ] **LLM** : Inférence réussie, résultat cohérent ✅

### Fonctionnalités frontend

- [ ] **Canvas React Flow** : Drag & drop fonctionne ✅
- [ ] **Création de workflows** : Sauvegarde OK ✅
- [ ] **Exécution de workflows** : Run fonctionne ✅
- [ ] **Logs et résultats** : Affichage en temps réel ✅

### Tests complets

- [ ] **Test 1** : Démarrage serveurs ✅
- [ ] **Test 2** : Authentification Clerk ✅
- [ ] **Test 3** : Convex database ✅
- [ ] **Test 4** : Firecrawl scraping ✅
- [ ] **Test 5** : Agent IA (LLM) ✅
- [ ] **Test 6** (optionnel) : Workflow complexe ✅

## 🐛 Troubleshooting

### Problèmes courants

#### 1. "Failed to fetch" dans la console

**Cause** : Convex non connecté

**Solution** :

```bash
# Vérifier NEXT_PUBLIC_CONVEX_URL dans .env.local
cat .env.local | grep CONVEX

# Redémarrer le serveur
npm run dev
```

#### 2. Redirection infinie sur /sign-in

**Cause** : Clerk mal configuré

**Solution** :

```bash
# Vérifier les clés Clerk
cat .env.local | grep CLERK

# Vérifier middleware.ts → publicRoutes
code middleware.ts
```

#### 3. Firecrawl: 401 Unauthorized

**Cause** : Clé API invalide

**Solution** :

```bash
# Copier-coller la clé depuis dashboard Firecrawl
# Vérifier qu'il n'y a pas d'espace avant/après
cat .env.local | grep FIRECRAWL
```

#### 4. Agent Node ne répond pas

**Cause** : Clé LLM invalide ou crédits épuisés

**Solution** :

```bash
# Vérifier la clé
cat .env.local | grep -E '(ANTHROPIC|OPENAI|GROQ)'

# Vérifier les crédits dans le dashboard du provider
```

#### 5. Workflow ne s'exécute pas

**Cause** : Nodes mal connectés ou config invalide

**Solution** :

1. Vérifier que tous les nodes sont **connectés**
2. Vérifier la **configuration de chaque node**
3. Regarder les **logs Convex** (terminal 2)
4. **Dashboard Convex** → Data → executions → Voir l'erreur

## 🎉 Félicitations !

Si tous les tests sont **verts** ✅, votre installation est **100% fonctionnelle** !

Vous avez maintenant :

```
┌────────────────────────────────────────────┐
│  ✓ Environnement de développement prêt     │
│  ✓ Tous les services configurés            │
│  ✓ Premier workflow testé avec succès      │
│  ✓ Compréhension du système complet        │
└────────────────────────────────────────────┘
```

## ➡️ Prochaine étape

Votre système fonctionne en local. Il est temps de le **déployer en production** sur Vercel pour le rendre accessible au monde entier !

**[Chapitre 8 : Déploiement local et sur Vercel →](08-deploiement.md)**

---

<div align="center">

**[← Chapitre précédent](06-llms.md)** | **[Sommaire](README.md)** | **[Suivant →](08-deploiement.md)**

</div>

