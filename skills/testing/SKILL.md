# Testing Skills

## Testing Skills Collection

---

## Purpose

Provide specialized skills for testing including unit testing, integration testing, E2E testing, and test strategy.

## Skills

### Unit Testing Skill

```
Purpose: Write effective unit tests
Thinking Model: Test behavior, not implementation
Workflow: 1. Understand requirements 2. Write tests 3. Implement 4. Refactor
Rules: Fast, isolated, readable, maintainable
Checklist: Coverage, edge cases, error cases, mocking
Decision Tree: Based on code complexity and risk level
Anti-Patterns: Testing implementation, slow tests, flaky tests
References: Vitest, Jest, Testing Library
```

### Integration Testing Skill

```
Purpose: Test component interactions
Thinking Model: Test the contracts between components
Workflow: 1. Identify integration points 2. Write tests 3. Verify 4. Automate
Rules: Use real dependencies when possible, mock external services
Checklist: API contracts, database interactions, service integration
Decision Tree: Based on integration complexity and dependencies
Anti-Patterns: Over-mocking, testing in production, slow tests
References: Supertest, Testing Library, Integration Testing Best Practices
```

### E2E Testing Skill

```
Purpose: Test complete user flows
Thinking Model: Test what users actually do
Workflow: 1. Identify critical paths 2. Write tests 3. Automate 4. Maintain
Rules: Test critical paths, use page objects, handle flakiness
Checklist: Critical flows, cross-browser, mobile, accessibility
Decision Tree: Based on user flow criticality and maintenance cost
Anti-Patterns: Testing everything, slow tests, flaky tests
References: Playwright, Cypress, E2E Testing Best Practices
```

### Test Strategy Skill

```
Purpose: Define comprehensive test strategy
Thinking Model: Test pyramid, risk-based testing
Workflow: 1. Analyze risk 2. Define strategy 3. Implement 4. Measure
Rules: Test pyramid, risk-based, automation first
Checklist: Unit, integration, E2E, performance, security
Decision Tree: Based on project type and team expertise
Anti-Patterns: Testing everything, no strategy, manual testing
References: Test Pyramid, Testing Trophy, Risk-Based Testing
```

## Common Testing Patterns

### Arrange-Act-Assert

```typescript
it('should calculate total correctly', () => {
  // Arrange
  const items = [
    { price: 10, quantity: 2 },
    { price: 20, quantity: 1 },
  ];

  // Act
  const total = calculateTotal(items);

  // Assert
  expect(total).toBe(40);
});
```

### Given-When-Then

```typescript
describe('User registration', () => {
  it('should register a new user', () => {
    // Given
    const input = { email: 'test@example.com', name: 'Test' };

    // When
    const result = registerUser(input);

    // Then
    expect(result).toMatchObject({ email: 'test@example.com' });
  });
});
```

### Page Object Pattern

```typescript
class LoginPage {
  constructor(private page: Page) {}

  async login(email: string, password: string) {
    await this.page.fill('[data-testid="email"]', email);
    await this.page.fill('[data-testid="password"]', password);
    await this.page.click('[data-testid="submit"]');
  }

  async getError() {
    return this.page.textContent('[data-testid="error"]');
  }
}
```

## References

- Vitest Documentation
- Jest Documentation
- Playwright Documentation
- Testing Library
