# Chapitre 6 : Tester les tools MCP

> Testez vos outils MCP avant de les utiliser dans les workflows.

## 🧪 Interface de test

```typescript
// app/settings/mcp/test/page.tsx
export default function TestMCPPage() {
  const servers = useQuery(api.mcp.listServers);
  const testTool = useMutation(api.mcp.testTool);
  
  const [selectedServer, setSelectedServer] = useState<string>('');
  const [selectedTool, setSelectedTool] = useState<string>('');
  const [params, setParams] = useState<Record<string, any>>({});
  const [result, setResult] = useState<any>(null);
  const [loading, setLoading] = useState(false);
  
  const handleTest = async () => {
    setLoading(true);
    try {
      const res = await testTool({
        server: selectedServer,
        tool: selectedTool,
        parameters: params
      });
      setResult(res);
      toast.success('Tool executed successfully');
    } catch (error) {
      toast.error(error.message);
    } finally {
      setLoading(false);
    }
  };
  
  return (
    <div className="p-6 space-y-4">
      <h1 className="text-2xl font-bold">Test MCP Tools</h1>
      
      {/* Sélecteurs */}
      <div className="grid grid-cols-2 gap-4">
        <Select value={selectedServer} onValueChange={setSelectedServer}>
          {servers?.map(s => (
            <SelectItem key={s.name} value={s.name}>{s.name}</SelectItem>
          ))}
        </Select>
        
        <Select value={selectedTool} onValueChange={setSelectedTool}>
          {/* Liste des tools du serveur sélectionné */}
        </Select>
      </div>
      
      {/* Paramètres */}
      <Card>
        <CardHeader>
          <CardTitle>Parameters</CardTitle>
        </CardHeader>
        <CardContent>
          <JSONEditor value={params} onChange={setParams} />
        </CardContent>
      </Card>
      
      {/* Bouton de test */}
      <Button onClick={handleTest} disabled={loading}>
        {loading ? 'Testing...' : 'Test Tool'}
      </Button>
      
      {/* Résultat */}
      {result && (
        <Card>
          <CardHeader>
            <CardTitle>Result</CardTitle>
          </CardHeader>
          <CardContent>
            <pre className="p-4 bg-gray-50 rounded overflow-auto">
              {JSON.stringify(result, null, 2)}
            </pre>
          </CardContent>
        </Card>
      )}
    </div>
  );
}
```

## 🧪 Tests unitaires

```typescript
// tests/mcp/firecrawl.test.ts
import { describe, it, expect } from 'vitest';
import { executeFirecrawlTool } from '@/convex/lib/execute-firecrawl-tool';

describe('Firecrawl MCP Tools', () => {
  it('should search the web', async () => {
    const result = await executeFirecrawlTool('search', {
      query: 'AI agents',
      limit: 5
    });
    
    expect(result).toHaveProperty('results');
    expect(result.results).toHaveLength(5);
  });
  
  it('should scrape a URL', async () => {
    const result = await executeFirecrawlTool('scrape', {
      url: 'https://example.com',
      format: 'markdown'
    });
    
    expect(result).toHaveProperty('markdown');
    expect(result.markdown).toBeTruthy();
  });
  
  it('should handle invalid parameters', async () => {
    await expect(
      executeFirecrawlTool('search', { /* missing query */ })
    ).rejects.toThrow('Invalid parameters');
  });
});
```

## 🔑 Points clés

1. ✅ **UI de test** interactive
2. ✅ **Tests unitaires** pour validation
3. ✅ **Logs** pour debugging
4. ✅ **Mock** pour tests rapides

## ➡️ Prochaine étape

**[Chapitre 7 : Monitoring et logs →](07-monitoring-logs.md)**

---

<div align="center">

**[← Chapitre précédent](05-error-handling.md)** | **[Sommaire](README.md)** | **[Suivant →](07-monitoring-logs.md)**

</div>

