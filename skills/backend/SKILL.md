# Backend Skills

## Backend Engineering Skills Collection

---

## Purpose

Provide specialized skills for backend engineering tasks including API design, authentication, database operations, and server management.

## Skills

### API Design Skill

```
Purpose: Design RESTful, GraphQL, and tRPC APIs
Thinking Model: Resource-oriented, consistent, documented
Workflow: 1. Identify resources 2. Define endpoints 3. Design schemas 4. Document
Rules: Follow conventions, version APIs, handle errors properly
Checklist: Naming, status codes, pagination, validation
Decision Tree: REST vs GraphQL vs tRPC based on use case
Anti-Patterns: Inconsistent naming, no versioning, no docs
References: OpenAPI, GraphQL Best Practices, tRPC Docs
```

### Authentication Skill

```
Purpose: Implement secure authentication systems
Thinking Model: Security-first, defense in depth
Workflow: 1. Choose method 2. Implement 3. Test 4. Monitor
Rules: Never roll your own, use established libraries, hash passwords
Checklist: JWT, sessions, MFA, OAuth, RBAC
Decision Tree: JWT vs Session vs OAuth based on requirements
Anti-Patterns: Weak passwords, no MFA, storing secrets in code
References: OWASP Auth Cheat Sheet, NIST 800-63b
```

### Database Skill

```
Purpose: Design and optimize database schemas and queries
Thinking Model: Data integrity first, performance second
Workflow: 1. Design schema 2. Create indexes 3. Optimize queries 4. Monitor
Rules: Normalize first, index strategically, avoid N+1
Checklist: Constraints, indexes, migrations, backups
Decision Tree: PostgreSQL vs MongoDB vs SQLite based on data model
Anti-Patterns: Missing indexes, N+1 queries, no migrations
References: PostgreSQL Docs, Prisma Docs, Drizzle Docs
```

### Error Handling Skill

```
Purpose: Implement comprehensive error handling
Thinking Model: Errors are expected, handle gracefully
Workflow: 1. Classify errors 2. Handle at boundaries 3. Log meaningfully 4. Recover
Rules: Operational vs programmer errors, fail fast, fail gracefully
Checklist: Try-catch, error types, logging, recovery
Decision Tree: Retry vs fallback vs circuit breaker based on error type
Anti-Patterns: Swallowing errors, generic messages, no logging
References: Error Handling Best Practices, Node.js Error Guide
```

### Caching Skill

```
Purpose: Implement effective caching strategies
Thinking Model: Cache what changes rarely, invalidate correctly
Workflow: 1. Identify cacheable data 2. Choose strategy 3. Implement 4. Monitor
Rules: TTL-based, event-based, or write-through based on needs
Checklist: Cache keys, TTL, invalidation, monitoring
Decision Tree: Redis vs in-memory vs CDN based on distribution needs
Anti-Patterns: Over-caching, no invalidation, cache stampede
References: Redis Docs, HTTP Caching, Cache-Control
```

## Common Backend Patterns

### Repository Pattern

```typescript
interface UserRepository {
  findById(id: string): Promise<User | null>;
  findByEmail(email: string): Promise<User | null>;
  create(data: CreateUserInput): Promise<User>;
  update(id: string, data: UpdateUserInput): Promise<User>;
  delete(id: string): Promise<void>;
}

class PrismaUserRepository implements UserRepository {
  async findById(id: string): Promise<User | null> {
    return this.prisma.user.findUnique({ where: { id } });
  }
  // ... implementation
}
```

### Service Layer Pattern

```typescript
class UserService {
  constructor(private userRepo: UserRepository) {}

  async createUser(input: CreateUserInput): Promise<User> {
    const existing = await this.userRepo.findByEmail(input.email);
    if (existing) throw new ConflictError('Email exists');
    return this.userRepo.create(input);
  }
}
```

### Controller Pattern

```typescript
class UserController {
  constructor(private userService: UserService) {}

  async create(req: Request, res: Response) {
    try {
      const user = await this.userService.createUser(req.body);
      res.status(201).json(user);
    } catch (error) {
      if (error instanceof AppError) {
        res.status(error.statusCode).json({ error: error.message });
      } else {
        res.status(500).json({ error: 'Internal server error' });
      }
    }
  }
}
```

## References

- Node.js Best Practices
- Fastify Documentation
- NestJS Documentation
- Express Documentation
