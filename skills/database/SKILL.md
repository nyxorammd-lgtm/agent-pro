# Database Skills

## Database Engineering Skills Collection

---

## Purpose

Provide specialized skills for database design, optimization, and management.

## Skills

### Schema Design Skill

```
Purpose: Design efficient database schemas
Thinking Model: Data integrity first, performance second
Workflow: 1. Identify entities 2. Define relationships 3. Create constraints 4. Optimize
Rules: Normalize first, denormalize for performance, use proper data types
Checklist: Tables, columns, constraints, indexes, relationships
Decision Tree: Based on data model and access patterns
Anti-Patterns: Missing constraints, wrong data types, no indexes
References: PostgreSQL Docs, Database Design Best Practices
```

### Query Optimization Skill

```
Purpose: Optimize database queries for performance
Thinking Model: Measure first, optimize bottlenecks
Workflow: 1. Profile queries 2. Identify slow queries 3. Optimize 4. Verify
Rules: Use indexes, avoid N+1, analyze query plans
Checklist: EXPLAIN ANALYZE, index usage, query plans
Decision Tree: Based on query type and data volume
Anti-Patterns: N+1 queries, missing indexes, SELECT *
References: PostgreSQL Performance, Use The Index Luke
```

### Migration Skill

```
Purpose: Manage database schema changes safely
Thinking Model: Migrations are code, version control them
Workflow: 1. Design change 2. Create migration 3. Test 4. Deploy
Rules: Backward compatible, test migrations, rollback capability
Checklist: Forward migration, rollback, data integrity, testing
Decision Tree: Based on change type and risk level
Anti-Patterns: No rollback, breaking changes, no testing
References: Prisma Migrations, Drizzle Migrations
```

### Caching Skill

```
Purpose: Implement effective database caching
Thinking Model: Cache what's read frequently, invalidate correctly
Workflow: 1. Identify cacheable queries 2. Choose strategy 3. Implement 4. Monitor
Rules: TTL-based, write-through, or write-behind based on needs
Checklist: Cache keys, TTL, invalidation, monitoring
Decision Tree: Based on read/write ratio and consistency needs
Anti-Patterns: Over-caching, no invalidation, cache stampede
References: Redis Docs, Caching Strategies
```

## Common Database Patterns

### Repository Pattern

```typescript
interface UserRepository {
  findById(id: string): Promise<User | null>;
  create(data: CreateUserInput): Promise<User>;
  update(id: string, data: UpdateUserInput): Promise<User>;
  delete(id: string): Promise<void>;
}
```

### Unit of Work Pattern

```typescript
async function transferFunds(fromId: string, toId: string, amount: number) {
  return prisma.$transaction(async (tx) => {
    await tx.account.update({
      where: { id: fromId },
      data: { balance: { decrement: amount } },
    });
    await tx.account.update({
      where: { id: toId },
      data: { balance: { increment: amount } },
    });
  });
}
```

### Active Record Pattern

```typescript
class User {
  constructor(public id: string, public email: string) {}

  static async find(id: string): Promise<User | null> {
    return prisma.user.findUnique({ where: { id } });
  }

  async save(): Promise<void> {
    await prisma.user.update({
      where: { id: this.id },
      data: { email: this.email },
    });
  }
}
```

## References

- PostgreSQL Documentation
- Prisma Documentation
- Drizzle ORM Documentation
- SQL Performance Explained
