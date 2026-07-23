# DESIGN PATTERNS

## Software Design Patterns Catalog

---

## Purpose

Define design patterns with real-world examples, when to use each, and when NOT to use them. Patterns are tools, not rules.

## Scope

All design patterns applicable to TypeScript/Node.js projects.

## Core Principles

1. **Patterns solve problems, not follow fashions** — Use when needed
2. **Simple is better than pattern** — Don't force patterns where they're not needed
3. **Understand the problem before applying the pattern** — Context matters
4. **Patterns evolve** — Modern languages have built-in solutions

## Creational Patterns

### Factory Pattern
```typescript
// When object creation logic is complex
interface Notification {
  send(message: string): void;
}

class EmailNotification implements Notification {
  send(message: string) { /* send email */ }
}

class SlackNotification implements Notification {
  send(message: string) { /* send slack */ }
}

class NotificationFactory {
  static create(type: 'email' | 'slack'): Notification {
    switch (type) {
      case 'email': return new EmailNotification();
      case 'slack': return new SlackNotification();
      default: throw new Error(`Unknown type: ${type}`);
    }
  }
}
```
**When**: Multiple similar objects with different configurations
**Anti-pattern**: When you only have one type (over-engineering)

### Builder Pattern
```typescript
// When object construction has many optional parameters
class QueryBuilder {
  private table: string = '';
  private conditions: string[] = [];
  private orderBy: string = '';
  private limit: number = 100;

  from(table: string) { this.table = table; return this; }
  where(condition: string) { this.conditions.push(condition); return this; }
  order(field: string) { this.orderBy = field; return this; }
  take(n: number) { this.limit = n; return this; }

  build(): string {
    let query = `SELECT * FROM ${this.table}`;
    if (this.conditions.length) query += ` WHERE ${this.conditions.join(' AND ')}`;
    if (this.orderBy) query += ` ORDER BY ${this.orderBy}`;
    query += ` LIMIT ${this.limit}`;
    return query;
  }
}
```
**When**: Complex construction with many optional parameters
**Anti-pattern**: Simple objects with few properties

### Singleton Pattern
```typescript
// When exactly one instance is needed
class DatabaseConnection {
  private static instance: DatabaseConnection;

  private constructor() {}

  static getInstance(): DatabaseConnection {
    if (!DatabaseConnection.instance) {
      DatabaseConnection.instance = new DatabaseConnection();
    }
    return DatabaseConnection.instance;
  }
}
```
**When**: Database connections, configuration, logging
**Anti-pattern**: When dependency injection works better (most cases)

## Structural Patterns

### Adapter Pattern
```typescript
// When you need to interface with incompatible APIs
interface OldPaymentGateway {
  processPayment(amount: number, card: string): Promise<boolean>;
}

interface NewPaymentGateway {
  charge(params: { amount: number; cardNumber: string; currency: string }): Promise<{ success: boolean; id: string }>;
}

class PaymentAdapter implements NewPaymentGateway {
  constructor(private oldGateway: OldPaymentGateway) {}

  async charge(params: { amount: number; cardNumber: string; currency: string }) {
    const result = await this.oldGateway.processPayment(params.amount, params.cardNumber);
    return { success: result, id: generateId() };
  }
}
```
**When**: Integrating with legacy systems or third-party APIs
**Anti-pattern**: When you control both sides of the interface

### Decorator Pattern
```typescript
// When you need to add behavior to objects dynamically
interface DataFetcher {
  fetch(url: string): Promise<Response>;
}

class BaseFetcher implements DataFetcher {
  async fetch(url: string) { return fetch(url); }
}

class CachingFetcher implements DataFetcher {
  private cache = new Map<string, Response>();

  constructor(private inner: DataFetcher) {}

  async fetch(url: string) {
    if (this.cache.has(url)) return this.cache.get(url)!;
    const response = await this.inner.fetch(url);
    this.cache.set(url, response);
    return response;
  }
}

class LoggingFetcher implements DataFetcher {
  constructor(private inner: DataFetcher) {}

  async fetch(url: string) {
    console.log(`Fetching: ${url}`);
    const start = Date.now();
    const response = await this.inner.fetch(url);
    console.log(`Fetched in ${Date.now() - start}ms`);
    return response;
  }
}

// Compose: Logging → Caching → Base
const fetcher = new LoggingFetcher(new CachingFetcher(new BaseFetcher()));
```
**When**: Adding cross-cutting concerns (logging, caching, auth)
**Anti-pattern**: When inheritance works simpler

## Behavioral Patterns

### Strategy Pattern
```typescript
// When you need to swap algorithms at runtime
interface SortStrategy<T> {
  sort(items: T[]): T[];
}

class QuickSort<T> implements SortStrategy<T> {
  sort(items: T[]) { /* quicksort */ return items; }
}

class MergeSort<T> implements SortStrategy<T> {
  sort(items: T[]) { /* mergesort */ return items; }
}

class DataProcessor<T> {
  constructor(private sortStrategy: SortStrategy<T>) {}

  process(data: T[]): T[] {
    return this.sortStrategy.sort(data);
  }

  setStrategy(strategy: SortStrategy<T>) {
    this.sortStrategy = strategy;
  }
}
```
**When**: Multiple algorithms for the same task, runtime switching
**Anti-pattern**: When there's only one algorithm

### Observer Pattern
```typescript
// When objects need to react to events
type EventHandler<T> = (data: T) => void;

class EventEmitter<T = void> {
  private handlers = new Map<string, EventHandler<T>[]>();

  on(event: string, handler: EventHandler<T>) {
    const handlers = this.handlers.get(event) || [];
    handlers.push(handler);
    this.handlers.set(event, handlers);
  }

  emit(event: string, data: T) {
    const handlers = this.handlers.get(event) || [];
    handlers.forEach(h => h(data));
  }
}
```
**When**: Event-driven systems, decoupled communication
**Anti-pattern**: When direct calls work fine

### Command Pattern
```typescript
// When you need to encapsulate operations for undo/redo/queue
interface Command {
  execute(): void;
  undo(): void;
}

class InsertTextCommand implements Command {
  constructor(
    private editor: Editor,
    private position: number,
    private text: string,
  ) {}

  execute() {
    this.editor.insertText(this.position, this.text);
  }

  undo() {
    this.editor.deleteText(this.position, this.text.length);
  }
}

class CommandHistory {
  private history: Command[] = [];

  execute(command: Command) {
    command.execute();
    this.history.push(command);
  }

  undo() {
    const command = this.history.pop();
    command?.undo();
  }
}
```
**When**: Undo/redo, command queuing, macro recording
**Anti-pattern**: When operations are simple and don't need history

## Anti-Patterns as Patterns

### God Object
```typescript
// BAD: Class doing everything
class AppManager {
  handleUsers() { /* ... */ }
  handleOrders() { /* ... */ }
  handlePayments() { /* ... */ }
  sendEmails() { /* ... */ }
  generateReports() { /* ... */ }
}

// GOOD: Single Responsibility
class UserService { /* ... */ }
class OrderService { /* ... */ }
class PaymentService { /* ... */ }
class EmailService { /* ... */ }
class ReportService { /* ... */ }
```

### Spaghetti Code → Clean Code
```typescript
// BAD
function processOrder(order) {
  if (order.items.length > 0) {
    for (let i = 0; i < order.items.length; i++) {
      if (order.items[i].quantity > 0) {
        // 100 lines of nested logic
      }
    }
  }
}

// GOOD
function processOrder(order: Order): void {
  if (order.isEmpty()) return;
  order.validItems().forEach(item => this.processItem(item));
}
```

## References

- Design Patterns by GoF
- Head First Design Patterns
- Refactoring by Martin Fowler
- Pattern Patterns by Russ Olsen
