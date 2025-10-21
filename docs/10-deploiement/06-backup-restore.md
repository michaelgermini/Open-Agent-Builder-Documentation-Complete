# Chapitre 6 : Backup et restauration

> Sécurisez vos données avec des backups réguliers.

## 💾 Convex Backups

### Automatic Backups

Convex fait des backups automatiques :
- **Hourly** pour 24h
- **Daily** pour 30 jours
- **Monthly** pour 1 an

### Manual Backup

```bash
# Export data
npx convex export --path ./backup.zip

# Import data
npx convex import --path ./backup.zip
```

## 📦 Export Workflows

```typescript
// convex/admin/export.ts
export const exportAllWorkflows = query({
  handler: async (ctx) => {
    const workflows = await ctx.db.query('workflows').collect();
    return JSON.stringify(workflows, null, 2);
  }
});

// Usage
const data = await convex.query(api.admin.exportAllWorkflows);
fs.writeFileSync('workflows-backup.json', data);
```

## 🔄 Disaster Recovery

### Restore from backup

```bash
# 1. Create new Convex project
npx convex init

# 2. Import backup
npx convex import --path ./backup.zip

# 3. Update environment variables
# Update CONVEX_DEPLOYMENT in Vercel
```

## 🔑 Points clés

1. ✅ **Automatic backups** par Convex
2. ✅ **Manual exports** possibles
3. ✅ **Disaster recovery** plan
4. ✅ **Point-in-time** restore

## ➡️ Prochaine étape

**[Chapitre 7 : Scaling et limites →](07-scaling.md)**

---

<div align="center">

**[← Chapitre précédent](05-performance.md)** | **[Sommaire](README.md)** | **[Suivant →](07-scaling.md)**

</div>

