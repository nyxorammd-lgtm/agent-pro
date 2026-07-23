# API DESIGN

## API Design Guide

---

## Purpose

Define API design principles for REST, GraphQL, tRPC, and OpenAPI. Good APIs are consistent, predictable, and a pleasure to use.

## Scope

All API design and documentation.

## Core Principles

1. **Consistency** — Same patterns everywhere
2. **Predictability** — Follow conventions
3. **Documentation** — APIs are useless without docs
4. **Versioning** — Changes don't break consumers
5. **Security** — Validate, authenticate, authorize

## REST API Design

### URL Structure

```
# Resources (plural nouns)
GET    /api/users           # List users
POST   /api/users           # Create user
GET    /api/users/:id       # Get user
PUT    /api/users/:id       # Update user (full)
PATCH  /api/users/:id       # Update user (partial)
DELETE /api/users/:id       # Delete user

# Nested resources
GET    /api/users/:id/orders    # User's orders
POST   /api/users/:id/orders    # Create order for user

# Actions (verbs only when necessary)
POST   /api/orders/:id/cancel   # Cancel order
POST   /api/users/:id/verify    # Verify user
```

### Status Codes

```
2xx Success
├── 200 OK — Successful request
├── 201 Created — Resource created
├── 204 No Content — Successful, no response body
├── 202 Accepted — Async operation accepted

4xx Client Error
├── 400 Bad Request — Invalid input
├── 401 Unauthorized — Not authenticated
├── 403 Forbidden — Not authorized
├── 404 Not Found — Resource doesn't exist
├── 409 Conflict — Resource already exists
├── 422 Unprocessable Entity — Validation error
├── 429 Too Many Requests — Rate limited

5xx Server Error
├── 500 Internal Server Error — Unexpected error
├── 502 Bad Gateway — Upstream error
├── 503 Service Unavailable — Service down
└── 504 Gateway Timeout — Upstream timeout
```

### Request/Response Format

```typescript
// Success response
{
  "data": {
    "id": "123",
    "name": "John",
    "email": "john@example.com"
  },
  "meta": {
    "requestId": "req_abc123"
  }
}

// List response
{
  "data": [
    { "id": "1", "name": "User 1" },
    { "id": "2", "name": "User 2" }
  ],
  "meta": {
    "total": 100,
    "page": 1,
    "pageSize": 20,
    "totalPages": 5
  }
}

// Error response
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input",
    "details": [
      {
        "field": "email",
        "message": "Must be a valid email address"
      }
    ]
  },
  "meta": {
    "requestId": "req_abc123"
  }
}
```

### Pagination

```typescript
// Offset-based (simple, but has issues with large datasets)
GET /api/users?page=2&pageSize=20

// Cursor-based (recommended for large datasets)
GET /api/users?cursor=abc123&limit=20

// Response with cursor
{
  "data": [...],
  "meta": {
    "nextCursor": "def456",
    "hasMore": true
  }
}
```

### Filtering and Sorting

```
# Filtering
GET /api/users?status=active&role=admin
GET /api/users?createdAfter=2024-01-01
GET /api/users?search=john

# Sorting
GET /api/users?sort=name:asc
GET /api/users?sort=-createdAt  # - for descending

# Field selection
GET /api/users?fields=id,name,email
```

### Versioning

```
# URL versioning (recommended)
GET /api/v1/users
GET /api/v2/users

# Header versioning
GET /api/users
Accept-Version: v2

# Query parameter (avoid)
GET /api/users?version=2
```

## GraphQL Design

```graphql
# Schema design
type User {
  id: ID!
  name: String!
  email: String!
  orders(first: Int, after: String): OrderConnection!
  createdAt: DateTime!
}

type Order {
  id: ID!
  user: User!
  items: [OrderItem!]!
  total: Float!
  status: OrderStatus!
  createdAt: DateTime!
}

enum OrderStatus {
  PENDING
  CONFIRMED
  SHIPPED
  DELIVERED
}

# Queries
type Query {
  user(id: ID!): User
  users(first: Int, after: String, filter: UserFilter): UserConnection!
  order(id: ID!): Order
}

# Mutations
type Mutation {
  createUser(input: CreateUserInput!): User!
  updateUser(id: ID!, input: UpdateUserInput!): User!
  deleteUser(id: ID!): Boolean!
}
```

## tRPC Design

```typescript
// Router definition
import { z } from 'zod';
import { router, publicProcedure, protectedProcedure } from './trpc';

export const appRouter = router({
  user: router({
    getById: publicProcedure
      .input(z.object({ id: z.string() }))
      .query(async ({ input }) => {
        return db.user.findUnique({ where: { id: input.id } });
      }),

    create: protectedProcedure
      .input(z.object({
        email: z.string().email(),
        name: z.string().min(1),
      }))
      .mutation(async ({ input }) => {
        return db.user.create({ data: input });
      }),

    list: publicProcedure
      .input(z.object({
        cursor: z.string().optional(),
        limit: z.number().min(1).max(100).default(20),
      }))
      .query(async ({ input }) => {
        const items = await db.user.findMany({
          take: input.limit + 1,
          cursor: input.cursor ? { id: input.cursor } : undefined,
        });
        const hasMore = items.length > input.limit;
        return {
          items: hasMore ? items.slice(0, -1) : items,
          nextCursor: hasMore ? items[items.length - 1].id : undefined,
        };
      }),
  }),
});

export type AppRouter = typeof appRouter;
```

## OpenAPI Documentation

```yaml
openapi: 3.0.0
info:
  title: User API
  version: 1.0.0

paths:
  /users:
    get:
      summary: List users
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: pageSize
          in: query
          schema:
            type: integer
            default: 20
            maximum: 100
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserList'

    post:
      summary: Create user
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateUserInput'
      responses:
        '201':
          description: Created
        '422':
          description: Validation error
```

## Common Mistakes

1. **Inconsistent naming** — Pick conventions and stick to them
2. **Wrong status codes** — 200 for errors, 400 for auth issues
3. **No error details** — Generic "something went wrong"
4. **No versioning** — Breaking changes without version bump
5. **Over-fetching** — Returning entire database records
6. **Under-fetching** — Client needs multiple requests
7. **No rate limiting** — API abuse
8. **No pagination** — Returns entire dataset

## References

- RESTful API Design (Microsoft)
- GraphQL Best Practices
- tRPC Documentation
- OpenAPI 3.0 Specification
- JSON:API Specification
