# Sécurité et bonnes pratiques

> Guide complet pour sécuriser Open Agent Builder en production.

## 🔐 Sécurité des clés API

### ⚠️ Règles d'or

1. **JAMAIS** commiter de clés dans Git
2. **JAMAIS** exposer de clés côté client
3. **TOUJOURS** utiliser `.env.local` (git ignored)
4. **TOUJOURS** utiliser Convex Environment Variables en production
5. **ROTATION** régulière des clés (tous les 90 jours)

### Variables d'environnement

**❌ MAUVAIS** :
```typescript
// Ne JAMAIS faire ça !
const apiKey = "sk-ant-123456..."; // Hardcodé
```

**✅ BON** :
```typescript
const apiKey = process.env.ANTHROPIC_API_KEY!; // Variable d'env
```

### Client vs Server

**Côté client** (navigateur) :
```typescript
// NEXT_PUBLIC_* = Visible dans le navigateur
const convexUrl = process.env.NEXT_PUBLIC_CONVEX_URL; // ✅ OK
```

**Côté serveur** (Convex/API routes) :
```typescript
// PAS de NEXT_PUBLIC_* = Secret
const apiKey = process.env.FIRECRAWL_API_KEY; // ✅ Secret
```

### Vérifier `.gitignore`

```gitignore
# .gitignore (IMPORTANT !)
.env.local
.env*.local
.env
credentials.txt
secrets/
```

### Rotation des clés

**Quand** :
- Tous les 90 jours (automatique)
- Si clé compromise
- Si employé quitte l'entreprise
- Après incident de sécurité

**Comment** :
1. Dashboard du provider → Générer nouvelle clé
2. Mettre à jour `.env.local` (dev)
3. Mettre à jour Convex/Vercel Environment Variables (prod)
4. Tester
5. Révoquer ancienne clé

## 🔒 Authentification et autorisations

### Middleware de protection

```typescript
// middleware.ts
import { authMiddleware } from "@clerk/nextjs";

export default authMiddleware({
  // Routes publiques
  publicRoutes: ["/", "/sign-in", "/sign-up", "/api/public/(.*)"],
  
  // Toutes les autres routes sont protégées
});
```

### Vérifier l'auth dans Convex

```typescript
// convex/workflows.ts
export const create = mutation({
  handler: async (ctx, args) => {
    // ✅ TOUJOURS vérifier l'identité
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      throw new Error("Not authenticated");
    }
    
    const userId = identity.subject;
    
    // Créer workflow AVEC userId
    const id = await ctx.db.insert("workflows", {
      ...args,
      userId, // Lier à l'utilisateur
    });
    
    return id;
  },
});
```

### Isolation des données par utilisateur

```typescript
// ✅ BON: Filtrer par userId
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

// ❌ MAUVAIS: Retourner TOUS les workflows
export const list = query({
  handler: async (ctx) => {
    return await ctx.db.query("workflows").collect(); // DANGER !
  },
});
```

## 🛡️ Validation des inputs

### Avec Zod

```typescript
import { z } from "zod";

const workflowSchema = z.object({
  name: z.string().min(1).max(100),
  description: z.string().max(500).optional(),
  nodes: z.array(z.any()).max(50), // Max 50 nodes
  edges: z.array(z.any()).max(100),
});

export const create = mutation({
  handler: async (ctx, args) => {
    // Validation AVANT toute logique
    const validated = workflowSchema.parse(args);
    
    // ... suite
  },
});
```

### Sanitization

```typescript
function sanitizeInput(input: string): string {
  return input
    .replace(/[<>]/g, '') // XSS prevention
    .replace(/javascript:/gi, '')
    .replace(/on\w+=/gi, '')
    .trim()
    .slice(0, 1000); // Limit length
}

const safeName = sanitizeInput(userInput);
```

## 🚫 Rate limiting

### Côté Convex

```typescript
// convex/rateLimit.ts
const rateLimits = new Map<string, number[]>();

export function checkRateLimit(userId: string, limit = 10, window = 60000) {
  const now = Date.now();
  const userRequests = rateLimits.get(userId) || [];
  
  // Filtrer requêtes dans la fenêtre
  const recentRequests = userRequests.filter(time => now - time < window);
  
  if (recentRequests.length >= limit) {
    throw new Error("Rate limit exceeded");
  }
  
  recentRequests.push(now);
  rateLimits.set(userId, recentRequests);
}

// Usage
export const execute = mutation({
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error("Not authenticated");
    
    checkRateLimit(identity.subject, 10, 60000); // 10 req/min
    
    // ... logique
  },
});
```

### Côté API routes

```typescript
// app/api/workflows/route.ts
import { rateLimit } from '@/lib/rate-limit';

export async function POST(req: Request) {
  const ip = req.headers.get('x-forwarded-for') || 'unknown';
  
  const { success } = await rateLimit.check(ip, 10, 60); // 10 req/min
  
  if (!success) {
    return new Response('Rate limit exceeded', { status: 429 });
  }
  
  // ... logique
}
```

## 🔍 Logging et monitoring

### Logs sécurisés

```typescript
// ❌ NE PAS logger de données sensibles
console.log('User password:', password); // DANGER !
console.log('API Key:', apiKey); // DANGER !

// ✅ Logger uniquement données non-sensibles
console.log('User login:', { userId: user.id, timestamp: Date.now() });
console.log('API call:', { endpoint: '/api/workflows', status: 200 });
```

### Sentry pour error tracking (optionnel)

```typescript
import * as Sentry from "@sentry/nextjs";

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  
  beforeSend(event, hint) {
    // Ne PAS envoyer de données sensibles
    if (event.request?.headers) {
      delete event.request.headers['authorization'];
      delete event.request.headers['cookie'];
    }
    return event;
  },
});
```

## 🌐 Sécurité réseau

### CORS configuration

```typescript
// next.config.mjs
const nextConfig = {
  async headers() {
    return [
      {
        source: '/api/:path*',
        headers: [
          { key: 'Access-Control-Allow-Origin', value: 'https://your-domain.com' },
          { key: 'Access-Control-Allow-Methods', value: 'GET,POST,PUT,DELETE' },
          { key: 'Access-Control-Allow-Headers', value: 'Content-Type, Authorization' },
        ],
      },
    ];
  },
};
```

### CSP (Content Security Policy)

```typescript
// middleware.ts
export function middleware(request: NextRequest) {
  const response = NextResponse.next();
  
  response.headers.set('Content-Security-Policy', `
    default-src 'self';
    script-src 'self' 'unsafe-inline' 'unsafe-eval' https://clerk.com;
    style-src 'self' 'unsafe-inline';
    img-src 'self' data: https:;
    connect-src 'self' https://*.convex.cloud https://clerk.com;
  `);
  
  return response;
}
```

## 🔐 Hashing et encryption

### Hash des API keys utilisateur

```typescript
import { createHash } from 'crypto';

export function hashApiKey(key: string): string {
  return createHash('sha256').update(key).digest('hex');
}

// Stockage
const hashedKey = hashApiKey(userApiKey);
await ctx.db.insert("apiKeys", {
  userId,
  keyHash: hashedKey, // Stocké hashé
  createdAt: Date.now(),
});

// Vérification
const inputHash = hashApiKey(inputKey);
const storedKey = await ctx.db.query("apiKeys")
  .filter((q) => q.eq(q.field("keyHash"), inputHash))
  .first();
```

## 🚨 Security headers

```typescript
// next.config.mjs
const securityHeaders = [
  {
    key: 'X-DNS-Prefetch-Control',
    value: 'on'
  },
  {
    key: 'Strict-Transport-Security',
    value: 'max-age=63072000; includeSubDomains; preload'
  },
  {
    key: 'X-Frame-Options',
    value: 'SAMEORIGIN'
  },
  {
    key: 'X-Content-Type-Options',
    value: 'nosniff'
  },
  {
    key: 'X-XSS-Protection',
    value: '1; mode=block'
  },
  {
    key: 'Referrer-Policy',
    value: 'strict-origin-when-cross-origin'
  },
];

const nextConfig = {
  async headers() {
    return [
      {
        source: '/:path*',
        headers: securityHeaders,
      },
    ];
  },
};
```

## 📋 Checklist de sécurité

### Avant déploiement

- [ ] Toutes les clés API dans variables d'environnement ✅
- [ ] `.env.local` dans `.gitignore` ✅
- [ ] Auth vérifiée dans toutes les mutations Convex ✅
- [ ] Validation Zod sur tous les inputs ✅
- [ ] Rate limiting implémenté ✅
- [ ] CORS configuré correctement ✅
- [ ] Security headers ajoutés ✅
- [ ] Logs ne contiennent pas de données sensibles ✅
- [ ] HTTPS activé (automatique avec Vercel) ✅

### Maintenance continue

- [ ] Rotation des clés tous les 90 jours ✅
- [ ] Monitoring des erreurs (Sentry/équivalent) ✅
- [ ] Review régulier des logs d'accès ✅
- [ ] Mise à jour des dépendances (`npm audit`) ✅
- [ ] Backup régulier de la base Convex ✅

## 🔗 Ressources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Next.js Security](https://nextjs.org/docs/app/building-your-application/configuring/security)
- [Convex Security Best Practices](https://docs.convex.dev/production/security)

---

<div align="center">

**[← Retour aux annexes](README.md)**

**La sécurité est un processus continu, pas un état final.**

</div>

