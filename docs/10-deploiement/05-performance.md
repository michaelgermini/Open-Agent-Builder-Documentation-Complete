# Chapitre 5 : Performance et optimisation

> Optimisez les performances de votre application.

## ⚡ Next.js Optimizations

### 1. Image Optimization

```typescript
import Image from 'next/image';

<Image
  src="/logo.png"
  alt="Logo"
  width={200}
  height={50}
  priority  // For above-the-fold images
/>
```

### 2. Code Splitting

```typescript
import dynamic from 'next/dynamic';

const WorkflowEditor = dynamic(
  () => import('@/components/workflow-editor'),
  { loading: () => <p>Loading...</p> }
);
```

### 3. Route Caching

```typescript
export const revalidate = 3600; // 1 hour

export default async function Page() {
  // Static for 1 hour
}
```

## 🚀 Convex Optimizations

### 1. Indexes

```typescript
export const workflows = defineTable({...})
  .index('by_user', ['userId'])
  .index('by_created', ['createdAt']);
```

### 2. Query Optimization

```typescript
// ❌ Bad: Load all then filter
const all = await ctx.db.query('workflows').collect();
const filtered = all.filter(w => w.userId === userId);

// ✅ Good: Filter with index
const filtered = await ctx.db
  .query('workflows')
  .withIndex('by_user', q => q.eq('userId', userId))
  .collect();
```

## 🔑 Points clés

1. ✅ **Image optimization** automatique
2. ✅ **Code splitting** pour bundle size
3. ✅ **Indexes** pour queries rapides
4. ✅ **Caching** agressif

## ➡️ Prochaine étape

**[Chapitre 6 : Backup et restauration →](06-backup-restore.md)**

---

<div align="center">

**[← Chapitre précédent](04-monitoring-logs.md)** | **[Sommaire](README.md)** | **[Suivant →](06-backup-restore.md)**

</div>

