# MONOREPO

## Monorepo Management Guide

---

## Purpose

Define monorepo architecture, workspace management, build caching, dependency management, and code sharing. Monorepos enable code sharing and consistent tooling across packages.

## Scope

All monorepo practices.

## Core Principles

1. **Single source of truth** — All code in one repository
2. **Shared tooling** — Consistent linting, testing, building
3. **Code sharing** — Shared packages and utilities
4. **Incremental builds** — Only build what changed
5. **Clear boundaries** — Explicit package dependencies

## Tools

### Turborepo

```json
// turbo.json
{
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"]
    },
    "dev": {
      "cache": false
    },
    "lint": {
      "dependsOn": ["^build"]
    },
    "test": {
      "dependsOn": ["build"]
    }
  }
}
```

```json
// package.json (root)
{
  "name": "monorepo",
  "scripts": {
    "build": "turbo run build",
    "dev": "turbo run dev",
    "lint": "turbo run lint",
    "test": "turbo run test"
  },
  "devDependencies": {
    "turbo": "^2.0.0"
  }
}
```

### npm Workspaces

```json
// package.json (root)
{
  "name": "monorepo",
  "private": true,
  "workspaces": [
    "packages/*",
    "apps/*"
  ]
}
```

### Nx

```json
// nx.json
{
  "targetDefaults": {
    "build": {
      "dependsOn": ["^build"],
      "inputs": ["production", "^production"]
    }
  }
}
```

## Package Structure

```
monorepo/
├── apps/
│   ├── web/              # Next.js frontend
│   ├── api/              # Node.js backend
│   └── docs/             # Documentation site
├── packages/
│   ├── ui/               # Shared UI components
│   ├── utils/            # Shared utilities
│   ├── config/           # Shared configuration
│   ├── tsconfig/         # Shared TypeScript configs
│   └── eslint-config/    # Shared ESLint configs
├── package.json
├── turbo.json
└── tsconfig.json
```

## Shared Packages

### UI Package

```typescript
// packages/ui/package.json
{
  "name": "@myorg/ui",
  "version": "0.0.1",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "scripts": {
    "build": "tsc",
    "dev": "tsc --watch"
  },
  "peerDependencies": {
    "react": "^18.0.0",
    "react-dom": "^18.0.0"
  }
}

// packages/ui/src/index.ts
export { Button } from './button';
export { Card } from './card';
export { Input } from './input';
```

### Utils Package

```typescript
// packages/utils/package.json
{
  "name": "@myorg/utils",
  "version": "0.0.1",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts"
}

// packages/utils/src/index.ts
export { formatDate } from './date';
export { validateEmail } from './validation';
export { cn } from './cn';
```

## Dependency Management

```
Dependency Rules:
1. Apps can depend on packages
2. Packages can depend on other packages
3. No circular dependencies
4. Shared dependencies in root package.json
5. Package-specific deps in package.json
```

### Dependency Graph

```bash
# View dependency graph
npx turbo run build --graph

# Check for circular dependencies
npx madge --circular packages/
```

## Build Optimization

```json
// turbo.json with caching
{
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"],
      "inputs": ["src/**", "package.json"]
    }
  }
}
```

### Incremental Builds

```bash
# Only build changed packages
turbo run build --filter=...[origin/main]

# Build specific package and dependencies
turbo run build --filter=@myorg/web

# Build with dependencies
turbo run build --filter=@myorg/web...
```

## Code Sharing Patterns

### Shared Types

```typescript
// packages/types/src/user.ts
export interface User {
  id: string;
  email: string;
  name: string;
  role: Role;
}

export type Role = 'admin' | 'user' | 'guest';
```

### Shared Configuration

```typescript
// packages/config/src/index.ts
export const config = {
  api: {
    url: process.env.API_URL || 'http://localhost:3000',
    timeout: 10000,
  },
  auth: {
    secret: process.env.JWT_SECRET,
    expiresIn: '1h',
  },
};
```

## Testing in Monorepo

```typescript
// packages/ui/button.test.tsx
import { render, screen } from '@testing-library/react';
import { Button } from './button';

describe('Button', () => {
  it('renders correctly', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByRole('button')).toHaveTextContent('Click me');
  });
});
```

## Common Mistakes

1. **No clear boundaries** — Packages too coupled
2. **Circular dependencies** — Build failures
3. **No shared tooling** — Inconsistent code style
4. **Large packages** — Hard to maintain
5. **No versioning strategy** — Breaking changes
6. **No CI/CD** — Manual builds
7. **No dependency management** — Version conflicts
8. **No documentation** — Hard to onboard

## Anti-Patterns

1. **God package** — One package does everything
2. **Shared mutable state** — Race conditions
3. **No isolation** — Changes affect all packages
4. **Manual coordination** — Forgetting to update dependencies
5. **No testing strategy** — Inconsistent test coverage
6. **No build caching** — Slow builds
7. **No code ownership** — No one maintains packages
8. **No release process** — Manual versioning

## References

- Turborepo Documentation
- Nx Documentation
- npm Workspaces
- Lerna
- Monorepo by Example
