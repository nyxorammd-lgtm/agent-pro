# TESTING

## Testing Methodology Guide

---

## Purpose

Define testing methodology, frameworks, and best practices for Vitest, Jest, Playwright, Cypress, and Supertest. Testing is not optional — it's the safety net that allows confident development.

## Scope

All testing practices.

## Core Principles

1. **Test behavior, not implementation** — Tests should survive refactoring
2. **Fast feedback** — Tests should run quickly
3. **Isolated tests** — Tests don't depend on each other
4. **Readable tests** — Tests document expected behavior
5. **Maintainable tests** — Tests should be easy to update

## Test Types

```
Unit Tests
├── Test individual functions/components in isolation
├── Fast, cheap, numerous
├── Mock external dependencies
└── Target: 80%+ coverage for business logic

Integration Tests
├── Test interactions between components
├── May use real databases/APIs
├── Verify component integration
└── Target: Critical paths covered

End-to-End Tests
├── Test complete user flows
├── Use real browser
├── Slowest, most expensive
└── Target: Critical user journeys

Visual Regression Tests
├── Capture screenshots
├── Compare with baseline
├── Detect visual changes
└── Target: UI components
```

## Unit Testing (Vitest/Jest)

### Setup

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./tests/setup.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      exclude: ['node_modules/', 'tests/'],
    },
  },
});
```

### Writing Unit Tests

```typescript
// math.test.ts
import { describe, it, expect } from 'vitest';
import { add, subtract, multiply } from './math';

describe('math', () => {
  describe('add', () => {
    it('should add two positive numbers', () => {
      expect(add(2, 3)).toBe(5);
    });

    it('should handle negative numbers', () => {
      expect(add(-1, -2)).toBe(-3);
    });

    it('should handle zero', () => {
      expect(add(5, 0)).toBe(5);
    });
  });

  describe('subtract', () => {
    it('should subtract two numbers', () => {
      expect(subtract(5, 3)).toBe(2);
    });
  });
});
```

### React Component Testing

```typescript
// UserCard.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { UserCard } from './UserCard';

describe('UserCard', () => {
  const mockUser = { id: '1', name: 'John', email: 'john@example.com' };

  it('should render user name', () => {
    render(<UserCard user={mockUser} onSelect={() => {}} />);
    expect(screen.getByText('John')).toBeInTheDocument();
  });

  it('should call onSelect when clicked', () => {
    const onSelect = vi.fn();
    render(<UserCard user={mockUser} onSelect={onSelect} />);
    fireEvent.click(screen.getByRole('button'));
    expect(onSelect).toHaveBeenCalledWith('1');
  });

  it('should show loading state', () => {
    render(<UserCard user={mockUser} onSelect={() => {}} loading />);
    expect(screen.getByText('Loading...')).toBeInTheDocument();
  });
});
```

### Mocking

```typescript
// Mocking functions
const mockFetch = vi.fn();
vi.stubGlobal('fetch', mockFetch);

// Mocking modules
vi.mock('./database', () => ({
  db: {
    user: {
      findUnique: vi.fn(),
      create: vi.fn(),
    },
  },
}));

// Mocking specific methods
const mockUser = {
  id: '1',
  name: 'John',
  email: 'john@example.com',
};
vi.mocked(db.user.findUnique).mockResolvedValue(mockUser);
```

## Integration Testing

### API Testing (Supertest)

```typescript
import request from 'supertest';
import { app } from './app';

describe('User API', () => {
  describe('POST /api/users', () => {
    it('should create a new user', async () => {
      const response = await request(app)
        .post('/api/users')
        .send({ email: 'test@example.com', name: 'Test User' })
        .expect(201);

      expect(response.body).toMatchObject({
        id: expect.any(String),
        email: 'test@example.com',
        name: 'Test User',
      });
    });

    it('should return 422 for invalid input', async () => {
      await request(app)
        .post('/api/users')
        .send({ email: 'invalid' })
        .expect(422);
    });
  });
});
```

### Database Testing

```typescript
import { db } from './database';
import { beforeEach, afterEach } from 'vitest';

beforeEach(async () => {
  await db.user.deleteMany();
});

afterEach(async () => {
  await db.$disconnect();
});

describe('UserRepository', () => {
  it('should create and retrieve a user', async () => {
    const created = await db.user.create({
      data: { email: 'test@example.com', name: 'Test' },
    });

    const found = await db.user.findUnique({ where: { id: created.id } });

    expect(found).toMatchObject({
      email: 'test@example.com',
      name: 'Test',
    });
  });
});
```

## End-to-End Testing (Playwright)

### Setup

```typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './tests/e2e',
  timeout: 30000,
  retries: 2,
  use: {
    baseURL: 'http://localhost:3000',
    headless: true,
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },
  projects: [
    { name: 'chromium', use: { browserName: 'chromium' } },
    { name: 'firefox', use: { browserName: 'firefox' } },
    { name: 'webkit', use: { browserName: 'webkit' } },
  ],
});
```

### Writing E2E Tests

```typescript
// login.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Login', () => {
  test('should login successfully', async ({ page }) => {
    await page.goto('/login');
    await page.fill('[data-testid="email"]', 'user@example.com');
    await page.fill('[data-testid="password"]', 'password123');
    await page.click('[data-testid="submit"]');

    await expect(page).toHaveURL('/dashboard');
    await expect(page.getByText('Welcome')).toBeVisible();
  });

  test('should show error for invalid credentials', async ({ page }) => {
    await page.goto('/login');
    await page.fill('[data-testid="email"]', 'wrong@example.com');
    await page.fill('[data-testid="password"]', 'wrongpassword');
    await page.click('[data-testid="submit"]');

    await expect(page.getByText('Invalid credentials')).toBeVisible();
  });

  test('should navigate to register page', async ({ page }) => {
    await page.goto('/login');
    await page.click('[data-testid="register-link"]');
    await expect(page).toHaveURL('/register');
  });
});
```

## Test Organization

```
tests/
├── unit/
│   ├── math.test.ts
│   ├── utils.test.ts
│   └── components/
│       └── UserCard.test.tsx
├── integration/
│   ├── api/
│   │   └── users.test.ts
│   └── database/
│       └── users.test.ts
├── e2e/
│   ├── login.spec.ts
│   ├── checkout.spec.ts
│   └── dashboard.spec.ts
└── setup.ts
```

## Common Mistakes

1. **Testing implementation** — Tests break on refactor
2. **Not enough edge cases** — Missing boundary tests
3. **Slow tests** — Developers skip running them
4. **Flaky tests** — Unreliable results
5. **No test isolation** — Tests depend on each other
6. **Testing too much** — 100% coverage isn't always needed
7. **Not testing errors** — Only testing happy path
8. **Ignoring test maintenance** — Tests become outdated

## Anti-Patterns

1. **Testing private methods** — Test public interface only
2. **Mocking everything** — Tests don't verify real behavior
3. **Test without assertions** — Tests that can't fail
4. **Copy-paste tests** — Duplicated test logic
5. **Testing framework code** — Testing React, not your code
6. **Ignoring flaky tests** — Flaky tests erode confidence
7. **No test documentation** — Tests that don't explain behavior
8. **Testing in production** — Use staging environments

## References

- Vitest Documentation
- Jest Documentation
- Playwright Documentation
- Testing Library
- Kent C. Dodds: Testing JavaScript
