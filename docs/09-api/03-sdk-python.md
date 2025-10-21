# Chapitre 3 : SDK Python

> Client officiel Python pour automatisation et scripts.

## 📦 Installation

```bash
pip install openagentbuilder
```

## 🚀 Quick Start

```python
from openagentbuilder import OABClient

client = OABClient(api_key="oab_live_...")

# Exécuter un workflow
execution = client.workflows.execute(
    workflow_id="wf_abc123",
    input={"topic": "AI trends"}
)

print(f"Execution ID: {execution.id}")
```

## 📚 API Complète

### Workflows

```python
# Lister
workflows = client.workflows.list()

# Obtenir
workflow = client.workflows.get("wf_abc123")

# Exécuter (async)
execution = client.workflows.execute(
    workflow_id="wf_abc123",
    input={"key": "value"},
    webhook_url="https://...",
    async_execution=True
)

# Exécuter (sync)
result = client.workflows.execute_sync(
    workflow_id="wf_abc123",
    input={"key": "value"}
)
```

### Executions

```python
# Obtenir
execution = client.executions.get("exec_xyz789")

# Lister
executions = client.executions.list(
    workflow_id="wf_abc123",
    status="completed",
    page=1,
    page_size=20
)

# Annuler
client.executions.cancel("exec_xyz789")

# Attendre
result = client.executions.wait_for_completion(
    execution_id="exec_xyz789",
    timeout=60,
    poll_interval=1
)
```

## 🎨 Utilisation avancée

### Avec callbacks

```python
def on_progress(log):
    print(f"[{log['nodeId']}] {log['message']}")

def on_complete(result):
    print("Done!", result)

def on_error(error):
    print("Failed:", error)

execution = client.workflows.execute(
    workflow_id="wf_abc123",
    input={"topic": "AI"},
    callbacks={
        "on_progress": on_progress,
        "on_complete": on_complete,
        "on_error": on_error
    }
)
```

### Streaming

```python
stream = client.workflows.stream(
    workflow_id="wf_abc123",
    input={"topic": "AI"}
)

for event in stream:
    print("Event:", event)
```

## 🔑 Points clés

1. ✅ **SDK officiel** Python
2. ✅ **Pythonic** API
3. ✅ **Type hints** inclus
4. ✅ **Async** support (asyncio)

## ➡️ Prochaine étape

**[Chapitre 4 : Webhooks →](04-webhooks.md)**

---

<div align="center">

**[← Chapitre précédent](02-sdk-javascript.md)** | **[Sommaire](README.md)** | **[Suivant →](04-webhooks.md)**

</div>

