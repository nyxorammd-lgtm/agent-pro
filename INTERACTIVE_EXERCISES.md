# Interactive Exercises

## Exercise 1: Build a REST API

### Task
Create a REST API for a blog platform with the following features:
- User authentication (JWT)
- CRUD for posts
- Comments system
- Rate limiting
- Error handling

### Requirements
- Use Fastify + Prisma
- Write tests with Vitest
- Document with OpenAPI
- Deploy with Docker

### Step-by-Step Guide

#### Step 1: Setup Project
```bash
mkdir blog-api && cd blog-api
npm init -y
npm install fastify @fastify/cors @fastify/helmet
npm install prisma @prisma/client
npm install -D typescript @types/node vitest
npx prisma init
```

#### Step 2: Define Schema
```prisma
// prisma/schema.prisma
model User {
  id        String   @id @default(uuid())
  email     String   @unique
  name      String
  password  String
  posts     Post[]
  comments  Comment[]
  createdAt DateTime @default(now())
}

model Post {
  id        String    @id @default(uuid())
  title     String
  content   String
  published Boolean   @default(false)
  author    User      @relation(fields: [authorId], references: [id])
  authorId  String
  comments  Comment[]
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt
}

model Comment {
  id        String   @id @default(uuid())
  content   String
  post      Post     @relation(fields: [postId], references: [id])
  postId    String
  author    User     @relation(fields: [authorId], references: [id])
  authorId  String
  createdAt DateTime @default(now())
}
```

#### Step 3: Implement Routes
```typescript
// src/routes/posts.ts
import { FastifyInstance } from 'fastify';
import { prisma } from '../lib/prisma';

export async function postRoutes(app: FastifyInstance) {
  // Get all posts
  app.get('/posts', async (request, reply) => {
    const posts = await prisma.post.findMany({
      where: { published: true },
      include: { author: true },
    });
    return posts;
  });

  // Get single post
  app.get('/posts/:id', async (request, reply) => {
    const { id } = request.params as { id: string };
    const post = await prisma.post.findUnique({
      where: { id },
      include: { author: true, comments: true },
    });
    if (!post) return reply.status(404).send({ error: 'Post not found' });
    return post;
  });

  // Create post
  app.post('/posts', async (request, reply) => {
    const { title, content } = request.body as { title: string; content: string };
    const authorId = request.user.id; // From JWT
    
    const post = await prisma.post.create({
      data: { title, content, authorId },
    });
    return reply.status(201).send(post);
  });
}
```

#### Step 4: Write Tests
```typescript
// tests/posts.test.ts
import { describe, it, expect, beforeAll, afterAll } from 'vitest';
import { buildApp } from '../src/app';

describe('Posts API', () => {
  let app: any;

  beforeAll(async () => {
    app = await buildApp();
    await app.ready();
  });

  afterAll(async () => {
    await app.close();
  });

  it('should return all posts', async () => {
    const response = await app.inject({
      method: 'GET',
      url: '/posts',
    });
    expect(response.statusCode).toBe(200);
    expect(JSON.parse(response.payload)).toBeInstanceOf(Array);
  });

  it('should create a new post', async () => {
    const response = await app.inject({
      method: 'POST',
      url: '/posts',
      payload: { title: 'Test Post', content: 'Test content' },
    });
    expect(response.statusCode).toBe(201);
  });
});
```

### Evaluation Criteria
- [ ] All tests pass
- [ ] No security vulnerabilities
- [ ] Proper error handling
- [ ] Good code structure
- [ ] Documentation complete

---

## Exercise 2: Implement Authentication

### Task
Add JWT authentication to the blog API from Exercise 1.

### Requirements
- Register new users
- Login with email/password
- Protected routes
- Token refresh

### Step-by-Step Guide

#### Step 1: Install Dependencies
```bash
npm install bcryptjs jsonwebtoken @types/bcryptjs @types/jsonwebtoken
```

#### Step 2: Implement Auth Routes
```typescript
// src/routes/auth.ts
import { FastifyInstance } from 'fastify';
import bcrypt from 'bcryptjs';
import jwt from 'jsonwebtoken';
import { prisma } from '../lib/prisma';

export async function authRoutes(app: FastifyInstance) {
  // Register
  app.post('/auth/register', async (request, reply) => {
    const { email, name, password } = request.body as {
      email: string;
      name: string;
      password: string;
    };

    // Check if user exists
    const existing = await prisma.user.findUnique({ where: { email } });
    if (existing) {
      return reply.status(409).send({ error: 'Email already registered' });
    }

    // Hash password
    const passwordHash = await bcrypt.hash(password, 12);

    // Create user
    const user = await prisma.user.create({
      data: { email, name, password: passwordHash },
    });

    // Generate tokens
    const accessToken = jwt.sign(
      { userId: user.id },
      process.env.JWT_SECRET!,
      { expiresIn: '1h' }
    );

    const refreshToken = jwt.sign(
      { userId: user.id },
      process.env.JWT_REFRESH_SECRET!,
      { expiresIn: '7d' }
    );

    return reply.status(201).send({ accessToken, refreshToken });
  });

  // Login
  app.post('/auth/login', async (request, reply) => {
    const { email, password } = request.body as {
      email: string;
      password: string;
    };

    // Find user
    const user = await prisma.user.findUnique({ where: { email } });
    if (!user) {
      return reply.status(401).send({ error: 'Invalid credentials' });
    }

    // Verify password
    const valid = await bcrypt.compare(password, user.password);
    if (!valid) {
      return reply.status(401).send({ error: 'Invalid credentials' });
    }

    // Generate tokens
    const accessToken = jwt.sign(
      { userId: user.id },
      process.env.JWT_SECRET!,
      { expiresIn: '1h' }
    );

    const refreshToken = jwt.sign(
      { userId: user.id },
      process.env.JWT_REFRESH_SECRET!,
      { expiresIn: '7d' }
    );

    return { accessToken, refreshToken };
  });
}
```

#### Step 3: Implement Auth Middleware
```typescript
// src/middleware/auth.ts
import { FastifyRequest, FastifyReply } from 'fastify';
import jwt from 'jsonwebtoken';

export async function authenticate(request: FastifyRequest, reply: FastifyReply) {
  const authHeader = request.headers.authorization;
  
  if (!authHeader?.startsWith('Bearer ')) {
    return reply.status(401).send({ error: 'Missing authorization header' });
  }

  const token = authHeader.split(' ')[1];
  
  try {
    const payload = jwt.verify(token, process.env.JWT_SECRET!) as { userId: string };
    request.user = { id: payload.userId };
  } catch (error) {
    return reply.status(401).send({ error: 'Invalid token' });
  }
}
```

### Evaluation Criteria
- [ ] Registration works
- [ ] Login works
- [ ] Protected routes require token
- [ ] Invalid credentials return proper error
- [ ] Tokens expire correctly

---

## Exercise 3: Add Database Optimization

### Task
Optimize the blog API database queries.

### Requirements
- Add proper indexes
- Implement connection pooling
- Add query logging
- Monitor slow queries

### Step-by-Step Guide

#### Step 1: Add Indexes
```sql
-- Add indexes for common queries
CREATE INDEX idx_posts_author_id ON posts(author_id);
CREATE INDEX idx_posts_published ON posts(published);
CREATE INDEX idx_posts_created_at ON posts(created_at DESC);
CREATE INDEX idx_comments_post_id ON comments(post_id);
CREATE INDEX idx_comments_author_id ON comments(author_id);
CREATE INDEX idx_users_email ON users(email);
```

#### Step 2: Implement Connection Pooling
```typescript
// src/lib/prisma.ts
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient({
  log: ['query', 'error', 'warn'],
  datasources: {
    db: {
      url: process.env.DATABASE_URL,
    },
  },
});

// Connection pooling is handled by Prisma automatically
// Default pool size: 10 (configurable in schema)

export { prisma };
```

#### Step 3: Add Query Monitoring
```typescript
// src/lib/prisma.ts
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient({
  log: [
    { level: 'query', emit: 'event' },
    { level: 'error', emit: 'stdout' },
    { level: 'warn', emit: 'stdout' },
  ],
});

// Log slow queries
prisma.$on('query', (e) => {
  if (e.duration > 1000) {
    console.warn(`Slow query (${e.duration}ms): ${e.query}`);
  }
});

export { prisma };
```

### Evaluation Criteria
- [ ] Indexes added for common queries
- [ ] Connection pooling configured
- [ ] Slow queries logged
- [ ] Query performance improved

---

## Exercise 4: Implement Caching

### Task
Add Redis caching to the blog API.

### Requirements
- Cache frequently accessed data
- Implement cache invalidation
- Monitor cache hit rate
- Handle cache failures gracefully

### Step-by-Step Guide

#### Step 1: Install Redis
```bash
npm install ioredis
```

#### Step 2: Implement Cache Service
```typescript
// src/lib/cache.ts
import Redis from 'ioredis';

const redis = new Redis(process.env.REDIS_URL);

export const cache = {
  async get<T>(key: string): Promise<T | null> {
    try {
      const data = await redis.get(key);
      return data ? JSON.parse(data) : null;
    } catch (error) {
      console.error('Cache get error:', error);
      return null;
    }
  },

  async set(key: string, value: any, ttl: number = 3600): Promise<void> {
    try {
      await redis.setex(key, ttl, JSON.stringify(value));
    } catch (error) {
      console.error('Cache set error:', error);
    }
  },

  async del(pattern: string): Promise<void> {
    try {
      const keys = await redis.keys(pattern);
      if (keys.length > 0) {
        await redis.del(...keys);
      }
    } catch (error) {
      console.error('Cache del error:', error);
    }
  },
};
```

#### Step 3: Use Cache in Routes
```typescript
// src/routes/posts.ts
import { cache } from '../lib/cache';

app.get('/posts', async (request, reply) => {
  // Try cache first
  const cached = await cache.get('posts:all');
  if (cached) return cached;

  // Fetch from database
  const posts = await prisma.post.findMany({
    where: { published: true },
    include: { author: true },
  });

  // Cache result
  await cache.set('posts:all', posts, 3600);

  return posts;
});

// Invalidate cache on mutation
app.post('/posts', async (request, reply) => {
  const post = await prisma.post.create({ data: request.body });
  
  // Invalidate cache
  await cache.del('posts:*');
  
  return reply.status(201).send(post);
});
```

### Evaluation Criteria
- [ ] Cache implemented for reads
- [ ] Cache invalidated on writes
- [ ] Cache failures handled gracefully
- [ ] Cache hit rate monitored

---

## Exercise 5: Implement Monitoring

### Task
Add comprehensive monitoring to the blog API.

### Requirements
- Request logging
- Error tracking
- Performance metrics
- Health checks

### Step-by-Step Guide

#### Step 1: Install Dependencies
```bash
npm install pino pino-pretty
npm install prom-client
```

#### Step 2: Implement Logging
```typescript
// src/lib/logger.ts
import pino from 'pino';

export const logger = pino({
  level: process.env.LOG_LEVEL || 'info',
  transport: process.env.NODE_ENV === 'development' 
    ? { target: 'pino-pretty' }
    : undefined,
});
```

#### Step 3: Implement Metrics
```typescript
// src/lib/metrics.ts
import { Counter, Histogram, Gauge } from 'prom-client';

export const httpRequestDuration = new Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of HTTP requests',
  labelNames: ['method', 'route', 'status'],
  buckets: [0.01, 0.05, 0.1, 0.5, 1, 5],
});

export const httpRequestsTotal = new Counter({
  name: 'http_requests_total',
  help: 'Total HTTP requests',
  labelNames: ['method', 'route', 'status'],
});

export const activeConnections = new Gauge({
  name: 'active_connections',
  help: 'Number of active connections',
});
```

#### Step 4: Add Health Check
```typescript
// src/routes/health.ts
import { FastifyInstance } from 'fastify';
import { prisma } from '../lib/prisma';
import { cache } from '../lib/cache';

export async function healthRoutes(app: FastifyInstance) {
  app.get('/health', async (request, reply) => {
    const checks = {
      status: 'ok',
      timestamp: new Date().toISOString(),
      uptime: process.uptime(),
      database: await checkDatabase(),
      cache: await checkCache(),
    };

    const healthy = Object.values(checks).every(
      check => check === 'ok' || check?.status === 'ok'
    );

    return reply.status(healthy ? 200 : 503).send(checks);
  });
}

async function checkDatabase() {
  try {
    await prisma.$queryRaw`SELECT 1`;
    return 'ok';
  } catch (error) {
    return 'error';
  }
}

async function checkCache() {
  try {
    await cache.get('healthcheck');
    return 'ok';
  } catch (error) {
    return 'error';
  }
}
```

### Evaluation Criteria
- [ ] Request logging implemented
- [ ] Error tracking implemented
- [ ] Performance metrics collected
- [ ] Health check endpoint works

---

## Scoring Rubric

| Exercise | Criteria | Points |
|----------|----------|--------|
| Exercise 1 | REST API | 20 |
| Exercise 2 | Authentication | 20 |
| Exercise 3 | Database Optimization | 20 |
| Exercise 4 | Caching | 20 |
| Exercise 5 | Monitoring | 20 |
| **Total** | | **100** |

## Grading Scale

| Score | Grade | Description |
|-------|-------|-------------|
| 90-100 | A | Excellent - Production ready |
| 80-89 | B | Good - Minor improvements needed |
| 70-79 | C | Satisfactory - Some improvements needed |
| 60-69 | D | Needs improvement |
| Below 60 | F | Failing - Major rework needed |

## References

- Fastify Documentation
- Prisma Documentation
- Vitest Documentation
- Redis Documentation
