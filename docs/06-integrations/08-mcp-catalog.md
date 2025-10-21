# Chapitre 8 : Catalogue de tools MCP disponibles

> Découvrez les outils MCP prêts à l'emploi.

## 📚 Tools officiels

### 1. Firecrawl (Web scraping)

```yaml
Server: firecrawl
URL: https://api.firecrawl.dev
Tools:
  - search: Recherche web sémantique
  - scrape: Extraction de contenu
  - crawl: Parcours récursif de site
```

### 2. Filesystem

```yaml
Server: filesystem
Tools:
  - read_file: Lire un fichier
  - write_file: Écrire dans un fichier
  - list_directory: Lister un dossier
  - delete_file: Supprimer un fichier
```

### 3. GitHub

```yaml
Server: github
Tools:
  - search_repositories: Rechercher des repos
  - get_repository: Infos d'un repo
  - create_issue: Créer une issue
  - list_issues: Lister les issues
  - get_file_contents: Contenu d'un fichier
```

### 4. Slack

```yaml
Server: slack
Tools:
  - post_message: Poster un message
  - list_channels: Lister les channels
  - get_channel_history: Historique d'un channel
```

### 5. Database (PostgreSQL)

```yaml
Server: postgres
Tools:
  - query: Exécuter une requête SQL
  - insert: Insérer des données
  - update: Mettre à jour
  - delete: Supprimer
```

## 🎯 Exemples d'usage

### Workflow : GitHub Issue Creator

```typescript
const workflow = {
  nodes: [
    { id: 'start', type: 'start' },
    {
      id: 'analyze',
      type: 'agent',
      data: {
        config: { model: 'claude-3-5-sonnet' },
        input: '{{input.bugReport}}'
      }
    },
    {
      id: 'create-issue',
      type: 'mcp_tool',
      data: {
        server: 'github',
        tool: 'create_issue',
        parameters: {
          repo: 'myorg/myrepo',
          title: '{{analyze.title}}',
          body: '{{analyze.description}}',
          labels: ['bug']
        }
      }
    },
    {
      id: 'notify',
      type: 'mcp_tool',
      data: {
        server: 'slack',
        tool: 'post_message',
        parameters: {
          channel: '#bugs',
          text: 'New issue created: {{create-issue.url}}'
        }
      }
    },
    { id: 'end', type: 'end' }
  ]
};
```

## 🔧 Créer votre propre catalogue

```typescript
// lib/mcp-catalog.ts
export const MCP_CATALOG = [
  {
    name: 'Firecrawl',
    description: 'Web scraping and search',
    category: 'web',
    url: 'https://api.firecrawl.dev',
    apiKeyRequired: true,
    tools: [
      {
        name: 'search',
        description: 'Search the web',
        inputSchema: { /* ... */ },
        examples: [
          {
            input: { query: 'AI trends 2024', limit: 5 },
            description: 'Search for AI trends'
          }
        ]
      }
    ]
  },
  // ... autres serveurs
];
```

## 🎨 UI du catalogue

```typescript
// components/mcp/catalog.tsx
export function MCPCatalog() {
  const [search, setSearch] = useState('');
  const [category, setCategory] = useState('all');
  
  const filtered = MCP_CATALOG.filter(server => {
    const matchesSearch = server.name.toLowerCase().includes(search.toLowerCase());
    const matchesCategory = category === 'all' || server.category === category;
    return matchesSearch && matchesCategory;
  });
  
  return (
    <div className="space-y-4">
      <div className="flex gap-4">
        <Input
          placeholder="Search tools..."
          value={search}
          onChange={(e) => setSearch(e.target.value)}
        />
        <Select value={category} onValueChange={setCategory}>
          <SelectItem value="all">All Categories</SelectItem>
          <SelectItem value="web">Web</SelectItem>
          <SelectItem value="database">Database</SelectItem>
          <SelectItem value="communication">Communication</SelectItem>
        </Select>
      </div>
      
      <div className="grid grid-cols-3 gap-4">
        {filtered.map(server => (
          <Card key={server.name}>
            <CardHeader>
              <CardTitle>{server.name}</CardTitle>
              <CardDescription>{server.description}</CardDescription>
            </CardHeader>
            <CardContent>
              <Badge>{server.category}</Badge>
              <div className="mt-2 text-sm text-gray-600">
                {server.tools.length} tools available
              </div>
            </CardContent>
            <CardFooter>
              <Button onClick={() => installServer(server)}>
                Install
              </Button>
            </CardFooter>
          </Card>
        ))}
      </div>
    </div>
  );
}
```

## 🔑 Points clés

1. ✅ **Catalogue** de tools MCP
2. ✅ **Catégories** : web, database, communication, etc.
3. ✅ **Exemples** d'usage pour chaque tool
4. ✅ **Installation** en un clic

## 🎉 Félicitations !

Vous maîtrisez maintenant les intégrations MCP et Firecrawl !

**[→ Partie 7 : LangGraph](../07-langgraph/README.md)**

---

<div align="center">

**[← Chapitre précédent](07-monitoring-logs.md)** | **[Sommaire](README.md)**

**🎊 Vous avez terminé la Partie 6 ! 🎊**

</div>

