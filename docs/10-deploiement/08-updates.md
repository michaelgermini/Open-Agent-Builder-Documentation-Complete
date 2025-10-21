# Chapitre 8 : Mise à jour et maintenance

> Maintenez votre application à jour.

## 🔄 Mises à jour des dépendances

### Check outdated

```bash
npm outdated
```

### Update

```bash
# Safe: patch versions only
npm update

# Major versions (use with caution)
npm install next@latest
npm install react@latest
npm install convex@latest
```

## 🧪 Testing avant déploiement

```bash
# 1. Tests
npm test

# 2. Build local
npm run build

# 3. Preview
npm start

# 4. Deploy to preview
git push origin feature-branch
# → Vercel creates preview deployment
```

## 📝 Changelog

Documentez les changements :

```markdown
# CHANGELOG.md

## [1.2.0] - 2024-01-15

### Added
- New Transform node type
- Bulk workflow import

### Fixed
- Edge validation bug
- Performance issue with large workflows

### Changed
- Updated Claude to 3.5 Sonnet
```

## 🔧 Maintenance Window

Pour updates majeures :

1. **Annoncer** : Prévenir les utilisateurs 24h avant
2. **Backup** : Export complet
3. **Deploy** : Mise à jour en staging
4. **Test** : Validation complète
5. **Production** : Déploiement
6. **Monitor** : Surveillance 24h

## 🔑 Points clés

1. ✅ **Updates régulières** pour sécurité
2. ✅ **Testing** avant production
3. ✅ **Preview** deployments
4. ✅ **Rollback** si nécessaire

## ➡️ Prochaine étape

**[Chapitre 9 : Troubleshooting production →](09-troubleshooting.md)**

---

<div align="center">

**[← Chapitre précédent](07-scaling.md)** | **[Sommaire](README.md)** | **[Suivant →](09-troubleshooting.md)**

</div>

