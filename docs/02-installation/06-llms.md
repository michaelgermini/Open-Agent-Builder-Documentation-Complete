# Chapitre 6 : Configuration des LLMs (Claude, GPT-5, Groq)

> Configurez les modèles d'IA pour alimenter vos agents intelligents.

## 🎯 Objectif

À la fin de ce chapitre, vous aurez :
- ✅ Au moins **1 LLM configuré** (Claude recommandé)
- ✅ Clés API **ajoutées** à `.env.local`
- ✅ **Test d'inference** réussi
- ✅ Compréhension des **différents LLMs** et leurs use cases

## ⏱️ Temps estimé : 15-20 minutes

## 🤖 Panorama des LLMs disponibles

Open Agent Builder supporte 3 providers principaux :

| Provider | Modèle | Prix | Vitesse | Use Case |
|----------|--------|------|---------|----------|
| **Anthropic** | Claude 3.5 Sonnet | $$ | Moyen | ✅ **Recommandé** : Analyse, raisonnement |
| **OpenAI** | GPT-4o / GPT-5 | $$$ | Moyen | Alternative à Claude |
| **Groq** | Llama 3.1 (70B) | $ | ⚡ Ultra-rapide | Inférence simple et rapide |

### Comparatif détaillé

```
Claude 3.5 Sonnet (Anthropic)
────────────────────────────
✅ Excellent raisonnement
✅ 200K context window
✅ Très bon pour extraction structurée
✅ $3/M input tokens, $15/M output
⚠️ Modérément rapide

GPT-4o (OpenAI)
───────────────
✅ Très polyvalent
✅ 128K context window
✅ Vision (images)
⚠️ $5/M input tokens, $15/M output
⚠️ Modérément rapide

GPT-5 (OpenAI - nouveau)
────────────────────────
✅ Raisonnement amélioré
✅ Multimodal
⚠️ Plus cher que GPT-4
⚠️ Limité en beta

Llama 3.1 70B via Groq
──────────────────────
✅ GRATUIT (rate limits)
✅ Ultra-rapide (tokens/s)
✅ Open source
⚠️ Moins précis que Claude/GPT
⚠️ Context window limité (8K)
```

### Recommandation par use case

| Use Case | LLM Recommandé | Alternative |
|----------|----------------|-------------|
| Extraction de données | **Claude 3.5** | GPT-4o |
| Analyse de texte | **Claude 3.5** | GPT-4 |
| Résumés | **Claude 3.5** | Groq |
| Génération rapide | **Groq** | GPT-4o |
| Vision (images) | **GPT-4o** | - |
| Budget limité | **Groq** | Claude Haiku |

## 🟦 Configuration : Anthropic Claude (Recommandé)

### Étape 1 : Créer un compte Anthropic

1. Visitez [console.anthropic.com](https://console.anthropic.com)
2. Cliquez **"Sign Up"**
3. Inscrivez-vous avec **email** ou **Google**

### Étape 2 : Obtenir des crédits gratuits

Anthropic offre **$5 de crédits gratuits** pour tester :

```
┌──────────────────────────────────────────┐
│  Welcome to Anthropic Console            │
│                                          │
│  Free credits: $5.00                     │
│  (≈ 1-2M tokens)                         │
│                                          │
│  [Start using Claude]                    │
└──────────────────────────────────────────┘
```

**$5 = environ** :
- 1.5M tokens d'input
- 300K tokens d'output
- Parfait pour prototyper !

### Étape 3 : Générer une clé API

1. **Console Anthropic** → **"API Keys"** (menu gauche)
2. Cliquez **"Create Key"**
3. **Nommez la clé** : `open-agent-builder`
4. Cliquez **"Create Key"**
5. **Copiez immédiatement** (ne sera plus visible)

```
┌──────────────────────────────────────────┐
│  New API Key Created                     │
│                                          │
│  sk-ant-xxxxxxxxxxxxxxxxxxxxxxxxxxxxx    │
│                                          │
│  ⚠️  Copy now! Won't be shown again      │
│  [Copy to clipboard]                     │
└──────────────────────────────────────────┘
```

### Étape 4 : Ajouter à `.env.local`

```env
# LLMs
ANTHROPIC_API_KEY=sk-ant-api03-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### Étape 5 : Test

**Créer un fichier de test** :

```bash
touch test-claude.js
```

**Contenu** :

```javascript
// test-claude.js
const Anthropic = require('@anthropic-ai/sdk');

const client = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY
});

async function test() {
  try {
    const message = await client.messages.create({
      model: 'claude-3-5-sonnet-20241022',
      max_tokens: 100,
      messages: [{
        role: 'user',
        content: 'Say hello in French'
      }]
    });
    
    console.log('✅ Claude works!');
    console.log('Response:', message.content[0].text);
  } catch (error) {
    console.error('❌ Error:', error.message);
  }
}

test();
```

**Exécuter** :

```bash
# Installer le SDK Anthropic
npm install @anthropic-ai/sdk

# Lancer le test
node test-claude.js
```

**Sortie attendue** :

```
✅ Claude works!
Response: Bonjour ! Comment allez-vous ?
```

## 🟢 Configuration : OpenAI GPT (Alternative)

### Étape 1 : Créer un compte OpenAI

1. Visitez [platform.openai.com](https://platform.openai.com)
2. Cliquez **"Sign up"**
3. Inscrivez-vous avec **email** ou **Google**

### Étape 2 : Ajouter du crédit

⚠️ **OpenAI ne donne plus de crédits gratuits** (depuis 2024). Vous devez ajouter au moins **$5** :

1. **OpenAI Dashboard** → **"Billing"**
2. **"Add payment method"**
3. Ajoutez carte bancaire
4. **"Add credit"** : $5 minimum

### Étape 3 : Générer une clé API

1. **OpenAI Dashboard** → **"API Keys"**
2. Cliquez **"Create new secret key"**
3. **Nom** : `open-agent-builder`
4. **Permissions** : All (ou Read/Write)
5. **Copiez la clé**

```
┌──────────────────────────────────────────┐
│  API Key Created                         │
│                                          │
│  sk-proj-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx  │
│                                          │
│  ⚠️  Save now! Won't be shown again      │
│  [Copy]                                  │
└──────────────────────────────────────────┘
```

### Étape 4 : Ajouter à `.env.local`

```env
# LLMs
OPENAI_API_KEY=sk-proj-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### Étape 5 : Test

```javascript
// test-gpt.js
const OpenAI = require('openai');

const client = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY
});

async function test() {
  try {
    const completion = await client.chat.completions.create({
      model: 'gpt-4o-mini',
      messages: [{
        role: 'user',
        content: 'Say hello in French'
      }]
    });
    
    console.log('✅ GPT works!');
    console.log('Response:', completion.choices[0].message.content);
  } catch (error) {
    console.error('❌ Error:', error.message);
  }
}

test();
```

```bash
npm install openai
node test-gpt.js
```

## ⚡ Configuration : Groq (Gratuit et ultra-rapide)

### Étape 1 : Créer un compte Groq

1. Visitez [console.groq.com](https://console.groq.com)
2. Cliquez **"Sign in"**
3. Inscrivez-vous avec **email** ou **Google**

### Étape 2 : Plan gratuit

**Groq est GRATUIT** avec rate limits :

```
Free Tier:
• 30 requests/minute
• 6,000 requests/day
• Modèles: Llama 3.1 (8B, 70B), Mixtral, etc.
• Vitesse: 300-500 tokens/seconde (!)
```

### Étape 3 : Générer une clé API

1. **Groq Console** → **"API Keys"**
2. Cliquez **"Create API Key"**
3. **Nom** : `open-agent-builder`
4. **Copiez la clé**

```
gsk_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### Étape 4 : Ajouter à `.env.local`

```env
# LLMs
GROQ_API_KEY=gsk_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### Étape 5 : Test

```javascript
// test-groq.js
const Groq = require('groq-sdk');

const client = new Groq({
  apiKey: process.env.GROQ_API_KEY
});

async function test() {
  try {
    const completion = await client.chat.completions.create({
      model: 'llama-3.1-70b-versatile',
      messages: [{
        role: 'user',
        content: 'Say hello in French'
      }]
    });
    
    console.log('✅ Groq works!');
    console.log('Response:', completion.choices[0].message.content);
  } catch (error) {
    console.error('❌ Error:', error.message);
  }
}

test();
```

```bash
npm install groq-sdk
node test-groq.js
```

## 🎛️ Configuration dans Open Agent Builder

### Sélection du LLM dans un Agent Node

Quand vous créez un **Agent Node** dans un workflow :

```
┌────────────────────────────────────┐
│  Agent Node Configuration          │
├────────────────────────────────────┤
│  Provider:                         │
│  ( ) OpenAI                        │
│  (•) Anthropic                     │
│  ( ) Groq                          │
│                                    │
│  Model:                            │
│  [claude-3-5-sonnet-20241022 ▼]   │
│                                    │
│  System Prompt:                    │
│  ┌──────────────────────────────┐ │
│  │ You are a helpful assistant  │ │
│  └──────────────────────────────┘ │
│                                    │
│  Temperature: [0.7] ──────○────── │
│                                    │
│  Max Tokens: [2000]                │
└────────────────────────────────────┘
```

**Le bon modèle est automatiquement sélectionné** selon le provider choisi.

## 💰 Gestion des coûts

### Anthropic Claude

```
Pricing (Claude 3.5 Sonnet):
• Input:  $3 / 1M tokens
• Output: $15 / 1M tokens

Exemple de coût:
────────────────
Scraper 100 pages/jour avec analyse Claude:
• Input: ~500K tokens/jour  → $1.50/jour
• Output: ~100K tokens/jour → $1.50/jour
• Total: ~$3/jour = $90/mois
```

**Optimisations** :
- Utiliser **Claude Haiku** (10x moins cher) pour tâches simples
- Cacher les résultats (éviter analyses redondantes)
- Prompt engineering (réduire les tokens output)

### OpenAI GPT

```
Pricing (GPT-4o):
• Input:  $5 / 1M tokens
• Output: $15 / 1M tokens

GPT-4o-mini (alternative moins chère):
• Input:  $0.15 / 1M tokens
• Output: $0.60 / 1M tokens
```

### Groq (Gratuit)

```
Free Tier:
• 30 req/min
• 6,000 req/day
• Pas de coût $ !

Idéal pour:
• Prototypage
• Résumés simples
• Génération rapide non-critique
```

### Dashboard de monitoring

**Anthropic** : [console.anthropic.com/usage](https://console.anthropic.com/usage)
**OpenAI** : [platform.openai.com/usage](https://platform.openai.com/usage)
**Groq** : [console.groq.com/usage](https://console.groq.com/usage)

## 🔐 Sécurité des clés LLM

### ⚠️ Règles d'or

1. **JAMAIS** commiter les clés dans Git
2. **JAMAIS** exposer côté client (`NEXT_PUBLIC_*`)
3. **Toujours** utiliser variables d'environnement
4. **Rotation** régulière des clés

### .env.local vs Variables d'environnement serveur

```
.env.local (développement):
  • Git ignoré ✅
  • Local uniquement ✅
  • Pas en production ❌

Convex Environment Variables (production):
  • Dashboard Convex → Settings → Environment Variables
  • Sécurisé ✅
  • Accessible backend uniquement ✅
```

## 🎓 Utiliser les LLMs dans le code

### Dans un Agent Node (via UI)

**Configuration visuelle** - Pas de code nécessaire !

### Dans une Convex action (backend)

```typescript
// convex/ai/analyze.ts
import { action } from "../_generated/server";
import Anthropic from "@anthropic-ai/sdk";

export const analyzeText = action({
  args: { text: v.string() },
  handler: async (ctx, args) => {
    const client = new Anthropic({
      apiKey: process.env.ANTHROPIC_API_KEY!
    });

    const message = await client.messages.create({
      model: "claude-3-5-sonnet-20241022",
      max_tokens: 1000,
      messages: [{
        role: "user",
        content: `Analyze this text: ${args.text}`
      }]
    });

    return message.content[0].text;
  }
});
```

## ✅ Vérification

**Checklist de fin de chapitre** :

- [ ] Au moins **1 LLM configuré** ✅
  - [ ] Claude (recommandé) OU
  - [ ] GPT OU
  - [ ] Groq
- [ ] Clé API **ajoutée** à `.env.local` ✅
- [ ] Test d'inférence **réussi** ✅
- [ ] Compréhension des **coûts** et rate limits ✅

**Vérification `.env.local`** :

```bash
cat .env.local | grep -E '(ANTHROPIC|OPENAI|GROQ)'
```

**Doit afficher au moins une des clés** :

```
ANTHROPIC_API_KEY=sk-ant-xxxxx
# Ou
OPENAI_API_KEY=sk-proj-xxxxx
# Ou
GROQ_API_KEY=gsk_xxxxx
```

## 🐛 Troubleshooting

### `401 Unauthorized`

**Solution** :
- Vérifier la clé API (copier-coller depuis dashboard)
- Vérifier qu'il n'y a pas d'espace avant/après
- Redémarrer le serveur

### `429 Rate Limit Exceeded`

**Groq** :
- Vous dépassez 30 req/min
- Attendre 1 minute ou ralentir les requêtes

**Claude/GPT** :
- Vous dépassez votre tier limits
- Dashboard → Billing → Upgrade tier

### `Insufficient credits`

**Claude/GPT** :
- Crédits épuisés
- Dashboard → Billing → Add credits

## 📚 Ressources

- [Anthropic Documentation](https://docs.anthropic.com)
- [OpenAI API Reference](https://platform.openai.com/docs)
- [Groq Documentation](https://console.groq.com/docs)
- [Prompt Engineering Guide](https://www.promptingguide.ai)

## ➡️ Prochaine étape

Tous les services sont maintenant configurés ! Il est temps de **vérifier que tout fonctionne ensemble** avant de passer au déploiement.

**[Chapitre 7 : Vérification du setup complet →](07-verification.md)**

---

<div align="center">

**[← Chapitre précédent](05-firecrawl.md)** | **[Sommaire](README.md)** | **[Suivant →](07-verification.md)**

</div>

