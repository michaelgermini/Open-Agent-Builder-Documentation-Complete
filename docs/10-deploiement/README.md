# Partie 10 : Déploiement et exploitation

> Déployez et opérez Open Agent Builder en production à grande échelle.

## 📋 Dans cette partie

1. [Préparation du déploiement](01-preparation.md)
2. [Variables d'environnement et sécurité](02-environment-security.md)
3. [Déploiement sur Vercel](03-vercel-deployment.md)
4. [Déploiement Convex (prod)](04-convex-production.md)
5. [Optimisation des performances](05-performance-optimization.md)
6. [Suivi et logs d'exécution](06-monitoring-logs.md)
7. [Monitoring des API Keys et quotas](07-api-keys-monitoring.md)
8. [Gestion multi-utilisateurs et rôles](08-multi-users-roles.md)
9. [Scaling et haute disponibilité](09-scaling-ha.md)

## 🎯 Objectifs

- ✅ Déployer en production de manière sécurisée
- ✅ Optimiser les performances
- ✅ Monitorer l'application
- ✅ Gérer les utilisateurs et rôles
- ✅ Scaler l'infrastructure

## ⏱️ Temps estimé : 1-2 heures

## 🚀 Checklist de déploiement

### Pré-déploiement

- [ ] Variables d'environnement configurées
- [ ] Tests passés (E2E, intégration)
- [ ] Build production réussi
- [ ] Sécurité auditée
- [ ] Performance optimisée

### Déploiement

- [ ] Convex déployé en prod
- [ ] Vercel déployé
- [ ] DNS configuré
- [ ] SSL/HTTPS actif
- [ ] Monitoring en place

### Post-déploiement

- [ ] Health checks OK
- [ ] Logs accessibles
- [ ] Alertes configurées
- [ ] Backup automatique
- [ ] Documentation à jour

## 📊 Architecture de production

```
                  [Users]
                     │
                     ▼
            ┌────────────────┐
            │  Vercel CDN    │
            │  (Frontend)    │
            └────────┬───────┘
                     │
         ┌───────────┴───────────┐
         │                       │
         ▼                       ▼
┌─────────────────┐    ┌─────────────────┐
│  Convex Cloud   │    │  External APIs  │
│   (Backend)     │    │  (Firecrawl,    │
│                 │    │   LLMs)         │
└─────────────────┘    └─────────────────┘
```

## 💰 Coûts de production

| Service | Plan | Coût mensuel |
|---------|------|--------------|
| Vercel | Pro | $20 |
| Convex | Production | $25-100 |
| Clerk | Pro | $25 |
| Firecrawl | Starter/Pro | $49-199 |
| Claude/GPT | Usage-based | $50-500 |
| **Total** | - | **$169-844** |

## ➡️ Commencer

**[Chapitre 1 : Préparation du déploiement →](01-preparation.md)**

---

<div align="center">

**[← Partie 9](../09-api/README.md)** | **[Accueil](../../README.md)** | **[Chapitre 1 →](01-preparation.md)**

</div>

