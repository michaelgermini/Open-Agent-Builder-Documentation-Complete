# Chapitre 7 : Monitoring et logs des intégrations MCP

> Suivez l'utilisation et les performances de vos outils MCP.

## 📊 Logs d'exécution

### Schema Convex

```typescript
// convex/schema.ts
export const mcpLogs = defineTable({
  server: v.string(),
  tool: v.string(),
  parameters: v.any(),
  result: v.optional(v.any()),
  error: v.optional(v.string()),
  duration: v.number(),  // ms
  timestamp: v.number(),
  workflowId: v.optional(v.id('workflows')),
  nodeId: v.optional(v.string())
})
  .index('by_server', ['server'])
  .index('by_timestamp', ['timestamp']);
```

### Logger les exécutions

```typescript
// convex/lib/mcp-logger.ts
export async function logMCPExecution(
  ctx: MutationCtx,
  data: {
    server: string;
    tool: string;
    parameters: any;
    result?: any;
    error?: string;
    duration: number;
    workflowId?: Id<'workflows'>;
    nodeId?: string;
  }
) {
  await ctx.db.insert('mcpLogs', {
    ...data,
    timestamp: Date.now()
  });
}

// Utilisation
const startTime = Date.now();
try {
  const result = await executeMCPTool(server, tool, params);
  await logMCPExecution(ctx, {
    server,
    tool,
    parameters: params,
    result,
    duration: Date.now() - startTime
  });
  return result;
} catch (error) {
  await logMCPExecution(ctx, {
    server,
    tool,
    parameters: params,
    error: error.message,
    duration: Date.now() - startTime
  });
  throw error;
}
```

## 📈 Dashboard de monitoring

```typescript
// app/settings/mcp/monitoring/page.tsx
export default function MCPMonitoringPage() {
  const stats = useQuery(api.mcp.getStats);
  
  return (
    <div className="p-6 space-y-6">
      <h1 className="text-2xl font-bold">MCP Monitoring</h1>
      
      {/* Stats globales */}
      <div className="grid grid-cols-4 gap-4">
        <StatCard
          title="Total Calls"
          value={stats?.totalCalls}
          icon={Activity}
        />
        <StatCard
          title="Success Rate"
          value={`${stats?.successRate}%`}
          icon={CheckCircle}
        />
        <StatCard
          title="Avg Duration"
          value={`${stats?.avgDuration}ms`}
          icon={Clock}
        />
        <StatCard
          title="Errors"
          value={stats?.totalErrors}
          icon={AlertCircle}
        />
      </div>
      
      {/* Top tools */}
      <Card>
        <CardHeader>
          <CardTitle>Most Used Tools</CardTitle>
        </CardHeader>
        <CardContent>
          <Table>
            <TableHeader>
              <TableRow>
                <TableHead>Tool</TableHead>
                <TableHead>Calls</TableHead>
                <TableHead>Avg Duration</TableHead>
                <TableHead>Success Rate</TableHead>
              </TableRow>
            </TableHeader>
            <TableBody>
              {stats?.topTools.map(tool => (
                <TableRow key={tool.name}>
                  <TableCell>{tool.name}</TableCell>
                  <TableCell>{tool.calls}</TableCell>
                  <TableCell>{tool.avgDuration}ms</TableCell>
                  <TableCell>{tool.successRate}%</TableCell>
                </TableRow>
              ))}
            </TableBody>
          </Table>
        </CardContent>
      </Card>
      
      {/* Logs récents */}
      <RecentMCPLogs />
    </div>
  );
}
```

## 📊 Statistiques Convex

```typescript
// convex/mcp/stats.ts
export const getStats = query({
  handler: async (ctx) => {
    const logs = await ctx.db
      .query('mcpLogs')
      .order('desc')
      .take(1000);
    
    const totalCalls = logs.length;
    const totalErrors = logs.filter(l => l.error).length;
    const successRate = ((totalCalls - totalErrors) / totalCalls * 100).toFixed(1);
    const avgDuration = logs.reduce((sum, l) => sum + l.duration, 0) / totalCalls;
    
    // Top tools
    const toolCounts = logs.reduce((acc, log) => {
      const key = `${log.server}.${log.tool}`;
      if (!acc[key]) {
        acc[key] = { calls: 0, totalDuration: 0, errors: 0 };
      }
      acc[key].calls++;
      acc[key].totalDuration += log.duration;
      if (log.error) acc[key].errors++;
      return acc;
    }, {} as Record<string, any>);
    
    const topTools = Object.entries(toolCounts)
      .map(([name, data]) => ({
        name,
        calls: data.calls,
        avgDuration: Math.round(data.totalDuration / data.calls),
        successRate: ((data.calls - data.errors) / data.calls * 100).toFixed(1)
      }))
      .sort((a, b) => b.calls - a.calls)
      .slice(0, 10);
    
    return {
      totalCalls,
      totalErrors,
      successRate,
      avgDuration: Math.round(avgDuration),
      topTools
    };
  }
});
```

## 🔑 Points clés

1. ✅ **Logs** détaillés de chaque exécution
2. ✅ **Stats** en temps réel
3. ✅ **Dashboard** de monitoring
4. ✅ **Alertes** sur erreurs fréquentes

## ➡️ Prochaine étape

**[Chapitre 8 : Catalogue de tools MCP disponibles →](08-mcp-catalog.md)**

---

<div align="center">

**[← Chapitre précédent](06-testing-mcp.md)** | **[Sommaire](README.md)** | **[Suivant →](08-mcp-catalog.md)**

</div>

