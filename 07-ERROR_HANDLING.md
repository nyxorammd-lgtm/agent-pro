# ERROR HANDLING

## Comprehensive Error Handling Guide

---

## Purpose

Define how to handle errors systematically across all layers of an application. Proper error handling prevents crashes, provides useful debugging information, and maintains system stability.

## Scope

All error handling in frontend, backend, database, and infrastructure layers.

## Core Principles

1. **Errors are expected** — Design for failure, not success
2. **Fail fast** — Detect errors as early as possible
3. **Fail gracefully** — Degrade functionality rather than crash
4. **Log meaningfully** — Every error should be traceable
5. **Recover automatically** — Retry, fallback, circuit break

## Error Classification

```
❌ NEVER DO THIS:
try {
  const result = await riskyOperation();
  return result;
} catch (error) {
  console.log(error);  // Just logs, no recovery
  return null;         // Caller doesn't know what happened
}

✅ ALWAYS DO THIS:
try {
  const result = await riskyOperation();
  return result;
} catch (error) {
  if (error instanceof AppError && error.isOperational) {
    logger.warn('Operation failed', { error, context });
    return fallbackResult();  // Graceful degradation
  }
  logger.error('Unexpected error', { error });
  throw error;  // Re-throw programmer errors
}

WHY: Operational errors need graceful handling, programmer errors need fixing
```

### Operational vs Programmer Errors

```typescript
// OPERATIONAL: Expected failures that happen in production
// - Network timeouts
// - Invalid user input
// - Resource not found
// - Rate limiting
// - Database connection issues

// PROGRAMMER: Bugs that indicate code defects
// - Type errors
// - Null reference errors
// - Logic errors
// - Unhandled promise rejections

// Strategy: Operational errors → handle gracefully
//           Programmer errors → fix immediately
```

### Error Severity Levels

```typescript
enum ErrorSeverity {
  CRITICAL = 'critical',   // System is down, immediate action needed
  HIGH = 'high',           // Major feature broken
  MEDIUM = 'medium',       // Feature degraded
  LOW = 'low',             // Minor issue
  INFO = 'info',           // Expected condition
}
```

## Error Handling Patterns

### 1. Try-Catch Pattern

```typescript
// Basic try-catch
try {
  const result = await riskyOperation();
  return result;
} catch (error) {
  logger.error('Operation failed', { error, context });
  return defaultValue;
}

// With specific error types
try {
  const user = await db.user.findUnique({ where: { id } });
  if (!user) throw new NotFoundError('User');
  return user;
} catch (error) {
  if (error instanceof PrismaClientKnownRequestError) {
    if (error.code === 'P2025') {
      throw new NotFoundError('User');
    }
    throw new DatabaseError(error.message);
  }
  throw error;
}
```

### 2. Result Type Pattern

```typescript
// For functions that can fail
type Result<T, E = Error> =
  | { success: true; data: T }
  | { success: false; error: E };

async function fetchUser(id: string): Promise<Result<User, ApiError>> {
  try {
    const response = await fetch(`/api/users/${id}`);
    if (!response.ok) {
      return { success: false, error: new ApiError(response.statusText) };
    }
    const data = await response.json();
    return { success: true, data };
  } catch (error) {
    return { success: false, error: new ApiError('Network error') };
  }
}

// Usage
const result = await fetchUser('123');
if (result.success) {
  console.log(result.data.name); // TypeScript knows this is User
} else {
  console.error(result.error.message);
}
```

### 3. Error Boundary Pattern (React)

```typescript
import { Component, type ReactNode } from 'react';

interface ErrorBoundaryProps {
  children: ReactNode;
  fallback: ReactNode;
}

interface ErrorBoundaryState {
  hasError: boolean;
  error: Error | null;
}

export class ErrorBoundary extends Component<ErrorBoundaryProps, ErrorBoundaryState> {
  state: ErrorBoundaryState = { hasError: false, error: null };

  static getDerivedStateFromError(error: Error): ErrorBoundaryState {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    logger.error('React error boundary caught', { error, errorInfo });
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback;
    }
    return this.props.children;
  }
}
```

### 4. Retry Pattern

```typescript
async function withRetry<T>(
  fn: () => Promise<T>,
  options: { maxRetries: number; delay: number; backoff: number } = {
    maxRetries: 3,
    delay: 1000,
    backoff: 2,
  }
): Promise<T> {
  let lastError: Error;
  for (let attempt = 0; attempt <= options.maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error) {
      lastError = error as Error;
      if (attempt < options.maxRetries) {
        await sleep(options.delay * Math.pow(options.backoff, attempt));
      }
    }
  }
  throw lastError!;
}
```

### 5. Circuit Breaker Pattern

```typescript
class CircuitBreaker {
  private failures = 0;
  private lastFailureTime = 0;
  private state: 'closed' | 'open' | 'half-open' = 'closed';

  constructor(
    private threshold: number = 5,
    private resetTimeout: number = 30000
  ) {}

  async call<T>(fn: () => Promise<T>): Promise<T> {
    if (this.state === 'open') {
      if (Date.now() - this.lastFailureTime > this.resetTimeout) {
        this.state = 'half-open';
      } else {
        throw new CircuitBreakerOpenError();
      }
    }

    try {
      const result = await fn();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }

  private onSuccess() {
    this.failures = 0;
    this.state = 'closed';
  }

  private onFailure() {
    this.failures++;
    this.lastFailureTime = Date.now();
    if (this.failures >= this.threshold) {
      this.state = 'open';
    }
  }
}
```

### 6. Graceful Degradation Pattern

```typescript
async function getUserProfile(userId: string): Promise<UserProfile> {
  const [user, preferences, activity] = await Promise.allSettled([
    fetchUser(userId),
    fetchPreferences(userId),
    fetchActivity(userId),
  ]);

  return {
    user: user.status === 'fulfilled' ? user.value : null,
    preferences: preferences.status === 'fulfilled' ? preferences.value : defaultPreferences(),
    activity: activity.status === 'fulfilled' ? activity.value : [],
  };
}
```

## Layered Error Handling

### Controller Layer
```typescript
// Catch all errors, return proper HTTP responses
app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
  if (err instanceof AppError && err.isOperational) {
    res.status(err.statusCode).json({ error: err.message });
  } else {
    logger.error('Unhandled error', { error: err });
    res.status(500).json({ error: 'Internal server error' });
  }
});
```

### Service Layer
```typescript
// Throw operational errors, let controller handle
async function createUser(input: CreateUserInput): Promise<User> {
  const existing = await db.user.findUnique({ where: { email: input.email } });
  if (existing) {
    throw new ConflictError('Email already registered');
  }
  return db.user.create({ data: input });
}
```

### Data Layer
```typescript
// Convert database errors to domain errors
async function findUser(id: string): Promise<User> {
  const user = await db.user.findUnique({ where: { id } });
  if (!user) {
    throw new NotFoundError('User');
  }
  return user;
}
```

## Logging Errors

```typescript
// Always include context
logger.error('Payment processing failed', {
  error: error.message,
  stack: error.stack,
  userId,
  orderId,
  amount,
  timestamp: new Date().toISOString(),
});

// Never log sensitive data
logger.error('Auth failed', {
  email: user.email, // OK
  password: '***',   // NEVER log actual password
  token: '***',      // NEVER log actual token
});
```

## Common Mistakes

1. **Swallowing errors** — `catch {}` with no action
2. **Generic error messages** — "Something went wrong"
3. **Logging and re-throwing** — Pick one, not both
4. **Not cleaning up resources** — Use finally blocks
5. **Ignoring promise rejections** — Always handle or await
6. **Throwing non-Error objects** — Always throw Error instances
7. **Not classifying errors** — Operational vs programmer
8. **Missing error context** — Always include useful metadata

## Anti-Patterns

1. **Return null instead of throwing** — Loses error context
2. **Return error codes** — Use typed errors instead
3. **Catch-all without logging** — Silent failures hide bugs
4. **Nested try-catch** — Flatten with early returns
5. **Synchronous error handling in async code** — Use try-catch with await
6. **Ignoring type narrowing** — Always check error types

## References

- Node.js Error Handling Best Practices
- TypeScript Error Handling Patterns
- Error Handling in JavaScript (MDN)
- The Art of Graceful Degradation
