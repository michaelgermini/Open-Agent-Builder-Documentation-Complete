# Chapitre 4 : Intégration de Clerk pour l'authentification

> Configurez Clerk pour gérer l'authentification, la gestion des utilisateurs et la sécurité.

## 🎯 Objectif

À la fin de ce chapitre, vous aurez :
- ✅ Compte **Clerk créé** (gratuit jusqu'à 10K utilisateurs)
- ✅ Application **créée et configurée**
- ✅ Clés API **ajoutées** à `.env.local`
- ✅ Clerk **intégré** avec Convex
- ✅ Authentification **fonctionnelle** (login/signup)

## ⏱️ Temps estimé : 10-15 minutes

## 📚 Qu'est-ce que Clerk ?

**Clerk** est une plateforme d'authentification complète qui offre :
- 🔐 **Auth UI** : Composants prêts à l'emploi (login, signup, profil)
- 🎨 **Customizable** : Design adaptable à votre marque
- 👥 **User management** : Dashboard pour gérer les utilisateurs
- 🔒 **Sécurité** : JWT, sessions, MFA, etc.
- 🔗 **Social logins** : Google, GitHub, Microsoft, etc.

**Pourquoi Clerk pour Open Agent Builder ?**

```
Alternative 1: Auth from scratch
- ❌ 2-3 semaines de développement
- ❌ Gestion sessions
- ❌ Sécurité à maintenir

Alternative 2: NextAuth.js
- ⚠️ Configuration complexe
- ⚠️ UI à construire soi-même

Clerk:
- ✅ Setup en 10 minutes
- ✅ UI prête à l'emploi
- ✅ Intégration Convex native
```

## 🆕 Créer un compte Clerk

### Étape 1 : Inscription

1. Visitez [clerk.com](https://clerk.com)
2. Cliquez sur **"Start building for free"**
3. **Inscrivez-vous** avec :
   - Email + mot de passe
   - Ou GitHub / Google

### Étape 2 : Créer une application

Une fois connecté au dashboard Clerk :

```
┌──────────────────────────────────────────┐
│  Welcome to Clerk                        │
│                                          │
│  Let's create your first application     │
│                                          │
│  Application name: [                  ]  │
│                                          │
│  [Create application]                    │
└──────────────────────────────────────────┘
```

**Remplissez** :
- **Application name** : `Open Agent Builder` (ou votre nom)
- **Application type** : Web application
- Cliquez **"Create application"**

### Étape 3 : Choisir les méthodes d'authentification

```
┌──────────────────────────────────────────┐
│  Choose sign-in methods                  │
│                                          │
│  ☑ Email                                 │
│  ☑ Password                              │
│  ☑ Google OAuth                          │
│  ☑ GitHub OAuth                          │
│  ☐ Microsoft                             │
│  ☐ Phone (SMS)                           │
│  ☐ Magic links                           │
│                                          │
│  [Continue]                              │
└──────────────────────────────────────────┘
```

**Recommandations** :
- ✅ **Email + Password** : Toujours activer (base)
- ✅ **Google** : 90% des utilisateurs l'utilisent
- ✅ **GitHub** : Pour les développeurs
- ⚠️ **Phone** : Coûteux (SMS payants)

**Cliquez "Continue"** une fois sélectionné.

## 🔑 Obtenir les clés API

### Dashboard Clerk → API Keys

Après création de l'application, vous êtes redirigé vers :

```
┌──────────────────────────────────────────┐
│  API Keys                                │
├──────────────────────────────────────────┤
│                                          │
│  Publishable key (public)                │
│  pk_test_xxxxxxxxxxxxxxxxxxxxx           │
│  [Copy]                                  │
│                                          │
│  Secret key (private)                    │
│  sk_test_xxxxxxxxxxxxxxxxxxxxx           │
│  [Copy]                                  │
│                                          │
└──────────────────────────────────────────┘
```

### Ajouter à `.env.local`

**Ouvrez `.env.local`** :

```bash
code .env.local
```

**Ajoutez les clés Clerk** :

```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_VOTRE_CLE_PUBLISHABLE
CLERK_SECRET_KEY=sk_test_VOTRE_CLE_SECRET
```

**⚠️ Important** :
- `NEXT_PUBLIC_*` = Visible côté client (navigateur)
- `CLERK_SECRET_KEY` = **SECRET**, jamais exposé au client

**Exemple complet de `.env.local` à ce stade** :

```env
# Convex
CONVEX_DEPLOYMENT=prod:open-agent-builder-123456
NEXT_PUBLIC_CONVEX_URL=https://amazing-turtle-456.convex.cloud

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_bXl0ZXN0a2V5MTIzNDU2Nzg5MA==
CLERK_SECRET_KEY=sk_test_c2VjcmV0a2V5MTIzNDU2Nzg5MDEy

# Firecrawl (à remplir plus tard)
FIRECRAWL_API_KEY=

# LLMs (à remplir plus tard)
ANTHROPIC_API_KEY=
OPENAI_API_KEY=
GROQ_API_KEY=

# App URL
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## 🔗 Configurer l'intégration Convex + Clerk

### Étape 1 : Ajouter l'issuer URL dans Convex

**Dans le dashboard Clerk** :
1. Allez dans **"JWT Templates"** (menu gauche)
2. Créez un nouveau template : **"Convex"**
3. Copiez l'**Issuer URL** (ressemble à `https://your-app.clerk.accounts.dev`)

**Dans le dashboard Convex** :
1. Ouvrez [dashboard.convex.dev](https://dashboard.convex.dev)
2. Sélectionnez votre projet **"open-agent-builder"**
3. Allez dans **"Settings"** → **"Environment Variables"**
4. Ajoutez une nouvelle variable :
   - **Name** : `CLERK_JWT_ISSUER_DOMAIN`
   - **Value** : Votre Issuer URL Clerk (ex: `https://open-agent-builder.clerk.accounts.dev`)
5. Cliquez **"Save"**

### Étape 2 : Vérifier l'intégration dans le code

**Fichier `convex/auth.config.ts`** :

```typescript
// Configuration de l'auth Convex avec Clerk
export default {
  providers: [
    {
      domain: process.env.CLERK_JWT_ISSUER_DOMAIN,
      applicationID: "convex",
    },
  ],
};
```

Ce fichier est déjà présent dans le projet et configuré pour Clerk.

## 🎨 Personnaliser Clerk UI

### Dashboard Clerk → Customization

**Accédez à** : Dashboard Clerk → **"Customization"**

### 1. Branding

```
Logo: [Upload your logo]
Colors:
  • Primary color: #3b82f6 (bleu)
  • Background: #ffffff (blanc)
```

### 2. URLs de redirection

**Dashboard Clerk** → **"Paths"**

```
Sign-in URL: /sign-in
Sign-up URL: /sign-up
After sign-in: /dashboard
After sign-up: /dashboard
```

Ces routes sont déjà configurées dans le projet Next.js.

### 3. Email templates (optionnel)

**Dashboard Clerk** → **"Emails"**

Personnalisez les emails :
- Vérification d'email
- Réinitialisation de mot de passe
- Invitations

## 🧪 Tester l'authentification

### Redémarrer le serveur

```bash
# Arrêter npm run dev (Ctrl+C)
# Relancer
npm run dev
```

**Ouvrez** [http://localhost:3000](http://localhost:3000)

### Scénario 1 : Signup (Créer un compte)

1. Cliquez sur **"Sign Up"** ou visitez [http://localhost:3000/sign-up](http://localhost:3000/sign-up)
2. **Remplissez le formulaire** :
   ```
   Email: votre@email.com
   Password: ********
   ```
3. **Cliquez "Continue"**
4. **Vérifiez votre email** et cliquez sur le lien de vérification
5. ✅ Vous êtes **redirigé vers `/dashboard`**

### Scénario 2 : Sign in (Se connecter)

1. Visitez [http://localhost:3000/sign-in](http://localhost:3000/sign-in)
2. **Entrez vos identifiants**
3. ✅ Connexion réussie → Dashboard

### Scénario 3 : Social login (Google/GitHub)

1. Sur la page Sign In/Up, cliquez sur **"Continue with Google"** ou **"GitHub"**
2. Autorisez l'application
3. ✅ Connexion instantanée

## 🔐 Protéger les routes

### Middleware Next.js

Le fichier `middleware.ts` à la racine du projet protège automatiquement les routes :

```typescript
import { authMiddleware } from "@clerk/nextjs";

export default authMiddleware({
  // Routes publiques (accessibles sans auth)
  publicRoutes: [
    "/",
    "/sign-in",
    "/sign-up",
    "/api/public/(.*)",
  ],
  
  // Routes ignorées
  ignoredRoutes: [
    "/api/webhooks/(.*)",
  ],
});

export const config = {
  matcher: ["/((?!.+\\.[\\w]+$|_next).*)", "/", "/(api|trpc)(.*)"],
};
```

**Ce qui se passe** :
- Routes publiques (`/`, `/sign-in`, etc.) → Accessibles sans auth
- Toutes les autres routes (`/dashboard`, etc.) → Redirection vers `/sign-in` si non authentifié

## 👤 Utiliser les données utilisateur

### Dans un composant React

```typescript
import { useUser } from "@clerk/nextjs";

function UserProfile() {
  const { user, isLoaded, isSignedIn } = useUser();

  if (!isLoaded) return <div>Loading...</div>;
  if (!isSignedIn) return <div>Not signed in</div>;

  return (
    <div>
      <h1>Welcome, {user.firstName}!</h1>
      <p>Email: {user.primaryEmailAddress?.emailAddress}</p>
      <img src={user.imageUrl} alt="Avatar" />
    </div>
  );
}
```

### Dans une API route

```typescript
import { auth } from "@clerk/nextjs";

export async function GET() {
  const { userId } = auth();

  if (!userId) {
    return new Response("Unauthorized", { status: 401 });
  }

  // Utilisateur authentifié
  return new Response(`Hello ${userId}`);
}
```

### Dans Convex (backend)

```typescript
import { query } from "./_generated/server";

export const myQuery = query({
  handler: async (ctx) => {
    const identity = await ctx.auth.getUserIdentity();
    
    if (!identity) {
      throw new Error("Not authenticated");
    }

    // identity.subject = Clerk user ID
    const userId = identity.subject;
    
    // Query basée sur l'utilisateur
    return await ctx.db
      .query("workflows")
      .filter((q) => q.eq(q.field("userId"), userId))
      .collect();
  },
});
```

## 🎛️ User Management Dashboard

### Dashboard Clerk → Users

**Accédez à** : Dashboard Clerk → **"Users"**

Vous pouvez :
- 👀 **Voir tous les utilisateurs**
- ✏️ **Éditer les profils**
- 🚫 **Bannir des utilisateurs**
- 📧 **Envoyer des emails**
- 📊 **Voir l'activité**

**Exemple** :

```
┌────────────────────────────────────────────┐
│  Users (1)                                 │
├────────────────────────────────────────────┤
│  • john@example.com                        │
│    Joined: Jan 21, 2025                    │
│    Last sign-in: 2 minutes ago             │
│    [View] [Ban]                            │
└────────────────────────────────────────────┘
```

## 🔔 Webhooks (optionnel avancé)

Les webhooks permettent de synchroniser les événements Clerk avec votre backend.

**Événements disponibles** :
- `user.created`
- `user.updated`
- `user.deleted`
- `session.created`
- `session.ended`

**Configuration** :

1. **Dashboard Clerk** → **"Webhooks"** → **"Add Endpoint"**
2. **URL** : `https://your-domain.com/api/webhooks/clerk`
3. **Événements** : Sélectionner ceux qui vous intéressent
4. **Signing Secret** : Copier et stocker en sécurité

**Exemple de webhook handler** :

```typescript
// app/api/webhooks/clerk/route.ts
import { Webhook } from 'svix';

export async function POST(req: Request) {
  const payload = await req.text();
  const headers = Object.fromEntries(req.headers);

  const wh = new Webhook(process.env.CLERK_WEBHOOK_SECRET!);
  const evt = wh.verify(payload, headers);

  if (evt.type === 'user.created') {
    // Faire quelque chose avec le nouvel utilisateur
    console.log('New user:', evt.data);
  }

  return new Response('', { status: 200 });
}
```

## ✅ Vérification

**Checklist de fin de chapitre** :

- [ ] Compte Clerk **créé** ✅
- [ ] Application Clerk **configurée** ✅
- [ ] Clés API **ajoutées** à `.env.local` ✅
- [ ] `CLERK_JWT_ISSUER_DOMAIN` **ajouté dans Convex** ✅
- [ ] **Sign up fonctionne** ✅
- [ ] **Sign in fonctionne** ✅
- [ ] **Social logins** (Google/GitHub) fonctionnent ✅
- [ ] Routes **protégées** automatiquement ✅
- [ ] Dashboard utilisateurs **accessible** ✅

**Test final** :

1. Visitez [http://localhost:3000/dashboard](http://localhost:3000/dashboard) **sans être connecté**
   - ✅ Devrait rediriger vers `/sign-in`

2. **Connectez-vous**
   - ✅ Devrait rediriger vers `/dashboard`

3. **Dashboard Clerk** → Users
   - ✅ Devrait afficher votre utilisateur

## 🐛 Troubleshooting

### Clerk widget ne s'affiche pas

**Solution** :
```bash
# Vérifier que les clés sont bien dans .env.local
cat .env.local | grep CLERK

# Redémarrer le serveur
npm run dev
```

### Redirect loop (boucle infinie)

**Solution** :
- Vérifier `middleware.ts` → `publicRoutes` inclut `/sign-in` et `/sign-up`
- Vérifier dans Clerk Dashboard → Paths → URLs de redirection

### JWT validation failed

**Solution** :
```bash
# Vérifier que CLERK_JWT_ISSUER_DOMAIN est dans Convex
# Dashboard Convex → Settings → Environment Variables

# Redéployer Convex
convex deploy
```

### Social login ne fonctionne pas

**Solution** :
- Dashboard Clerk → Social Connections
- Vérifier que Google/GitHub sont **activés**
- Pour production : Configurer les OAuth apps (Google Cloud Console, GitHub Apps)

## 🎓 Concepts avancés

### Organizations (équipes)

Clerk supporte les **organizations** pour gérer des équipes d'utilisateurs :

```typescript
import { useOrganization } from "@clerk/nextjs";

function TeamDashboard() {
  const { organization } = useOrganization();
  
  return <div>Team: {organization?.name}</div>;
}
```

### Multi-factor Authentication (MFA)

Activer 2FA dans Dashboard Clerk → **"User & Authentication"** → **"Multi-factor"**

### Session management

```typescript
import { useSession } from "@clerk/nextjs";

function SessionInfo() {
  const { session } = useSession();
  
  return <div>Session expires: {session?.expireAt}</div>;
}
```

## 📚 Ressources

- [Clerk Documentation](https://clerk.com/docs)
- [Clerk + Next.js Guide](https://clerk.com/docs/nextjs)
- [Clerk + Convex Integration](https://docs.convex.dev/auth/clerk)
- [Clerk Components](https://clerk.com/docs/components/overview)

## ➡️ Prochaine étape

L'authentification est maintenant opérationnelle ! Passons à la configuration de **Firecrawl** pour activer les capacités de scraping web.

**[Chapitre 5 : Configuration de Firecrawl et des clés API →](05-firecrawl.md)**

---

<div align="center">

**[← Chapitre précédent](03-convex.md)** | **[Sommaire](README.md)** | **[Suivant →](05-firecrawl.md)**

</div>

