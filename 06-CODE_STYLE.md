# CODE STYLE

## Style Guidelines for TypeScript Projects

---

## Purpose

Define consistent code style rules for TypeScript, React, and Node.js projects. Style is about readability, not preference.

## Scope

All TypeScript code in frontend and backend projects.

## Formatting

### Prettier Configuration
```json
{
  "semi": true,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false,
  "bracketSpacing": true,
  "arrowParens": "always",
  "endOfLine": "lf"
}
```

### Indentation
- 2 spaces, no tabs
- Consistent across all files
- Nested objects: indent each level

### Line Length
- Maximum 100 characters
- Break long chains on separate lines
- One import per line when > 2 imports

```typescript
// BAD
import { Button, Card, Dialog, Input, Label, Select, Separator, Sheet, Tabs, Textarea, Tooltip } from '@ui';

// GOOD
import { Button } from '@ui/button';
import { Card } from '@ui/card';
import { Dialog } from '@ui/dialog';
```

## TypeScript Style

### Type Annotations
```typescript
// Explicit return types for exported functions
export function calculateTotal(items: CartItem[]): number {
  return items.reduce((sum, item) => sum + item.price * item.quantity, 0);
}

// Inference for internal functions
function formatCurrency(amount: number) {
  return `$${amount.toFixed(2)}`;
}
```

### Interface vs Type
```typescript
// Use interfaces for object shapes (extensible)
interface User {
  id: string;
  name: string;
  email: string;
}

// Use type for unions, intersections, and computed types
type Status = 'active' | 'inactive' | 'pending';
type UserWithRole = User & { role: Role };
```

### Enums vs Const
```typescript
// BAD: Traditional enum
enum Direction {
  Up = 'UP',
  Down = 'DOWN',
}

// GOOD: Const assertion
const Direction = {
  Up: 'UP',
  Down: 'DOWN',
} as const;
type Direction = (typeof Direction)[keyof typeof Direction];
```

## React Style

### Component Structure
```typescript
// 1. Imports
// 2. Types
// 3. Constants
// 4. Component
// 5. Sub-components
// 6. Hooks
// 7. Helpers
// 8. Export

import { useState } from 'react';
import { Button } from '@ui/button';

interface UserCardProps {
  user: User;
  onSelect: (userId: string) => void;
}

export function UserCard({ user, onSelect }: UserCardProps) {
  const [isSelected, setIsSelected] = useState(false);

  const handleClick = () => {
    setIsSelected(!isSelected);
    onSelect(user.id);
  };

  return (
    <div className="flex items-center gap-4">
      <span>{user.name}</span>
      <Button onClick={handleClick}>
        {isSelected ? 'Selected' : 'Select'}
      </Button>
    </div>
  );
}
```

### Hooks Rules
```typescript
// Custom hooks: prefix with 'use'
function useUserData(userId: string) {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetchUser(userId).then(setUser).finally(() => setLoading(false));
  }, [userId]);

  return { user, loading };
}

// Always call hooks at the top level
// Never call hooks conditionally
// Never call hooks in loops
```

## Node.js Style

### Async/Await
```typescript
// BAD: Callbacks
fs.readFile('file.txt', (err, data) => {
  if (err) throw err;
  processFile(data);
});

// BAD: .then chains
fetchUser(id)
  .then(user => user.email)
  .then(email => sendEmail(email))
  .catch(handleError);

// GOOD: async/await
async function handleRequest(id: string) {
  try {
    const user = await fetchUser(id);
    await sendEmail(user.email);
  } catch (error) {
    handleError(error);
  }
}
```

### Error Handling
```typescript
// Always handle errors in async functions
async function riskyOperation(): Promise<Result> {
  try {
    const data = await externalApi.call();
    return processData(data);
  } catch (error) {
    if (error instanceof ApiError) {
      logger.warn('API error', { code: error.code });
      return fallbackResult();
    }
    throw error; // Re-throw unexpected errors
  }
}
```

## CSS/Tailwind Style

### Class Ordering
```typescript
// Use consistent ordering: layout → positioning → spacing → typography → visual
className="flex items-center gap-4 p-4 text-sm font-medium text-gray-900 bg-white rounded-lg shadow"
```

### Responsive Design
```typescript
// Mobile-first approach
className="w-full md:w-1/2 lg:w-1/3"
```

## File Naming

```
components/
  user-card.tsx         # Component files: kebab-case
  user-card.test.tsx    # Test files: source name + .test
  user-card.stories.tsx # Story files: source name + .stories
lib/
  user-service.ts       # Service files: kebab-case
  user-service.test.ts  # Test files: source name + .test
types/
  user.ts               # Type files: kebab-case
  index.ts              # Barrel exports
```

## Common Style Mistakes

1. **Inconsistent quotes** — Always use single quotes
2. **Missing semicolons** — Always include semicolons
3. **Trailing commas** — Always include (except in function params)
4. **Inconsistent indentation** — Always 2 spaces
5. **Long lines** — Break at 100 characters
6. **Inconsistent naming** — Follow conventions strictly
7. **Mixed export styles** — Prefer named exports
8. **Unused imports** — Remove immediately

## References

- Prettier Documentation
- TypeScript Handbook
- Airbnb JavaScript Style Guide
- Google TypeScript Style Guide
