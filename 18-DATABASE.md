# DATABASE

## Database Engineering Guide

---

## Purpose

Define database design, optimization, and management best practices for PostgreSQL, Prisma, Drizzle, Redis, SQLite, and MongoDB. Database is the foundation of data integrity and application performance.

## Scope

All database design, optimization, and operations.

## Core Principles

1. **Data integrity first** — Constraints protect data
2. **Index strategically** — Indexes speed reads, slow writes
3. **Normalize, then denormalize** — Start normalized, denormalize for performance
4. **Query efficiency** — Avoid N+1, use joins
5. **Backup regularly** — Test restores

## Schema Design

```
❌ NEVER DO THIS:
// N+1 query — fetches users, then queries posts for each user
const users = await db.user.findMany();
for (const user of users) {
  user.posts = await db.post.findMany({
    where: { userId: user.id },  // 100 users = 100 queries
  });
}

✅ ALWAYS DO THIS:
// Single query with join — fetches everything at once
const users = await db.user.findMany({
  include: { posts: true },  // 1 query, all data
});

WHY: N+1 queries cause performance disasters at scale (100 users = 101 queries vs 1 query)
```

### Naming Conventions

```
Tables: plural, snake_case (users, order_items)
Columns: singular, snake_case (created_at, user_id)
Primary keys: id (auto-increment or UUID)
Foreign keys: table_id (user_id, order_id)
Indexes: idx_table_column (idx_users_email)
Unique constraints: uq_table_column (uq_users_email)
```

### PostgreSQL Best Practices

```sql
-- Use UUIDs for public-facing IDs
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  email VARCHAR(255) NOT NULL UNIQUE,
  name VARCHAR(255) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Use proper data types
CREATE TABLE orders (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID NOT NULL REFERENCES users(id),
  total DECIMAL(10, 2) NOT NULL CHECK (total >= 0),
  status VARCHAR(20) NOT NULL DEFAULT 'pending'
    CHECK (status IN ('pending', 'confirmed', 'shipped', 'delivered')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Composite indexes for common queries
CREATE INDEX idx_orders_user_status ON orders(user_id, status);
CREATE INDEX idx_orders_created_at ON orders(created_at DESC);

-- Partial indexes for filtered queries
CREATE INDEX idx_orders_pending ON orders(created_at)
  WHERE status = 'pending';
```

### Indexing Strategy

```sql
-- Index selection rules
-- 1. WHERE clauses
CREATE INDEX idx_users_email ON users(email);

-- 2. JOIN conditions
CREATE INDEX idx_orders_user_id ON orders(user_id);

-- 3. ORDER BY clauses
CREATE INDEX idx_orders_created_at ON orders(created_at DESC);

-- 4. Composite indexes (most selective first)
CREATE INDEX idx_orders_user_status ON orders(user_id, status);

-- 5. Covering indexes (include all query columns)
CREATE INDEX idx_users_email_name ON users(email) INCLUDE (name);

-- Check index usage
SELECT indexname, idx_scan, idx_tup_read
FROM pg_stat_user_indexes
WHERE schemaname = 'public'
ORDER BY idx_scan DESC;
```

## ORM Patterns

### Prisma

```typescript
// Schema
model User {
  id        String   @id @default(uuid())
  email     String   @unique
  name      String
  orders    Order[]
  createdAt DateTime @default(now()) @map("created_at")
  updatedAt DateTime @updatedAt @map("updated_at")

  @@map("users")
}

// Queries with relations
const users = await prisma.user.findMany({
  include: {
    orders: {
      where: { status: 'confirmed' },
      orderBy: { createdAt: 'desc' },
      take: 10,
    },
  },
});

// Transactions
const result = await prisma.$transaction(async (tx) => {
  const user = await tx.user.create({ data: input });
  const order = await tx.order.create({
    data: { userId: user.id, total: 100 },
  });
  return { user, order };
});
```

### Drizzle

```typescript
// Schema
import { pgTable, uuid, varchar, timestamp, decimal } from 'drizzle-orm/pg-core';

export const users = pgTable('users', {
  id: uuid('id').defaultRandom().primaryKey(),
  email: varchar('email', { length: 255 }).notNull().unique(),
  name: varchar('name', { length: 255 }).notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
});

// Queries
const result = await db
  .select()
  .from(users)
  .where(eq(users.email, email))
  .limit(1);

// Joins
const ordersWithUsers = await db
  .select()
  .from(orders)
  .innerJoin(users, eq(orders.userId, users.id));
```

## Query Optimization

### N+1 Problem

```typescript
// BAD: N+1 query
const users = await prisma.user.findMany();
for (const user of users) {
  user.orders = await prisma.order.findMany({
    where: { userId: user.id },
  });
}

// GOOD: Single query with include
const users = await prisma.user.findMany({
  include: { orders: true },
});

// GOOD: Batch query
const userIds = users.map(u => u.id);
const orders = await prisma.order.findMany({
  where: { userId: { in: userIds } },
});
```

### Query Analysis

```sql
-- PostgreSQL query analysis
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT * FROM orders WHERE user_id = '123' AND status = 'pending';

-- Key metrics to look for:
-- Seq Scan → Needs index
-- Nested Loop → Could use join
-- Sort → Could use index
-- Hash Join → Usually OK for large datasets
```

## Redis Patterns

```typescript
import Redis from 'ioredis';

const redis = new Redis(process.env.REDIS_URL);

// Caching
async function getCachedUser(id: string): Promise<User | null> {
  const cached = await redis.get(`user:${id}`);
  if (cached) return JSON.parse(cached);

  const user = await db.user.findUnique({ where: { id } });
  if (user) {
    await redis.setex(`user:${id}`, 3600, JSON.stringify(user));
  }
  return user;
}

// Rate limiting
async function checkRateLimit(key: string, limit: number, window: number) {
  const current = await redis.incr(`ratelimit:${key}`);
  if (current === 1) {
    await redis.expire(`ratelimit:${key}`, window);
  }
  return current <= limit;
}
```

## Migration Strategies

```typescript
// Prisma migrations
npx prisma migrate dev --name add_user_table
npx prisma migrate deploy

// Rollback strategy
npx prisma migrate reset  // ⚠️ Destructive - drops and recreates

// Safe migration pattern
// 1. Add new column (nullable)
// 2. Backfill data
// 3. Add NOT NULL constraint
// 4. Remove old column
```

## Common Mistakes

1. **Missing indexes** — Queries scan entire table
2. **N+1 queries** — Too many database round trips
3. **No connection pooling** — Exhausts connections
4. **Missing constraints** — Data integrity violations
5. **Over-normalization** — Too many joins
6. **Under-normalization** — Data duplication
7. **No backups** — Data loss
8. **Large text in queries** — Slow serialization

## Anti-Patterns

1. **String concatenation for queries** — SQL injection risk
2. **SELECT * in production** — Fetches unnecessary data
3. **No pagination** — Returns entire table
4. **Missing WHERE clauses** — Updates/deletes entire table
5. **No transactions** — Inconsistent state
6. **Hardcoded queries** — No flexibility
7. **No monitoring** — Blind to performance issues
8. **No backup testing** — Backups may be corrupted

## References

- PostgreSQL Documentation
- Prisma Documentation
- Drizzle ORM Documentation
- Redis Documentation
- Use The Index, Luke
- SQL Performance Explained
