# Snippets utiles

> Code réutilisable pour accélérer votre développement.

## 📝 TypeScript / JavaScript

### Delay / Sleep

```typescript
const delay = (ms: number) => new Promise(resolve => setTimeout(resolve, ms));

// Usage
await delay(1000); // Attendre 1 seconde
```

### Retry avec backoff exponentiel

```typescript
async function retryWithBackoff<T>(
  fn: () => Promise<T>,
  maxRetries = 3,
  baseDelay = 1000
): Promise<T> {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn();
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      const delay = baseDelay * Math.pow(2, i);
      await new Promise(resolve => setTimeout(resolve, delay));
    }
  }
  throw new Error('Max retries reached');
}

// Usage
const result = await retryWithBackoff(() => fetchData());
```

### Safe JSON parse

```typescript
function safeJSONParse<T>(json: string, fallback: T): T {
  try {
    return JSON.parse(json);
  } catch {
    return fallback;
  }
}

// Usage
const data = safeJSONParse('{"invalid}', {});
```

## ⚛️ React / Next.js

### Custom Hook: useDebounce

```typescript
import { useState, useEffect } from 'react';

export function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState<T>(value);

  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => clearTimeout(handler);
  }, [value, delay]);

  return debouncedValue;
}

// Usage
const searchTerm = useDebounce(inputValue, 500);
```

### Custom Hook: useLocalStorage

```typescript
import { useState, useEffect } from 'react';

export function useLocalStorage<T>(key: string, initialValue: T) {
  const [value, setValue] = useState<T>(() => {
    if (typeof window === 'undefined') return initialValue;
    const item = window.localStorage.getItem(key);
    return item ? JSON.parse(item) : initialValue;
  });

  useEffect(() => {
    window.localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue] as const;
}

// Usage
const [theme, setTheme] = useLocalStorage('theme', 'dark');
```

### Error Boundary

```typescript
'use client'
import { Component, ReactNode } from 'react';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
}

interface State {
  hasError: boolean;
}

export class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error: Error, errorInfo: any) {
    console.error('Error caught:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback || <div>Something went wrong</div>;
    }
    return this.props.children;
  }
}

// Usage
<ErrorBoundary fallback={<ErrorPage />}>
  <MyComponent />
</ErrorBoundary>
```

## 🗄️ Convex

### Convex Query avec pagination

```typescript
import { query } from "./_generated/server";
import { v } from "convex/values";

export const list = query({
  args: {
    page: v.optional(v.number()),
    limit: v.optional(v.number()),
  },
  handler: async (ctx, args) => {
    const page = args.page ?? 0;
    const limit = args.limit ?? 20;
    
    const workflows = await ctx.db
      .query("workflows")
      .order("desc")
      .paginate({ page, limit });
    
    return workflows;
  },
});
```

### Convex Mutation avec validation Zod

```typescript
import { mutation } from "./_generated/server";
import { v } from "convex/values";
import { z } from "zod";

const workflowSchema = z.object({
  name: z.string().min(1).max(100),
  description: z.string().optional(),
});

export const create = mutation({
  args: {
    name: v.string(),
    description: v.optional(v.string()),
  },
  handler: async (ctx, args) => {
    // Validation
    const validated = workflowSchema.parse(args);
    
    // Auth
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error("Not authenticated");
    
    // Insert
    const id = await ctx.db.insert("workflows", {
      ...validated,
      userId: identity.subject,
      createdAt: Date.now(),
    });
    
    return id;
  },
});
```

## 🔥 Firecrawl

### Scrape avec retry

```typescript
import FirecrawlApp from '@mendable/firecrawl-js';

const firecrawl = new FirecrawlApp({ apiKey: process.env.FIRECRAWL_API_KEY! });

async function scrapeWithRetry(url: string, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await firecrawl.scrapeUrl(url, {
        formats: ['markdown'],
        onlyMainContent: true,
      });
    } catch (error: any) {
      if (i === maxRetries - 1) throw error;
      if (error.status === 429) {
        await delay(2000 * (i + 1)); // Backoff
      } else {
        throw error;
      }
    }
  }
}
```

### Extraction structurée

```typescript
const result = await firecrawl.scrapeUrl('https://shop.com/product', {
  formats: ['extract'],
  extract: {
    schema: {
      type: 'object',
      properties: {
        productName: { type: 'string' },
        price: { type: 'number' },
        inStock: { type: 'boolean' },
        images: {
          type: 'array',
          items: { type: 'string' }
        }
      },
      required: ['productName', 'price']
    }
  }
});

console.log(result.data);
// { productName: "...", price: 99.99, inStock: true, images: [...] }
```

## 🤖 LLM (Claude/GPT)

### Claude avec streaming

```typescript
import Anthropic from '@anthropic-ai/sdk';

const anthropic = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY! });

async function streamClaude(prompt: string) {
  const stream = await anthropic.messages.stream({
    model: 'claude-3-5-sonnet-20241022',
    max_tokens: 1024,
    messages: [{ role: 'user', content: prompt }],
  });

  for await (const chunk of stream) {
    if (chunk.type === 'content_block_delta' && chunk.delta.type === 'text_delta') {
      process.stdout.write(chunk.delta.text);
    }
  }
}
```

### GPT avec function calling

```typescript
import OpenAI from 'openai';

const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY! });

const tools = [{
  type: "function",
  function: {
    name: "get_weather",
    description: "Get the current weather in a location",
    parameters: {
      type: "object",
      properties: {
        location: { type: "string" },
        unit: { type: "string", enum: ["celsius", "fahrenheit"] }
      },
      required: ["location"]
    }
  }
}];

const completion = await openai.chat.completions.create({
  model: "gpt-4o",
  messages: [{ role: "user", content: "What's the weather in Paris?" }],
  tools,
});

const toolCall = completion.choices[0].message.tool_calls?.[0];
if (toolCall) {
  const args = JSON.parse(toolCall.function.arguments);
  // Call your function with args
}
```

## 🔐 Sécurité

### Hash de clés API

```typescript
import { createHash } from 'crypto';

function hashApiKey(key: string): string {
  return createHash('sha256').update(key).digest('hex');
}

function generateApiKey(): string {
  return `oab_${createHash('sha256')
    .update(Date.now() + Math.random().toString())
    .digest('hex')
    .slice(0, 32)}`;
}
```

### Sanitize input

```typescript
function sanitizeInput(input: string): string {
  return input
    .replace(/[<>]/g, '') // Remove < >
    .replace(/javascript:/gi, '') // Remove javascript:
    .replace(/on\w+=/gi, '') // Remove event handlers
    .trim();
}
```

## 🧪 Testing

### Mock Convex client

```typescript
const mockConvexClient = {
  query: vi.fn(),
  mutation: vi.fn(),
  action: vi.fn(),
};

// Usage in tests
mockConvexClient.query.mockResolvedValue([{ id: '1', name: 'Test' }]);
```

## 📊 Utilities

### Format date

```typescript
export function formatDate(date: Date | number): string {
  const d = typeof date === 'number' ? new Date(date) : date;
  return new Intl.DateTimeFormat('en-US', {
    year: 'numeric',
    month: 'short',
    day: 'numeric',
    hour: '2-digit',
    minute: '2-digit',
  }).format(d);
}
```

### Class names utility (cn)

```typescript
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

// Usage
<div className={cn('text-red-500', isActive && 'font-bold')} />
```

---

<div align="center">

**[← Retour aux annexes](README.md)**

</div>

