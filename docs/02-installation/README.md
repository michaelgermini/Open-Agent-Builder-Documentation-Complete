# Partie 2 : Installation et mise en place

> Guide complet pour installer, configurer et lancer Open Agent Builder de zéro à production.

## 📋 Dans cette partie

1. [Prérequis système et environnement Node.js](01-prerequis.md)
2. [Cloner et lancer le projet Open Agent Builder](02-cloner-projet.md)
3. [Configuration du projet Convex](03-convex.md)
4. [Intégration de Clerk pour l'authentification](04-clerk.md)
5. [Configuration de Firecrawl et des clés API](05-firecrawl.md)
6. [Configuration des LLMs (Claude, GPT-5, Groq)](06-llms.md)
7. [Vérification du setup complet](07-verification.md)
8. [Déploiement local et sur Vercel](08-deploiement.md)

## 🎯 Objectifs d'apprentissage

À la fin de cette partie, vous aurez :

- ✅ Un environnement de développement **fonctionnel** avec Node.js et npm
- ✅ Open Agent Builder **cloné et lancé** en local
- ✅ **Convex configuré** pour le backend temps réel
- ✅ **Clerk intégré** pour l'authentification utilisateur
- ✅ **Clés API** configurées (Firecrawl, Claude, GPT, Groq)
- ✅ Premier workflow **testé et opérationnel**
- ✅ Application **déployée** sur Vercel (optionnel)

## ⏱️ Temps estimé

**45-60 minutes** pour l'installation complète (première fois)

| Étape | Temps |
|-------|-------|
| Prérequis + Node.js | 5-10 min |
| Clone + npm install | 5 min |
| Configuration Convex | 10 min |
| Configuration Clerk | 10 min |
| Clés API (Firecrawl, LLMs) | 10 min |
| Vérification + Tests | 10 min |
| Déploiement Vercel | 10-15 min |

## 🛠️ Vue d'ensemble de l'architecture à installer

```
┌─────────────────────────────────────────────────┐
│         Votre machine (développement)           │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌─────────────────────────────────────────┐   │
│  │  Open Agent Builder (Frontend)          │   │
│  │  • Next.js 16                           │   │
│  │  • React 19                             │   │
│  │  • React Flow                           │   │
│  │  Port: 3000                             │   │
│  └────────────────┬────────────────────────┘   │
│                   │                             │
└───────────────────┼─────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────┐
│            Services Cloud (externes)            │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌──────────────┐  ┌──────────────┐            │
│  │   Convex     │  │    Clerk     │            │
│  │  (Backend)   │  │   (Auth)     │            │
│  └──────────────┘  └──────────────┘            │
│                                                 │
│  ┌──────────────┐  ┌──────────────┐            │
│  │  Firecrawl   │  │  LLMs APIs   │            │
│  │  (Scraping)  │  │ Claude/GPT   │            │
│  └──────────────┘  └──────────────┘            │
└─────────────────────────────────────────────────┘
```

## 🚦 Workflow d'installation

```
1. Prérequis ✓
   ↓
2. Clone projet ✓
   ↓
3. Install dépendances (npm install) ✓
   ↓
4. Configuration Convex ✓
   ↓
5. Configuration Clerk ✓
   ↓
6. Clés API (Firecrawl, LLMs) ✓
   ↓
7. Variables d'environnement (.env.local) ✓
   ↓
8. npm run dev ✓
   ↓
9. Vérification workflow test ✓
   ↓
10. (Optionnel) Déploiement Vercel ✓
```

## 📋 Checklist avant de commencer

Avant de démarrer l'installation, assurez-vous d'avoir :

- [ ] **Ordinateur** : Windows, macOS ou Linux
- [ ] **Connexion internet** stable
- [ ] **Éditeur de code** : VS Code recommandé
- [ ] **Terminal** : PowerShell, Terminal, ou équivalent
- [ ] **Compte GitHub** (pour cloner le repo)
- [ ] **Carte bancaire** (pour Firecrawl/LLMs - plans gratuits disponibles)

## 🎓 Niveau de difficulté

| Profil | Difficulté | Recommandation |
|--------|------------|----------------|
| **Développeur expérimenté** | ⭐⭐ | Suivez le guide, 30-45 min |
| **Débutant en développement** | ⭐⭐⭐ | Prenez votre temps, 60-90 min |
| **Non-technique** | ⭐⭐⭐⭐ | Demandez de l'aide si bloqué |

**Note** : Ce guide est conçu pour être suivi **étape par étape sans ambiguïté**. Si vous êtes bloqué, consultez [Troubleshooting](../annexes/06-troubleshooting.md).

## 🔑 Comptes et services requis

Vous devrez créer des comptes gratuits sur :

### Obligatoires

| Service | Gratuit ? | Utilisation |
|---------|-----------|-------------|
| **Convex** | ✅ Oui (tier free généreux) | Backend + Database |
| **Clerk** | ✅ Oui (10K users gratuits) | Authentification |

### Optionnels (mais recommandés)

| Service | Gratuit ? | Utilisation |
|---------|-----------|-------------|
| **Firecrawl** | ⚠️ 500 crédits/mois gratuits | Web scraping |
| **Anthropic (Claude)** | ⚠️ 5$ de crédits offerts | LLM pour agents IA |
| **OpenAI (GPT)** | ❌ Payant | LLM alternatif |
| **Groq** | ✅ Oui (rate limits) | LLM ultra-rapide |
| **Vercel** | ✅ Oui (hobby plan) | Déploiement production |

## 💡 Conseils pour une installation réussie

### 1. Suivez l'ordre

Les étapes sont **ordonnées logiquement**. Ne sautez pas d'étapes sauf si explicitement indiqué comme optionnel.

### 2. Vérifiez chaque étape

Chaque chapitre se termine par une **section de vérification**. Confirmez que tout fonctionne avant de passer à l'étape suivante.

### 3. Gardez vos clés organisées

Créez un fichier local (NON commité) pour stocker vos clés :

```
credentials.txt (ajouté au .gitignore)
────────────────────────────────────
Convex Deploy Key: xxxxx
Clerk Publishable Key: pk_xxxxx
Clerk Secret Key: sk_xxxxx
Firecrawl API Key: fc_xxxxx
Anthropic API Key: sk-ant-xxxxx
OpenAI API Key: sk-xxxxx
Groq API Key: gsk_xxxxx
```

### 4. Environnement propre

Si vous avez des conflits de ports (3000, 3001), tuez les processus avant de lancer :

```bash
# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# macOS/Linux
lsof -ti:3000 | xargs kill -9
```

## 🐛 En cas de problème

### Support disponible

1. **Documentation** : [Annexe - Troubleshooting](../annexes/06-troubleshooting.md)
2. **Issues GitHub** : Ouvrez une issue avec détails
3. **Discord communautaire** : Aide en temps réel
4. **Stack Overflow** : Tag `open-agent-builder`

### Erreurs communes

| Erreur | Solution rapide |
|--------|-----------------|
| `npm command not found` | Installer Node.js (Chapitre 1) |
| `Port 3000 already in use` | Tuer processus ou changer port |
| `Convex auth failed` | Vérifier `CONVEX_DEPLOY_KEY` |
| `Clerk keys invalid` | Copier-coller depuis dashboard Clerk |
| `Firecrawl 401 Unauthorized` | Vérifier API key et crédits |

## ➡️ Prêt à commencer ?

Assurez-vous d'avoir :
- ✅ 60 minutes devant vous
- ✅ Terminal et éditeur de code ouverts
- ✅ Connexion internet stable

**[Commencer par le Chapitre 1 : Prérequis système →](01-prerequis.md)**

---

<div align="center">

**[← Partie 1](../01-introduction/README.md)** | **[Accueil](../../README.md)** | **[Chapitre 1 →](01-prerequis.md)**

</div>

