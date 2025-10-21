# Partie 6 : Intégrations MCP et Firecrawl

> Exploitez la puissance du scraping web intelligent et des outils externes via MCP.

## 📋 Dans cette partie

1. [Comprendre le protocole MCP](01-mcp-protocol.md)
2. [Firecrawl : fonctionnement interne et endpoints](02-firecrawl-internals.md)
3. [Scraping, Search et Crawl avec MCP Tools](03-scraping-search-crawl.md)
4. [Intégrer des MCP servers externes](04-external-mcp-servers.md)
5. [Ajouter des clés Firecrawl par utilisateur](05-user-api-keys.md)
6. [Exemple complet : agent de recherche + extraction structurée](06-example-research-agent.md)
7. [Sécurité et quotas d'API](07-security-quotas.md)
8. [Extensions futures : OpenAI MCP, Groq MCP](08-future-extensions.md)

## 🎯 Objectifs

- ✅ Comprendre le protocole MCP en profondeur
- ✅ Maîtriser toutes les fonctionnalités Firecrawl
- ✅ Créer des MCP servers personnalisés
- ✅ Gérer les clés API par utilisateur
- ✅ Implémenter des agents complexes

## ⏱️ Temps estimé : 1-2 heures

## 🔥 Firecrawl Capabilities

```typescript
// Scrape: Page unique
await firecrawl.scrapeUrl('https://example.com', {
  formats: ['markdown', 'html', 'links']
});

// Search: Recherche + scraping
await firecrawl.search({
  query: 'AI trends 2025',
  limit: 10
});

// Crawl: Multi-pages
await firecrawl.crawlUrl('https://docs.example.com', {
  limit: 100,
  maxDepth: 3
});

// Extract: Données structurées
await firecrawl.scrapeUrl('https://shop.com/product', {
  formats: ['extract'],
  extract: { schema: productSchema }
});
```

## 🔧 Architecture MCP

```
┌─────────────────────────────────────┐
│     Workflow Node (MCP Tool)        │
└──────────────┬──────────────────────┘
               │
        ┌──────▼──────┐
        │ MCP Client  │
        └──────┬──────┘
               │
     ┌─────────┴──────────┐
     │                    │
┌────▼────┐         ┌────▼────┐
│Firecrawl│         │ Custom  │
│ Server  │         │ Server  │
└─────────┘         └─────────┘
```

## ➡️ Commencer

**[Chapitre 1 : Comprendre le protocole MCP →](01-mcp-protocol.md)**

---

<div align="center">

**[← Partie 5](../05-interface/README.md)** | **[Accueil](../../README.md)** | **[Chapitre 1 →](01-mcp-protocol.md)**

</div>

