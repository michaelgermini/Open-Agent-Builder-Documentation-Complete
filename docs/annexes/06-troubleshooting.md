# Guide de dépannage (Troubleshooting)

> Solutions aux problèmes courants et méthodes de debugging.

## 🚨 Problèmes d'installation

### `npm install` échoue

**Symptômes** :
```
npm ERR! ERESOLVE unable to resolve dependency tree
```

**Solutions** :
```bash
# Solution 1: Force install
npm install --legacy-peer-deps

# Solution 2: Clean install
rm -rf node_modules package-lock.json
npm install

# Solution 3: Vérifier Node.js version
node --version  # Doit être >= 18.0
```

### `convex dev` ne fonctionne pas

**Symptômes** :
```
Error: Not authenticated
```

**Solutions** :
```bash
# Se reconnecter
convex logout
convex login

# Vérifier le projet
convex projects list

# Réinitialiser
rm -rf .convex
convex dev --once
```

## 🔐 Problèmes d'authentification

### Boucle infinie de redirection

**Symptômes** : `/sign-in` → `/dashboard` → `/sign-in` en boucle

**Solutions** :
1. Vérifier `middleware.ts` :
```typescript
export default authMiddleware({
  publicRoutes: ["/", "/sign-in", "/sign-up"], // Ajouter si manquant
});
```

2. Vérifier les clés Clerk dans `.env.local`
3. Vider le cache navigateur
4. Vérifier Dashboard Clerk → Paths

### JWT validation failed

**Symptômes** :
```
Error: JWT verification failed
```

**Solutions** :
1. **Convex Dashboard** → Settings → Environment Variables
2. Vérifier `CLERK_JWT_ISSUER_DOMAIN`
3. Redéployer Convex: `convex deploy`
4. Utiliser clés **production** en prod (pas `pk_test_*`)

## 🌐 Problèmes de déploiement Vercel

### Build failed

**Symptômes** :
```
Module not found: Can't resolve '@/components/...'
```

**Solutions** :
```bash
# Tester le build localement
npm run build

# Vérifier tsconfig.json paths
# Vérifier imports relatifs vs aliases
```

### Environment variables non accessibles

**Symptômes** : Variables undefined en production

**Solutions** :
1. **Vercel Dashboard** → Settings → Environment Variables
2. Vérifier que `NEXT_PUBLIC_*` est utilisé pour variables côté client
3. Redéployer après ajout de variables
4. Variables côté serveur : pas de `NEXT_PUBLIC_*`

## 🔥 Problèmes Firecrawl

### `401 Unauthorized`

**Solutions** :
- Vérifier `FIRECRAWL_API_KEY` dans `.env.local`
- Copier-coller depuis dashboard (pas d'espace)
- Vérifier crédits restants
- Régénérer la clé si compromise

### `429 Too Many Requests`

**Solutions** :
- Attendre reset mensuel (plan gratuit: 500/mois)
- Upgrade vers plan payant
- Implémenter rate limiting côté client
- Caching des résultats

### Timeout ou scraping échoue

**Solutions** :
```typescript
await firecrawl.scrapeUrl(url, {
  timeout: 30000,        // Augmenter timeout
  waitFor: 5000,         // Attendre JS
  onlyMainContent: true, // Moins de contenu
});
```

## 🤖 Problèmes LLM

### Claude/GPT: `401 Unauthorized`

**Solutions** :
- Vérifier clé API valide
- Vérifier crédits/billing
- Régénérer la clé
- Vérifier limitations de compte

### Response trop lente

**Solutions** :
- Utiliser Groq (ultra-rapide)
- Réduire `max_tokens`
- Utiliser modèles plus petits (Claude Haiku, GPT-4o-mini)
- Implémenter streaming

### Token limit exceeded

**Solutions** :
```typescript
// Tronquer le contenu
const truncated = content.slice(0, 100000); // ~25K tokens

// Résumer d'abord avec un modèle rapide
const summary = await groq.summarize(longContent);
const analysis = await claude.analyze(summary);
```

## 📊 Problèmes de performance

### Workflow lent à s'exécuter

**Diagnostics** :
```typescript
// Ajouter des logs de timing
console.time('Node: Scrape');
await firecrawl.scrapeUrl(url);
console.timeEnd('Node: Scrape');
```

**Solutions** :
- Paralléliser les nodes indépendants
- Caching des résultats intermédiaires
- Utiliser Groq pour inférence rapide
- Réduire `waitFor` dans Firecrawl

### UI freeze / lag

**Solutions** :
```typescript
// Utiliser React.memo
const WorkflowCanvas = React.memo(function WorkflowCanvas({ ... }) {
  // ...
});

// Lazy loading
const HeavyComponent = dynamic(() => import('./HeavyComponent'), {
  loading: () => <Skeleton />,
});

// Debounce inputs
const debouncedValue = useDebounce(value, 300);
```

## 🗄️ Problèmes Convex

### Données ne se mettent pas à jour

**Symptômes** : `useQuery` ne reactive pas

**Solutions** :
```typescript
// Vérifier que c'est bien un Query (pas Action)
const data = useQuery(api.workflows.list); // ✅ Query
// const data = useAction(api.workflows.list); // ❌ Action

// Forcer le refresh
const { refetch } = useQuery(api.workflows.list);
await refetch();
```

### Function timeout

**Symptômes** :
```
Error: Function execution exceeded timeout
```

**Solutions** :
- Déplacer logique longue dans une Action
- Optimiser queries database
- Paginer les résultats
- Background job pour tâches longues

## 🎨 Problèmes UI / React Flow

### Nodes ne s'affichent pas

**Solutions** :
```typescript
// Vérifier nodeTypes
const nodeTypes = {
  start: StartNode,
  agent: AgentNode,
  // Tous les types doivent être définis
};

// Vérifier data format
const nodes = [{
  id: '1',
  type: 'start',
  position: { x: 0, y: 0 },
  data: { label: 'Start' }, // data requis
}];
```

### Connections ne fonctionnent pas

**Solutions** :
```typescript
// Vérifier handles
<Handle
  type="source"
  position={Position.Right}
  id="output"
/>

// Vérifier edge validation
const isValidConnection = (connection) => {
  // Logique de validation
  return true;
};
```

## 🔍 Debugging

### Logs Convex

```bash
# Terminal
convex logs --tail

# Dashboard
https://dashboard.convex.dev → Logs
```

### Logs frontend

```typescript
// Console browser
console.log('Debug:', data);

// React DevTools
// Installer extension Chrome/Firefox
```

### Network inspection

```
F12 → Network tab
→ Vérifier requêtes API
→ Status codes
→ Payloads
```

## 📞 Obtenir de l'aide

### Avant de demander de l'aide

1. ✅ Lire cette page de troubleshooting
2. ✅ Vérifier les logs (Convex + Browser)
3. ✅ Reproduire le problème de manière isolée
4. ✅ Noter les messages d'erreur exacts

### Où demander de l'aide

- **GitHub Issues** : [github.com/mendableai/open-agent-builder/issues](https://github.com/mendableai/open-agent-builder/issues)
- **Discord** : [discord.gg/open-agent-builder](https://discord.gg/open-agent-builder)
- **Stack Overflow** : Tag `open-agent-builder`

### Format de demande d'aide

```
**Problème** : Description courte

**Étapes pour reproduire** :
1. ...
2. ...
3. ...

**Comportement attendu** : ...

**Comportement actuel** : ...

**Environnement** :
- OS: Windows 10 / macOS 14 / Ubuntu 22.04
- Node.js: v20.11.0
- Browser: Chrome 120

**Logs** :
```
[paste error logs here]
```

**Screenshots** : [si pertinent]
```

## 🛠️ Commandes de diagnostic

```bash
# Versions
node --version
npm --version
convex --version

# Status
convex status
convex projects list

# Logs
convex logs --tail

# Clean
rm -rf node_modules .next .convex
npm install

# Rebuild
npm run build
```

---

<div align="center">

**[← Retour aux annexes](README.md)**

Si votre problème n'est pas résolu, ouvrez une **[issue GitHub](https://github.com/mendableai/open-agent-builder/issues)** avec détails.

</div>

