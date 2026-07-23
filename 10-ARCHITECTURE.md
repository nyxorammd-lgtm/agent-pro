# ARCHITECTURE

## Software Architecture Patterns and Decision Framework

---

## Purpose

Define architectural patterns, their trade-offs, and when to use each. Architecture is the foundation that determines a system's ability to evolve, scale, and be maintained.

## Scope

All architectural decisions in software systems.

## Core Principles

1. **Architecture is decisions that are hard to change** — Choose carefully
2. **Separation of concerns** — Each module has one reason to change
3. **Single responsibility** — One class, one job
4. **Dependency inversion** — Depend on abstractions, not concretions
5. **Design for change** — Anticipate where the system will evolve

## Architecture Patterns

### 1. Layered Architecture (N-Tier)

```
┌─────────────────────────┐
│    Presentation Layer   │  UI, Controllers, API handlers
├─────────────────────────┤
│    Business Logic       │  Services, Use Cases, Domain
├─────────────────────────┤
│    Data Access Layer    │  Repositories, ORM, Database
├─────────────────────────┤
│    Infrastructure       │  External services, File system, Email
└─────────────────────────┘
```

**When to use**: Simple CRUD applications, small teams, rapid prototyping
**Trade-offs**: Simple to understand, but can become rigid; business logic may leak into presentation

```typescript
// Layered Architecture Example
// Presentation
app.post('/api/users', async (req, res) => {
  const input = CreateUserSchema.parse(req.body);
  const user = await createUser(input);
  res.json(user);
});

// Business Logic
async function createUser(input: CreateUserInput): Promise<User> {
  const existing = await userRepo.findByEmail(input.email);
  if (existing) throw new ConflictError('Email exists');
  return userRepo.create(input);
}

// Data Access
class UserRepository {
  async create(data: CreateUserInput): Promise<User> {
    return this.db.user.create({ data });
  }
}
```

### 2. Clean Architecture

```
┌──────────────────────────────────────┐
│           Frameworks & Drivers        │  Express, Prisma, React
├──────────────────────────────────────┤
│         Interface Adapters            │  Controllers, Gateways, Presenters
├──────────────────────────────────────┤
│         Application Business Rules    │  Use Cases
├──────────────────────────────────────┤
│         Enterprise Business Rules     │  Entities, Domain Models
└──────────────────────────────────────┘
Dependencies point inward. Inner layers know nothing of outer layers.
```

**When to use**: Complex business logic, long-lived systems, multiple interfaces
**Trade-offs**: High testability and flexibility, but more initial setup

```typescript
// Clean Architecture Example
// Enterprise Business Rules (Entities)
class User {
  constructor(
    public readonly id: UserId,
    public email: Email,
    public name: string,
  ) {}

  changeEmail(newEmail: Email): void {
    if (!newEmail.isValid()) throw new InvalidEmailError();
    this.email = newEmail;
  }
}

// Application Business Rules (Use Cases)
class ChangeUserEmail {
  constructor(private userRepo: UserRepository) {}

  async execute(userId: UserId, newEmail: Email): Promise<User> {
    const user = await this.userRepo.findById(userId);
    if (!user) throw new NotFoundError('User');
    user.changeEmail(newEmail);
    return this.userRepo.save(user);
  }
}

// Interface Adapters (Controllers)
class UserController {
  constructor(private changeEmail: ChangeUserEmail) {}

  async handle(req: Request): Promise<Response> {
    const { userId, email } = req.body;
    const user = await this.changeEmail.execute(userId, Email.create(email));
    return Response.json(user);
  }
}

// Frameworks & Drivers (Database)
class PrismaUserRepository implements UserRepository {
  async findById(id: UserId): Promise<User | null> {
    const data = await this.prisma.user.findUnique({ where: { id } });
    return data ? this.toDomain(data) : null;
  }
}
```

### 3. Domain-Driven Design (DDD)

```
┌─────────────────────────────────────────┐
│              Bounded Contexts            │
├─────────────────────────────────────────┤
│  Order Context  │  User Context  │ Inventory
├─────────────────────────────────────────┤
│  Aggregates, Entities, Value Objects     │
├─────────────────────────────────────────┤
│  Domain Events, Repositories, Services   │
└─────────────────────────────────────────┘
```

**When to use**: Complex domains, large teams, multiple subdomains
**Trade-offs**: Rich domain models, but requires deep domain knowledge

```typescript
// DDD Example
// Value Object
class Money {
  constructor(
    public readonly amount: number,
    public readonly currency: string,
  ) {
    if (amount < 0) throw new Error('Amount cannot be negative');
  }

  add(other: Money): Money {
    if (this.currency !== other.currency) throw new Error('Currency mismatch');
    return new Money(this.amount + other.amount, this.currency);
  }
}

// Aggregate
class Order {
  private items: OrderItem[] = [];
  private events: DomainEvent[] = [];

  addItem(product: Product, quantity: number): void {
    const item = new OrderItem(product.id, quantity, product.price);
    this.items.push(item);
    this.events.push(new ItemAddedEvent(this.id, product.id));
  }

  get total(): Money {
    return this.items.reduce(
      (sum, item) => sum.add(item.subtotal),
      new Money(0, 'USD'),
    );
  }
}
```

### 4. CQRS (Command Query Responsibility Segregation)

```
Commands (Write)              Queries (Read)
┌──────────────┐              ┌──────────────┐
│  Validate    │              │  Fetch       │
│  Process     │              │  Transform   │
│  Persist     │              │  Return      │
└──────┬───────┘              └──────┬───────┘
       │                             │
       ▼                             ▼
┌──────────────┐              ┌──────────────┐
│ Write DB     │──── Sync ───│ Read DB      │
│ (PostgreSQL) │              │ (Elasticsearch│
└──────────────┘              └──────────────┘
```

**When to use**: Complex read/write patterns, different optimization needs for reads vs writes
**Trade-offs**: Optimized for each operation, but adds complexity and eventual consistency

```typescript
// CQRS Example
// Command
class CreateOrderCommand {
  async execute(input: CreateOrderInput): Promise<OrderId> {
    const order = Order.create(input);
    await this.writeRepo.save(order);
    await this.eventBus.publish(new OrderCreatedEvent(order));
    return order.id;
  }
}

// Query
class GetOrderQuery {
  async execute(orderId: string): Promise<OrderView | null> {
    return this.readRepo.findById(orderId); // Optimized read model
  }
}
```

### 5. Hexagonal Architecture (Ports & Adapters)

```
┌──────────────────────────────────┐
│          Application Core         │
│  ┌──────────┐  ┌──────────┐     │
│  │  Ports    │  │  Domain  │     │
│  │ (Input)   │  │  Logic   │     │
│  └──────────┘  └──────────┘     │
└──────────────────────────────────┘
         ▲              ▲
    ┌────┴────┐    ┌────┴────┐
    │ Adapter │    │ Adapter │
    │ (HTTP)  │    │ (DB)    │
    └─────────┘    └─────────┘
```

**When to use**: Systems that need multiple interfaces, testability focus
**Trade-offs**: Excellent testability, but can be over-engineered for simple apps

### 6. Microservices

```
┌─────────┐  ┌─────────┐  ┌─────────┐
│ Service A│  │ Service B│  │ Service C│
│ (Users)  │  │ (Orders)│  │ (Payment)│
└────┬─────┘  └────┬─────┘  └────┬─────┘
     │              │              │
     └──────────────┼──────────────┘
                    │
              Message Bus / API Gateway
```

**When to use**: Large teams, independent scaling needs, different tech stacks per service
**Trade-offs**: Independent deployment, but adds operational complexity

## Decision Framework

```
Start
├── How complex is the domain?
│   ├── Simple → Layered Architecture
│   ├── Moderate → Clean Architecture
│   └── Complex → DDD
├── How many teams?
│   ├── 1-2 teams → Monolith
│   ├── 3-5 teams → Modular Monolith
│   └── 5+ teams → Microservices
├── How fast do you need to ship?
│   ├── ASAP → Layered + Simple
│   ├── Moderate → Clean Architecture
│   └── Long-term → DDD
└── What's the team's experience?
    ├── Junior → Layered or Clean
    ├── Mid-level → Clean or DDD
    └── Senior → Any pattern
```

## Anti-Patterns

1. **Big ball of mud** — No structure
2. **Golden hammer** — One pattern for everything
3. **Resume-driven architecture** — Choosing for career, not project
4. **Over-engineering** — More complexity than needed
5. **Under-engineering** — No structure at all
6. **Distributed monolith** — Microservices with tight coupling
7. **Spaghetti code** — No separation of concerns

## References

- Clean Architecture by Robert C. Martin
- Domain-Driven Design by Eric Evans
- Building Microservices by Sam Newman
- Patterns of Enterprise Application Architecture by Martin Fowler
- Software Architecture: The Hard Parts
