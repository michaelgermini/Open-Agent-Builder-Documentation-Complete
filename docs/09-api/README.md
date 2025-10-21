# Partie 9 : API et automatisation externe

> Exécutez vos workflows via API REST et intégrez-les avec des systèmes externes.

## 📋 Dans cette partie

1. [Exécution de workflows via API](01-execute-api.md)
2. [Webhooks et intégrations tierces](02-webhooks.md)
3. [Exemple : exécuter un workflow depuis cURL ou Python](03-examples-curl-python.md)
4. [SSE (Server-Sent Events) pour streaming temps réel](04-sse-streaming.md)
5. [Authentification des requêtes API](05-api-authentication.md)
6. [Génération et rotation de clés utilisateurs](06-api-keys-management.md)
7. [Intégration avec d'autres systèmes (Zapier, Make, n8n)](07-integrations-zapier.md)

## 🎯 Objectifs

- ✅ Exposer vos workflows via API REST
- ✅ Implémenter webhooks pour intégrations
- ✅ Gérer l'authentification API
- ✅ Streamer les résultats en temps réel
- ✅ Intégrer avec Zapier/Make/n8n

## ⏱️ Temps estimé : 1 heure

## 🌐 API Endpoints

### Execute Workflow

```bash
POST /api/workflows/{workflowId}/execute
Authorization: Bearer <api_key>
Content-Type: application/json

{
  "input": {
    "url": "https://example.com"
  }
}
```

### Get Execution Status

```bash
GET /api/executions/{executionId}
Authorization: Bearer <api_key>
```

### Stream Results (SSE)

```bash
GET /api/executions/{executionId}/stream
Authorization: Bearer <api_key>
Accept: text/event-stream
```

## 🔐 Authentication

```typescript
// Générer une clé API
const apiKey = await generateApiKey(userId);

// Utiliser dans les requêtes
headers: {
  'Authorization': `Bearer ${apiKey}`
}
```

## 🔗 Intégrations

```
┌─────────────────────────────────────┐
│    Open Agent Builder API           │
└──────────────┬──────────────────────┘
               │
    ┌──────────┼──────────┐
    │          │          │
    ▼          ▼          ▼
┌────────┐ ┌────────┐ ┌────────┐
│ Zapier │ │  Make  │ │  n8n   │
└────────┘ └────────┘ └────────┘
```

## ➡️ Commencer

**[Chapitre 1 : Exécution via API →](01-execute-api.md)**

---

<div align="center">

**[← Partie 8](../08-tutoriels/README.md)** | **[Accueil](../../README.md)** | **[Chapitre 1 →](01-execute-api.md)**

</div>

