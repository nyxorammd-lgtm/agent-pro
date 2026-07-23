# TypeScript Configuration Patterns

## Purpose

Complete TypeScript configuration patterns for different project types. Copy these configs directly into your projects.

---

## Strict Mode Configuration (Recommended)

### tsconfig.json (Full Stack)

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "moduleResolution": "bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "exactOptionalPropertyTypes": true,
    "noPropertyAccessFromIndexSignature": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitOverride": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"],
      "@components/*": ["./src/components/*"],
      "@lib/*": ["./src/lib/*"],
      "@utils/*": ["./src/utils/*"],
      "@types/*": ["./src/types/*"]
    },
    "typeRoots": ["./node_modules/@types", "./src/types"]
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "**/*.test.ts", "**/*.spec.ts", "**/*.d.ts"]
}
```

### tsconfig.json (Backend Only)

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "CommonJS",
    "lib": ["ES2022"],
    "moduleResolution": "node",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "**/*.test.ts"]
}
```

### tsconfig.json (Frontend Only)

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "moduleResolution": "bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "jsx": "react-jsx",
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"],
      "@components/*": ["./src/components/*"],
      "@lib/*": ["./src/lib/*"],
      "@hooks/*": ["./src/hooks/*"]
    }
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "**/*.test.ts", "**/*.spec.ts"]
}
```

## Key Settings Explained

### Strict Mode Settings

```json
{
  "strict": true,                          // Enables all strict checks
  "noUncheckedIndexedAccess": true,        // Array/object indexing returns T | undefined
  "noImplicitReturns": true,               // Error if function doesn't return in all paths
  "noFallthroughCasesInSwitch": true,      // Error if switch case falls through
  "exactOptionalPropertyTypes": true,      // Distinguishes between undefined and missing
  "noPropertyAccessFromIndexSignature": true, // Forces bracket notation for index signatures
  "noUnusedLocals": true,                  // Error on unused variables
  "noUnusedParameters": true,              // Error on unused parameters
  "noImplicitOverride": true               // Requires override keyword
}
```

### Module Resolution

```json
{
  "moduleResolution": "bundler",    // For Vite/Webpack (recommended)
  "moduleResolution": "node",       // For CommonJS projects
  "moduleResolution": "nodenext",   // For Node.js ESM
  "moduleResolution": "bundler"     // For Next.js 13+
}
```

### Path Aliases

```json
{
  "paths": {
    "@/*": ["./src/*"],
    "@components/*": ["./src/components/*"],
    "@lib/*": ["./src/lib/*"],
    "@utils/*": ["./src/utils/*"],
    "@types/*": ["./src/types/*"],
    "@hooks/*": ["./src/hooks/*"],
    "@services/*": ["./src/services/*"],
    "@store/*": ["./src/store/*"]
  }
}
```

## Common TypeScript Patterns

### Branded Types

```typescript
type UserId = string & { readonly __brand: 'UserId' };
type OrderId = string & { readonly __brand: 'OrderId' };

function createUserId(id: string): UserId {
  return id as UserId;
}

function processUser(id: UserId) {
  // id is branded, can't pass OrderId here
}
```

### Discriminated Unions

```typescript
type RequestState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: Error };

function renderState(state: RequestState<User>) {
  switch (state.status) {
    case 'idle':
      return <div>Ready</div>;
    case 'loading':
      return <div>Loading...</div>;
    case 'success':
      return <div>{state.data.name}</div>;
    case 'error':
      return <div>{state.error.message}</div>;
  }
}
```

### Const Assertions

```typescript
const ROUTES = {
  HOME: '/',
  ABOUT: '/about',
  CONTACT: '/contact',
} as const;

type Route = (typeof ROUTES)[keyof typeof ROUTES];
// type Route = '/' | '/about' | '/contact'
```

### Template Literal Types

```typescript
type EventName = `on${Capitalize<'click' | 'focus' | 'blur'>}`;
// type EventName = 'onClick' | 'onFocus' | 'onBlur'

type CSSProperty = `${string}-${string}`;
```

### Utility Types

```typescript
// Partial - All properties optional
type PartialUser = Partial<User>;

// Required - All properties required
type RequiredUser = Required<User>;

// Pick - Select specific properties
type UserBasic = Pick<User, 'id' | 'name'>;

// Omit - Remove specific properties
type UserWithoutPassword = Omit<User, 'password'>;

// Record - Key-value mapping
type UserRoles = Record<string, ('admin' | 'user' | 'guest')[]>;

// Exclude - Remove types from union
type Status = 'active' | 'inactive' | 'pending';
type ActiveStatus = Exclude<Status, 'inactive'>;
// type ActiveStatus = 'active' | 'pending'

// Extract - Extract types from union
type ActiveStatus = Extract<Status, 'active' | 'pending'>;
// type ActiveStatus = 'active' | 'pending'

// ReturnType - Get function return type
type GetUserReturn = ReturnType<typeof getUser>;

// Parameters - Get function parameters
type GetUserParams = Parameters<typeof getUser>;
```

## ESLint TypeScript Rules

```json
{
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:@typescript-eslint/recommended-requiring-type-checking"
  ],
  "rules": {
    "@typescript-eslint/no-unused-vars": ["error", { "argsIgnorePattern": "^_" }],
    "@typescript-eslint/no-misused-promises": "error",
    "@typescript-eslint/strict-boolean-expressions": "error",
    "@typescript-eslint/no-floating-promises": "error",
    "@typescript-eslint/await-thenable": "error",
    "@typescript-eslint/no-unnecessary-type-assertion": "error",
    "@typescript-eslint/prefer-nullish-coalescing": "error",
    "@typescript-eslint/prefer-optional-chain": "error"
  }
}
```

## References

- TypeScript Handbook
- TypeScript Configuration Reference
- Matt Pocock's TypeScript Tips
- Total TypeScript
