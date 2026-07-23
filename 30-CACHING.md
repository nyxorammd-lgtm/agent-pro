# CACHING

## Caching Strategies Guide

---

## Purpose

Define caching strategies for Redis, CDN caching, browser caching, application-level caching, and cache invalidation. Caching is the fastest way to improve performance.

## Scope

All caching in web applications.

## Core Principles

1. **Cache what changes rarely** — Not everything needs caching
2. **Invalidate correctly** — Stale data is worse than slow data
3. **Monitor cache hit rate** — Know if caching is effective
4. **Plan for failure** — Cache should degrade gracefully
5. **Right TTL** — Balance freshness vs performance

## Caching Layers

```
┌─────────────────────────────────┐
│         Browser Cache           │  HTTP cache headers
├─────────────────────────────────┤
│           CDN Cache             │  Edge caching
├─────────────────────────────────┤
│        Application Cache        │  In-memory (Map, LRU)
├─────────────────────────────────┤
│         Database Cache          │  Query cache, materialized views
├─────────────────────────────────┤
│         Redis/Memcached         │  Distributed cache
└─────────────────────────────────┘
```

## Redis Caching

### Basic Patterns

```typescript
import Redis from 'ioredis';

const redis = new Redis(process.env.REDIS_URL);

// Cache-aside pattern (lazy loading)
async function getUser(id: string): Promise<User | null> {
  // 1. Check cache
  const cached = await redis.get(`user:${id}`);
  if (cached) return JSON.parse(cached);

  // 2. Cache miss — fetch from database
  const user = await db.user.findUnique({ where: { id } });

  // 3. Populate cache
  if (user) {
    await redis.setex(`user:${id}`, 3600, JSON.stringify(user));
  }

  return user;
}

// Write-through pattern (write to cache and DB simultaneously)
async function updateUser(id: string, data: UpdateUserInput): Promise<User> {
  const user = await db.user.update({ where: { id }, data });
  await redis.setex(`user:${id}`, 3600, JSON.stringify(user));
  return user;
}

// Write-behind pattern (write to cache first, async to DB)
async function updateUserAsync(id: string, data: UpdateUserInput): Promise<void> {
  await redis.setex(`user:${id}`, 3600, JSON.stringify(data));
  await redis.lpush('write-queue', JSON.stringify({ id, data }));
}
```

### Cache Invalidation

```typescript
// Explicit invalidation
async function deleteUser(id: string): Promise<void> {
  await db.user.delete({ where: { id } });
  await redis.del(`user:${id}`);
  await redis.del(`user:${id}:orders`);
}

// Pattern-based invalidation
async function invalidateUserCache(userId: string): Promise<void> {
  const keys = await redis.keys(`user:${userId}*`);
  if (keys.length > 0) {
    await redis.del(...keys);
  }
}

// Time-based invalidation (TTL)
await redis.setex('cache:key', 3600, value); // 1 hour TTL
```

### Cache Stampede Prevention

```typescript
// Lock pattern to prevent cache stampede
async function getWithLock<T>(key: string, fetchFn: () => Promise<T>, ttl: number): Promise<T> {
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);

  const lockKey = `lock:${key}`;
  const acquired = await redis.set(lockKey, '1', 'EX', 10, 'NX');

  if (!acquired) {
    // Another process is populating cache, wait and retry
    await new Promise(resolve => setTimeout(resolve, 100));
    return getWithLock(key, fetchFn, ttl);
  }

  try {
    const value = await fetchFn();
    await redis.setex(key, ttl, JSON.stringify(value));
    return value;
  } finally {
    await redis.del(lockKey);
  }
}
```

## CDN Caching

```nginx
# Nginx CDN caching configuration
proxy_cache_path /var/cache/nginx levels=1:2
    keys_zone=cdn_cache:10m max_size=10g
    inactive=7d use_temp_path=off;

# Cache static assets for 1 year
location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2)$ {
    proxy_cache cdn_cache;
    proxy_cache_valid 200 1y;
    proxy_cache_valid 404 1m;
    add_header Cache-Control "public, max-age=31536000, immutable";
    add_header X-Cache-Status $upstream_cache_status;
}

# Don't cache API responses
location /api/ {
    proxy_cache off;
    add_header Cache-Control "no-store, no-cache, must-revalidate";
}
```

## Browser Caching

```typescript
// HTTP cache headers
app.use((req, res, next) => {
  // Static assets — aggressive caching
  if (req.url.match(/\.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2)$/)) {
    res.setHeader('Cache-Control', 'public, max-age=31536000, immutable');
  }

  // HTML pages — short cache with revalidation
  if (req.url.match(/\.html$/) || req.url === '/') {
    res.setHeader('Cache-Control', 'public, max-age=3600, must-revalidate');
    res.setHeader('ETag', generateETag());
  }

  // API responses — no cache
  if (req.url.startsWith('/api/')) {
    res.setHeader('Cache-Control', 'no-store, no-cache, must-revalidate');
  }

  next();
});
```

## Application-Level Caching

```typescript
// In-memory LRU cache
class LRUCache<T> {
  private cache = new Map<string, { value: T; expiry: number }>();
  private maxSize: number;

  constructor(maxSize: number = 1000) {
    this.maxSize = maxSize;
  }

  get(key: string): T | null {
    const item = this.cache.get(key);
    if (!item || Date.now() > item.expiry) {
      this.cache.delete(key);
      return null;
    }
    // Move to end (most recently used)
    this.cache.delete(key);
    this.cache.set(key, item);
    return item.value;
  }

  set(key: string, value: T, ttlMs: number): void {
    if (this.cache.size >= this.maxSize) {
      // Delete oldest (first item)
      const firstKey = this.cache.keys().next().value;
      this.cache.delete(firstKey);
    }
    this.cache.set(key, { value, expiry: Date.now() + ttlMs });
  }
}
```

## Cache Invalidation Strategies

```
TTL-based:
├── Simple, automatic
├── Data may be stale until TTL expires
└── Good for: Product catalog, blog posts

Event-based:
├── Invalidate on write
├── Complex to implement
└── Good for: User data, critical data

Version-based:
├── Include version in cache key
├── Old versions expire naturally
└── Good for: Assets, deployments

Write-through:
├── Write to cache and DB simultaneously
├── Consistent, but slower writes
└── Good for: High-read data

Write-behind:
├── Write to cache first, async to DB
├── Fast writes, eventual consistency
└── Good for: Analytics, logging
```

## Common Mistakes

1. **No TTL** — Cache grows indefinitely
2. **Over-caching** — Serving stale data
3. **No invalidation** — Outdated content
4. **Cache stampede** — Thundering herd problem
5. **No monitoring** — Can't measure hit rate
6. **Caching everything** — Diminishing returns
7. **No fallback** — Cache failure breaks app
8. **Wrong TTL** — Too short or too long

## Anti-Patterns

1. **Cache everything blindly** — Not all data benefits from caching
2. **No cache warming** — Cold start performance
3. **Ignoring cache size** — Memory exhaustion
4. **No cache metrics** — Blind to effectiveness
5. **Hardcoded TTLs** — Not tunable
6. **No cache monitoring** — Can't debug issues
7. **Caching mutable data** — Stale data issues
8. **No cache versioning** — Deployment issues

## References

- Redis Documentation
- HTTP Caching (MDN)
- Cache-Control (MDN)
- Web Caching Best Practices
- High Performance Browser Networking
