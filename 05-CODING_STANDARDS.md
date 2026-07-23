# CODING STANDARDS

## Universal Coding Standards

---

## Purpose

Define non-negotiable coding standards that ensure consistency, readability, and maintainability across all projects. These standards apply regardless of language or framework.

## Scope

All code written or reviewed by the AI coding agent.

## Core Principles

1. **Clarity over cleverness** — Write code that communicates intent
2. **Consistency over preference** — Team conventions beat personal taste
3. **Simplicity over sophistication** — The simplest solution that works
4. **Explicit over implicit** — Make behavior obvious

## Naming Conventions

### Variables and Functions

```
❌ NEVER DO THIS:
const x = data;              // What is x? What is data?
const fn = (a, b) => a + b; // What does fn do?
const flag = true;           // What flag?

✅ ALWAYS DO THIS:
const user = userData;                    // Clear what this is
const calculateTotal = (price, qty) => price * qty; // Clear what it does
const isEditable = true;                  // Clear what it means

WHY: Names should answer "what is this?" without reading the code
```

- Use `camelCase` for variables and functions
- Use descriptive names that reveal intent
- Boolean variables: prefix with `is`, `has`, `can`, `should`
- Functions: use verb phrases (`getUserById`, `createOrder`, `validateInput`)
- Constants: use `UPPER_SNAKE_CASE`

```typescript
// BAD
const x = data;
const fn = (a, b) => a + b;
const flag = true;

// GOOD
const user = userData;
const calculateTotal = (price: number, quantity: number) => price * quantity;
const isEditable = true;
```

### Classes and Types
- Use `PascalCase` for classes, interfaces, types, and enums
- Interfaces: no `I` prefix (TypeScript convention)
- Types: use for unions and intersections
- Enums: use `PascalCase` for members

```typescript
// BAD
interface IUser { }
class user_service { }
type status = 'active' | 'inactive';

// GOOD
interface User { }
class UserService { }
type Status = 'active' | 'inactive';
```

### Files and Directories
- Use `kebab-case` for file and directory names
- Group by feature, not by type
- Use index files for public APIs
- Prefix test files with the source file name

```
// BAD
src/
  components/
    UserService.tsx
    UserService.test.tsx

// GOOD
src/
  features/
    user/
      user-service.ts
      user-service.test.ts
      user-card.tsx
```

## File Organization

### Import Order
```typescript
// 1. External packages
import React from 'react';
import { z } from 'zod';

// 2. Internal packages (monorepo)
import { Button } from '@ui/button';

// 3. Absolute imports (config, utils)
import { config } from '@/config';
import { logger } from '@/utils/logger';

// 4. Relative imports
import { UserCard } from './user-card';
import type { User } from './types';
```

### Export Style
```typescript
// Named exports preferred
export function createUser(data: CreateUserInput): User { }
export const MAX_RETRIES = 3;

// Default exports only for page components in Next.js
export default function UserPage() { }
```

## Module Patterns

### File Structure
```typescript
// 1. Imports
// 2. Constants
// 3. Types/Interfaces
// 4. Helper functions (private)
// 5. Main exports
// 6. Side effects (if any)
```

### Function Size
- Maximum 30 lines per function
- Maximum 3 parameters (use objects for more)
- Single responsibility per function

```typescript
// BAD
function processUser(name: string, email: string, age: number, role: string, department: string) {
  // 100 lines of code
}

// GOOD
function processUser(input: ProcessUserInput): Result {
  const user = createUser(input);
  const validated = validateUser(user);
  return persistUser(validated);
}
```

## Error Handling Standards

### Error Types
```typescript
// Use custom error classes
class AppError extends Error {
  constructor(
    message: string,
    public code: string,
    public statusCode: number = 500,
    public isOperational: boolean = true
  ) {
    super(message);
    this.name = this.constructor.name;
  }
}

class NotFoundError extends AppError {
  constructor(resource: string) {
    super(`${resource} not found`, 'NOT_FOUND', 404);
  }
}
```

### Error Handling Pattern
```typescript
// Always handle errors at system boundaries
async function handler(req: Request): Promise<Response> {
  try {
    const input = validateInput(req.body);
    const result = await service.process(input);
    return Response.json(result);
  } catch (error) {
    if (error instanceof AppError && error.isOperational) {
      return Response.json({ error: error.message }, { status: error.statusCode });
    }
    logger.error('Unhandled error', { error });
    return Response.json({ error: 'Internal server error' }, { status: 500 });
  }
}
```

## Type Safety Standards

### TypeScript Configuration
```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "exactOptionalPropertyTypes": true
  }
}
```

### Type Patterns
```typescript
// Use discriminated unions for state
type RequestState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: Error };

// Use branded types for IDs
type UserId = string & { readonly __brand: 'UserId' };
type OrderId = string & { readonly __brand: 'OrderId' };

// Use const assertions for enums
const ROLES = ['admin', 'user', 'guest'] as const;
type Role = (typeof ROLES)[number];
```

## Comment Standards

### When to Comment
```typescript
// GOOD: Explains WHY
// We use a 30-second timeout because the legacy API
// occasionally takes up to 25s under load
const TIMEOUT = 30_000;

// BAD: Explains WHAT
// Set timeout to 30 seconds
const TIMEOUT = 30_000;
```

### Documentation Comments
```typescript
/**
 * Processes a user registration request.
 *
 * @param input - Validated registration data
 * @returns Created user with generated ID
 * @throws {ConflictError} If email already exists
 */
async function registerUser(input: RegistrationInput): Promise<User> {
  // implementation
}
```

## Code Quality Metrics

### Targets
- Cyclomatic complexity: < 10 per function
- Function length: < 30 lines
- File length: < 300 lines
- Test coverage: > 80% for business logic
- TypeScript strictness: enabled

### Enforcement
- ESLint with strict rules
- Prettier for formatting
- TypeScript strict mode
- Pre-commit hooks
- CI/CD checks

## Common Mistakes

1. **Using `any`** — Always define proper types
2. **Magic numbers** — Extract to named constants
3. **Deep nesting** — Use early returns
4. **Long parameter lists** — Use options objects
5. **Inconsistent naming** — Follow conventions strictly
6. **Dead code** — Remove immediately
7. **Commented code** — Delete it, use git history
8. **Console.log in code** — Use proper logging

## References

- TypeScript Style Guide
- Airbnb JavaScript Style Guide
- Google TypeScript Style Guide
- Effective TypeScript by Dan Vanderkam
