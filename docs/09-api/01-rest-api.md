# Chapitre 1 : API REST d'Open Agent Builder

> Documentation complète de l'API REST.

## 🎯 Base URL

```
https://api.openagentbuilder.com/v1
```

## 🔐 Authentication

Toutes les requêtes nécessitent une API Key :

```bash
Authorization: Bearer oab_live_abc123...
```

## 📋 Endpoints disponibles

### Workflows

#### List Workflows

```http
GET /workflows
```

**Response:**
```json
{
  "workflows": [
    {
      "id": "wf_abc123",
      "name": "My Workflow",
      "description": "...",
      "createdAt": "2024-01-01T00:00:00Z",
      "updatedAt": "2024-01-01T00:00:00Z"
    }
  ],
  "total": 10,
  "page": 1,
  "pageSize": 20
}
```

#### Get Workflow

```http
GET /workflows/{workflowId}
```

**Response:**
```json
{
  "id": "wf_abc123",
  "name": "My Workflow",
  "nodes": [...],
  "edges": [...],
  "config": {...}
}
```

#### Execute Workflow

```http
POST /workflows/{workflowId}/execute
```

**Body:**
```json
{
  "input": {
    "key": "value"
  },
  "webhookUrl": "https://myapp.com/webhook",
  "async": true
}
```

**Response (async: true):**
```json
{
  "executionId": "exec_xyz789",
  "status": "running",
  "startedAt": "2024-01-01T00:00:00Z"
}
```

**Response (async: false):**
```json
{
  "executionId": "exec_xyz789",
  "status": "completed",
  "output": {...},
  "duration": 5432
}
```

### Executions

#### Get Execution

```http
GET /executions/{executionId}
```

**Response:**
```json
{
  "id": "exec_xyz789",
  "workflowId": "wf_abc123",
  "status": "completed",
  "input": {...},
  "output": {...},
  "startedAt": "2024-01-01T00:00:00Z",
  "completedAt": "2024-01-01T00:00:05Z",
  "duration": 5432,
  "logs": [
    {
      "nodeId": "node1",
      "level": "info",
      "message": "...",
      "timestamp": "2024-01-01T00:00:01Z"
    }
  ]
}
```

#### List Executions

```http
GET /executions?workflowId={workflowId}&status={status}
```

**Query params:**
- `workflowId` (optional)
- `status` (optional): `running`, `completed`, `failed`, `paused`
- `page` (default: 1)
- `pageSize` (default: 20)

#### Cancel Execution

```http
POST /executions/{executionId}/cancel
```

**Response:**
```json
{
  "id": "exec_xyz789",
  "status": "cancelled"
}
```

### Approvals

#### Get Pending Approvals

```http
GET /approvals?status=pending
```

**Response:**
```json
{
  "approvals": [
    {
      "id": "approval_123",
      "executionId": "exec_xyz789",
      "nodeId": "node_approval",
      "message": "Please approve...",
      "data": {...},
      "requestedAt": "2024-01-01T00:00:00Z"
    }
  ]
}
```

#### Approve

```http
POST /approvals/{approvalId}/approve
```

**Response:**
```json
{
  "id": "approval_123",
  "status": "approved",
  "approvedAt": "2024-01-01T00:00:10Z"
}
```

#### Reject

```http
POST /approvals/{approvalId}/reject
```

**Body (optional):**
```json
{
  "reason": "Not ready yet"
}
```

## 📊 Error Responses

```json
{
  "error": {
    "code": "workflow_not_found",
    "message": "Workflow with ID wf_abc123 not found",
    "status": 404
  }
}
```

**Error codes:**
- `400` - Bad Request
- `401` - Unauthorized
- `403` - Forbidden
- `404` - Not Found
- `429` - Rate Limit Exceeded
- `500` - Internal Server Error

## 🚦 Rate Limiting

- **Free**: 100 requests/hour
- **Pro**: 1000 requests/hour
- **Enterprise**: Unlimited

**Headers:**
```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1640995200
```

## 🔑 Points clés

1. ✅ **REST API** standard
2. ✅ **Bearer token** authentication
3. ✅ **Async/Sync** execution
4. ✅ **Webhooks** pour résultats

## ➡️ Prochaine étape

**[Chapitre 2 : SDK JavaScript/TypeScript →](02-sdk-javascript.md)**

---

<div align="center">

**[← Sommaire](README.md)** | **[Suivant →](02-sdk-javascript.md)**

</div>

