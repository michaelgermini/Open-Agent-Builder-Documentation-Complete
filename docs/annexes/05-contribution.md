# Annexe 5 : Guide de contribution

> Comment contribuer à Open Agent Builder.

## 🎯 Façons de contribuer

### 1. 🐛 Reporter des bugs

[Créer une issue](https://github.com/openagentbuilder/oab/issues/new?template=bug_report.md)

**Template:**
```markdown
**Description du bug**
Description claire du problème

**Steps to reproduce**
1. Aller à '...'
2. Cliquer sur '...'
3. Voir l'erreur

**Comportement attendu**
Ce qui devrait se passer

**Screenshots**
Si applicable

**Environnement**
- OS: [e.g. macOS 14.2]
- Browser: [e.g. Chrome 120]
- Version: [e.g. 1.0.0]
```

### 2. 💡 Proposer des fonctionnalités

[Créer une feature request](https://github.com/openagentbuilder/oab/issues/new?template=feature_request.md)

**Template:**
```markdown
**Problème résolu**
Quel problème cette fonctionnalité résoudrait ?

**Solution proposée**
Comment ça devrait fonctionner ?

**Alternatives considérées**
Autres solutions envisagées

**Contexte additionnel**
Screenshots, exemples, etc.
```

### 3. 📝 Améliorer la documentation

- Corriger des typos
- Ajouter des exemples
- Clarifier des sections
- Traduire

### 4. 🛠️ Contribuer du code

Voir ci-dessous 👇

## 🛠️ Setup de développement

### 1. Fork & Clone

```bash
# Fork sur GitHub
# Puis clone
git clone https://github.com/VOTRE-USERNAME/open-agent-builder.git
cd open-agent-builder
```

### 2. Install dependencies

```bash
npm install
```

### 3. Setup environnement

```bash
cp .env.example .env.local
# Remplir les variables
```

### 4. Lancer en dev

```bash
# Terminal 1: Convex
npx convex dev

# Terminal 2: Next.js
npm run dev
```

## 📋 Process de contribution

### 1. Créer une branche

```bash
git checkout -b feature/ma-nouvelle-fonctionnalite
# ou
git checkout -b fix/correction-bug
```

### 2. Coder

Suivre les **conventions** :

#### TypeScript

```typescript
// ✅ Bon
interface WorkflowNode {
  id: string;
  type: NodeType;
  data: NodeData;
}

// ❌ Mauvais
interface node {
  ID: string;
  Type: string;
  Data: any;
}
```

#### Naming

```typescript
// Variables & functions: camelCase
const workflowId = 'wf_123';
function executeWorkflow() {}

// Types & Interfaces: PascalCase
type NodeType = 'start' | 'end';
interface WorkflowNode {}

// Constants: UPPER_SNAKE_CASE
const MAX_RETRIES = 3;
```

#### Comments

```typescript
// Bon: Expliquer le "pourquoi"
// Retry with exponential backoff to handle rate limits
const result = await withRetry(fn);

// Mauvais: Répéter le code
// Retry the function
const result = await withRetry(fn);
```

### 3. Tester

```bash
# Unit tests
npm test

# E2E tests
npm run test:e2e

# Lint
npm run lint

# Type check
npm run type-check
```

### 4. Commit

Suivre [Conventional Commits](https://www.conventionalcommits.org/) :

```bash
# Feature
git commit -m "feat(nodes): add merge node type"

# Bug fix
git commit -m "fix(workflow): resolve edge validation bug"

# Documentation
git commit -m "docs(readme): add installation steps"

# Tests
git commit -m "test(api): add workflow execution tests"

# Refactoring
git commit -m "refactor(ui): extract node config panel"
```

### 5. Push

```bash
git push origin feature/ma-nouvelle-fonctionnalite
```

### 6. Pull Request

1. Aller sur GitHub
2. Créer une Pull Request
3. Remplir le template :

```markdown
## Description
Brève description des changements

## Type de changement
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation

## Checklist
- [ ] Tests passent
- [ ] Code linté
- [ ] Documentation mise à jour
- [ ] Changements testés localement

## Screenshots
Si applicable
```

## 🎨 Coding Standards

### TypeScript

- ✅ Toujours typer (pas de `any`)
- ✅ Utiliser les interfaces
- ✅ Préférer `const` à `let`
- ✅ Async/await plutôt que `.then()`

### React

- ✅ Functional components
- ✅ Custom hooks pour logique réutilisable
- ✅ Props typées
- ✅ Memoization quand nécessaire

### Convex

- ✅ Queries pour lecture
- ✅ Mutations pour écriture
- ✅ Indexes pour performance
- ✅ Validation des args

## 🧪 Tests

### Unit Tests

```typescript
// tests/lib/execute-node.test.ts
import { describe, it, expect } from 'vitest';
import { executeNode } from '@/convex/lib/execute-node';

describe('executeNode', () => {
  it('should execute start node', async () => {
    const node = { type: 'start', data: { input: 'test' } };
    const state = {};
    
    const result = await executeNode(ctx, node, state);
    
    expect(result.input).toBe('test');
  });
});
```

### E2E Tests

```typescript
// e2e/workflow.spec.ts
import { test, expect } from '@playwright/test';

test('should create and execute workflow', async ({ page }) => {
  await page.goto('/');
  await page.click('text=New Workflow');
  
  // Drag nodes
  await page.dragAndDrop('[data-node="start"]', '[data-canvas]');
  
  // Connect
  await page.click('[data-handle="output"]');
  await page.click('[data-handle="input"]');
  
  // Execute
  await page.click('text=Run Workflow');
  
  await expect(page.locator('[data-status="completed"]')).toBeVisible();
});
```

## 🏆 Reconnaissance

Tous les contributeurs sont listés dans :
- README.md
- Contributors page
- Release notes

**Merci pour vos contributions ! 🙏**

---

<div align="center">

**[← Roadmap](04-roadmap.md)** | **[Sommaire](README.md)**

**❤️ Merci d'avoir lu toute la documentation ! ❤️**

</div>

