# BACKEND

## Backend Engineering Guide

---

## Purpose

Define backend engineering best practices for Node.js, NestJS, Express, Fastify, Bun, and Hono. Covers server architecture, middleware, error handling, logging, and production patterns.

## Scope

All backend development and operations.

## Core Principles

1. **Design for failure** — Every external call can fail
2. **Stateless by default** — Scale horizontally
3. **Validate at boundaries** — Never trust input
4. **Log meaningfully** — Every important event should be traceable
5. **Graceful shutdown** — Handle SIGTERM properly

## Framework Selection

### Express
- Most mature, largest ecosystem
- Good for simple APIs and prototypes
- Slower than alternatives
- Middleware-based architecture

### Fastify
- 2-3x faster than Express
- Schema-based validation
- Plugin architecture
- Best for performance-critical APIs

### NestJS
- Enterprise patterns (DI, modules)
- TypeScript-first
- Steep learning curve
- Best for large teams and complex domains

### Hono
- Ultra-lightweight
- Edge-runtime compatible
- Multi-runtime support
- Best for edge functions and small APIs

### Bun
- All-in-one runtime
- Built-in bundler and test runner
- Fast startup
- Best for new projects with no legacy

## Server Architecture

```
❌ NEVER DO THIS:
const app = express();
app.listen(3000);  // No security, no logging, no error handling

✅ ALWAYS DO THIS:
const app = Fastify({ logger: true });
await app.register(helmet);  // Security headers
await app.register(cors);    // CORS
await app.register(rateLimit); // Rate limiting
app.get('/health', async () => ({ status: 'ok' })); // Health check
process.on('SIGTERM', async () => await app.close()); // Graceful shutdown
await app.listen({ port: 3000, host: '0.0.0.0' });

WHY: Production servers need security, logging, monitoring, and graceful shutdown
```

```typescript
// Production-ready server setup (Fastify)
import Fastify from 'fastify';
import cors from '@fastify/cors';
import helmet from '@fastify/helmet';
import rateLimit from '@fastify/rate-limit';

const app = Fastify({
  logger: {
    level: process.env.LOG_LEVEL || 'info',
    formatters: {
      level: (label) => ({ level: label }),
    },
  },
  trustProxy: true,
});

// Security
await app.register(helmet);
await app.register(cors, { origin: process.env.ALLOWED_ORIGINS?.split(',') });
await app.register(rateLimit, { max: 100, timeWindow: '1 minute' });

// Health check
app.get('/health', async () => ({
  status: 'ok',
  timestamp: new Date().toISOString(),
  uptime: process.uptime(),
}));

// Graceful shutdown
const signals = ['SIGTERM', 'SIGINT'];
for (const signal of signals) {
  process.on(signal, async () => {
    app.log.info(`Received ${signal}, shutting down gracefully`);
    await app.close();
    process.exit(0);
  });
}

await app.listen({ port: Number(process.env.PORT) || 3000, host: '0.0.0.0' });
```

## Middleware Patterns

```typescript
// Request context middleware
app.addHook('onRequest', async (request) => {
  request.startTime = Date.now();
  request.requestId = request.headers['x-request-id'] || crypto.randomUUID();
});

// Response logging middleware
app.addHook('onResponse', async (request, reply) => {
  const duration = Date.now() - request.startTime;
  app.log.info({
    method: request.method,
    url: request.url,
    statusCode: reply.statusCode,
    duration,
    requestId: request.requestId,
  });
});

// Error handling middleware
app.setErrorHandler((error, request, reply) => {
  if (error.validation) {
    return reply.status(400).json({
      error: 'Validation Error',
      details: error.validation,
    });
  }

  if (error instanceof AppError && error.isOperational) {
    return reply.status(error.statusCode).json({ error: error.message });
  }

  app.log.error({ error, requestId: request.requestId });
  return reply.status(500).json({ error: 'Internal Server Error' });
});
```

## Input Validation

```typescript
import { z } from 'zod';

const CreateUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1).max(100),
  password: z.string().min(8).max(128),
});

// With Fastify
app.post('/users', {
  schema: {
    body: CreateUserSchema,
  },
}, async (request, reply) => {
  const input = request.body; // Already validated
  const user = await createUser(input);
  return reply.status(201).json(user);
});
```

## Database Patterns

```typescript
// Connection pooling (Prisma)
const prisma = new PrismaClient({
  log: ['query', 'error', 'warn'],
  datasources: {
    db: {
      url: process.env.DATABASE_URL,
    },
  },
});

// Transaction pattern
async function transferFunds(fromId: string, toId: string, amount: number) {
  return prisma.$transaction(async (tx) => {
    const from = await tx.account.update({
      where: { id: fromId },
      data: { balance: { decrement: amount } },
    });
    const to = await tx.account.update({
      where: { id: toId },
      data: { balance: { increment: amount } },
    });
    return { from, to };
  });
}
```

## Logging

```typescript
// Structured logging
import pino from 'pino';

const logger = pino({
  level: process.env.LOG_LEVEL || 'info',
  serializers: {
    err: pino.stdSerializers.err,
    req: pino.stdSerializers.req,
    res: pino.stdSerializers.res,
  },
});

// Contextual logging
const child = logger.child({ requestId, userId });
child.info('Processing order', { orderId, amount });
```

## Rate Limiting

```typescript
// Sliding window rate limiter
class SlidingWindowRateLimiter {
  private windows = new Map<string, number[]>();

  constructor(
    private maxRequests: number,
    private windowMs: number,
  ) {}

  isAllowed(key: string): boolean {
    const now = Date.now();
    const windowStart = now - this.windowMs;

    const requests = (this.windows.get(key) || [])
      .filter(time => time > windowStart);

    if (requests.length >= this.maxRequests) {
      return false;
    }

    requests.push(now);
    this.windows.set(key, requests);
    return true;
  }
}
```

## Common Mistakes

1. **Not handling SIGTERM** — Process doesn't shut down gracefully
2. **Missing request timeouts** — Requests hang forever
3. **No connection pooling** — Exhausts database connections
4. **Synchronous file operations** — Blocks the event loop
5. **Missing error handling** — Unhandled promise rejections
6. **Hardcoded configuration** — Should use environment variables
7. **No health checks** — Can't detect if service is unhealthy
8. **Logging sensitive data** — Passwords, tokens in logs

## References

- Node.js Best Practices (goldbergyoni)
- Fastify Documentation
- NestJS Documentation
- Hono Documentation
- 12-Factor App
