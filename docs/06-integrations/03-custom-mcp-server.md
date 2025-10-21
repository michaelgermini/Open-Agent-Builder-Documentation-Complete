# Chapitre 3 : Créer un serveur MCP personnalisé

> Développez vos propres tools MCP pour étendre les capacités des agents.

## 🎯 Créer un MCP Server

### Structure d'un serveur MCP

```typescript
// servers/custom-mcp/server.ts
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';

const server = new Server(
  {
    name: 'my-custom-server',
    version: '1.0.0',
  },
  {
    capabilities: {
      tools: {},
    },
  }
);

// Déclarer les tools
server.setRequestHandler('tools/list', async () => {
  return {
    tools: [
      {
        name: 'send_email',
        description: 'Send an email',
        inputSchema: {
          type: 'object',
          properties: {
            to: { type: 'string' },
            subject: { type: 'string' },
            body: { type: 'string' }
          },
          required: ['to', 'subject', 'body']
        }
      }
    ]
  };
});

// Exécuter un tool
server.setRequestHandler('tools/call', async (request) => {
  const { name, arguments: args } = request.params;
  
  if (name === 'send_email') {
    // Logique d'envoi d'email
    await sendEmail(args.to, args.subject, args.body);
    
    return {
      content: [
        {
          type: 'text',
          text: `Email sent to ${args.to}`
        }
      ]
    };
  }
  
  throw new Error(`Unknown tool: ${name}`);
});

// Démarrer le serveur
const transport = new StdioServerTransport();
await server.connect(transport);
```

## 📦 Exemple : Email MCP Server

```typescript
// servers/email-mcp/index.ts
import nodemailer from 'nodemailer';

// Configuration SMTP
const transporter = nodemailer.createTransport({
  host: process.env.SMTP_HOST,
  port: parseInt(process.env.SMTP_PORT!),
  secure: true,
  auth: {
    user: process.env.SMTP_USER,
    pass: process.env.SMTP_PASS
  }
});

// Tools disponibles
const tools = [
  {
    name: 'send_email',
    description: 'Send an email to one or more recipients',
    inputSchema: {
      type: 'object',
      properties: {
        to: {
          type: 'string',
          description: 'Recipient email address'
        },
        subject: {
          type: 'string',
          description: 'Email subject'
        },
        body: {
          type: 'string',
          description: 'Email body (HTML supported)'
        },
        attachments: {
          type: 'array',
          items: { type: 'string' },
          description: 'Attachment URLs'
        }
      },
      required: ['to', 'subject', 'body']
    }
  }
];

// Exécution du tool
async function executeTool(name: string, args: any) {
  if (name === 'send_email') {
    await transporter.sendMail({
      from: process.env.SMTP_FROM,
      to: args.to,
      subject: args.subject,
      html: args.body,
      attachments: args.attachments?.map((url: string) => ({ path: url }))
    });
    
    return { success: true, message: `Email sent to ${args.to}` };
  }
  
  throw new Error(`Unknown tool: ${name}`);
}
```

## 🔌 Enregistrer le serveur dans Open Agent Builder

### 1. Ajouter dans Convex

```typescript
// convex/mcp/register-custom-server.ts
import { mutation } from './_generated/server';
import { v } from 'convex/values';

export const registerCustomMCPServer = mutation({
  args: {
    name: v.string(),
    url: v.string(),
    apiKey: v.optional(v.string()),
    tools: v.array(v.any())
  },
  handler: async (ctx, args) => {
    await ctx.db.insert('mcpServers', {
      name: args.name,
      url: args.url,
      apiKey: args.apiKey,
      enabled: true,
      tools: args.tools
    });
  }
});
```

### 2. UI d'enregistrement

```typescript
// components/settings/add-mcp-server.tsx
export function AddMCPServer() {
  const registerServer = useMutation(api.mcp.registerCustomMCPServer);
  
  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    
    await registerServer({
      name: 'email',
      url: 'http://localhost:3001/mcp',
      apiKey: process.env.EMAIL_API_KEY,
      tools: [
        {
          name: 'send_email',
          description: 'Send an email',
          inputSchema: { /* ... */ }
        }
      ]
    });
    
    toast.success('MCP Server registered!');
  };
  
  return <form onSubmit={handleSubmit}>...</form>;
}
```

## 🔑 Points clés

1. ✅ **MCP SDK** pour créer des serveurs
2. ✅ **tools/list** pour déclarer les tools
3. ✅ **tools/call** pour exécuter
4. ✅ **Enregistrement** dans Convex
5. ✅ **Utilisation** via MCP Tool Node

## ➡️ Prochaine étape

**[Chapitre 4 : Ajouter des tools MCP dans un workflow →](04-mcp-workflow.md)**

---

<div align="center">

**[← Chapitre précédent](02-firecrawl-integration.md)** | **[Sommaire](README.md)** | **[Suivant →](04-mcp-workflow.md)**

</div>

