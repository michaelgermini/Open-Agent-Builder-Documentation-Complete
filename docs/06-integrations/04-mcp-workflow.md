# Chapitre 4 : Ajouter des tools MCP dans un workflow

> Utilisez les tools MCP dans vos workflows visuels.

## 🎯 Ajouter un MCP Tool Node

### 1. Drag & drop depuis la palette

```typescript
// Le node MCP Tool est disponible dans la palette
<NodePalette>
  <NodeButton type="mcp_tool" icon={Wrench} label="MCP Tool" />
</NodePalette>
```

### 2. Configuration du node

```typescript
{
  id: 'search-web',
  type: 'mcp_tool',
  data: {
    label: 'Search Web',
    server: 'firecrawl',           // Serveur MCP
    tool: 'search',                // Tool à appeler
    parameters: {
      query: '{{input.searchQuery}}',  // Templating
      limit: 5
    }
  },
  position: { x: 250, y: 100 }
}
```

## 🔗 Workflow complet : Recherche + Email

```typescript
const workflow = {
  nodes: [
    // 1. Start
    {
      id: 'start',
      type: 'start',
      data: {
        input: {
          topic: 'AI agent trends 2024'
        }
      }
    },
    
    // 2. Recherche Firecrawl
    {
      id: 'search',
      type: 'mcp_tool',
      data: {
        server: 'firecrawl',
        tool: 'search',
        parameters: {
          query: '{{input.topic}}',
          limit: 3
        }
      }
    },
    
    // 3. Résumé par agent
    {
      id: 'summarize',
      type: 'agent',
      data: {
        config: {
          model: 'claude-3-5-sonnet',
          systemPrompt: 'Summarize these search results concisely',
          temperature: 0.3
        },
        input: '{{search.results}}'
      }
    },
    
    // 4. Envoi email
    {
      id: 'send-email',
      type: 'mcp_tool',
      data: {
        server: 'email',
        tool: 'send_email',
        parameters: {
          to: 'user@example.com',
          subject: 'AI Trends Summary',
          body: '{{summarize.result}}'
        }
      }
    },
    
    // 5. End
    {
      id: 'end',
      type: 'end',
      data: {
        output: '{{send-email.result}}'
      }
    }
  ],
  edges: [
    { source: 'start', target: 'search' },
    { source: 'search', target: 'summarize' },
    { source: 'summarize', target: 'send-email' },
    { source: 'send-email', target: 'end' }
  ]
};
```

## 🎨 UI de configuration

```typescript
// components/nodes/mcp-tool-config.tsx
export function MCPToolConfig({ node, onChange }: Props) {
  const servers = useQuery(api.mcp.listServers);
  const [selectedServer, setSelectedServer] = useState(node.data.server);
  const [selectedTool, setSelectedTool] = useState(node.data.tool);
  
  const tools = servers
    ?.find(s => s.name === selectedServer)
    ?.tools || [];
  
  const toolSchema = tools.find(t => t.name === selectedTool)?.inputSchema;
  
  return (
    <div className="space-y-4">
      {/* Sélection du serveur */}
      <div>
        <Label>MCP Server</Label>
        <Select value={selectedServer} onValueChange={setSelectedServer}>
          {servers?.map(server => (
            <SelectItem key={server.name} value={server.name}>
              {server.name}
            </SelectItem>
          ))}
        </Select>
      </div>
      
      {/* Sélection du tool */}
      <div>
        <Label>Tool</Label>
        <Select value={selectedTool} onValueChange={setSelectedTool}>
          {tools.map(tool => (
            <SelectItem key={tool.name} value={tool.name}>
              {tool.name}
            </SelectItem>
          ))}
        </Select>
      </div>
      
      {/* Paramètres dynamiques */}
      {toolSchema && (
        <DynamicForm
          schema={toolSchema}
          values={node.data.parameters}
          onChange={(params) => onChange({ ...node.data, parameters: params })}
        />
      )}
    </div>
  );
}
```

## 🔄 Exécution du node

```typescript
// convex/lib/execute-mcp-tool-node.ts
export async function executeMCPToolNode(
  ctx: MutationCtx,
  node: Node,
  state: WorkflowState
) {
  // 1. Récupérer le serveur
  const server = await ctx.db
    .query('mcpServers')
    .filter(q => q.eq(q.field('name'), node.data.server))
    .first();
  
  if (!server) throw new Error(`MCP server not found: ${node.data.server}`);
  
  // 2. Résoudre les paramètres (templating)
  const params = resolveTemplate(node.data.parameters, state);
  
  // 3. Exécuter le tool
  const result = await executeMCPTool(
    server.url,
    server.apiKey,
    node.data.tool,
    params
  );
  
  // 4. Retourner le résultat
  return {
    ...state,
    [node.id]: result
  };
}

// Helper pour exécuter un tool MCP
async function executeMCPTool(
  serverUrl: string,
  apiKey: string | undefined,
  toolName: string,
  params: any
) {
  const response = await fetch(`${serverUrl}/execute`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      ...(apiKey && { 'Authorization': `Bearer ${apiKey}` })
    },
    body: JSON.stringify({
      tool: toolName,
      parameters: params
    })
  });
  
  if (!response.ok) {
    throw new Error(`MCP tool execution failed: ${response.statusText}`);
  }
  
  return await response.json();
}
```

## 🔑 Points clés

1. ✅ **MCP Tool Node** dans la palette
2. ✅ **Configuration** : server + tool + params
3. ✅ **Templating** pour paramètres dynamiques
4. ✅ **UI** générée depuis JSON Schema
5. ✅ **Exécution** transparente dans le workflow

## ➡️ Prochaine étape

**[Chapitre 5 : Gérer les erreurs MCP →](05-error-handling.md)**

---

<div align="center">

**[← Chapitre précédent](03-custom-mcp-server.md)** | **[Sommaire](README.md)** | **[Suivant →](05-error-handling.md)**

</div>

