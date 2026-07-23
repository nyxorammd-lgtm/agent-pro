# PERFORMANCE

## Performance Optimization Guide

---

## Purpose

Define performance optimization strategies for frontend, backend, and infrastructure. Performance is a feature that directly impacts user experience and business metrics.

## Scope

All performance optimization.

## Core Principles

1. **Measure first** — Don't optimize without data
2. **User-centric metrics** — Focus on what users experience
3. **Progressive enhancement** — Core functionality works everywhere
4. **Trade-offs** — Performance vs maintainability vs complexity
5. **Continuous monitoring** — Performance degrades over time

## Core Web Vitals

```
❌ NEVER DO THIS:
// Animating layout properties — causes reflows
.element {
  transition: width 300ms, height 300ms, margin 300ms;
}

✅ ALWAYS DO THIS:
// Animating only transform and opacity — GPU accelerated
.element {
  transition: transform 300ms, opacity 300ms;
}

WHY: Layout properties trigger browser reflows (slow), transform/opacity use GPU (fast)
```

```
LCP (Largest Contentful Paint)
├── Target: < 2.5 seconds
├── Measures: Loading performance
├── How to improve: Optimize images, preload critical resources
└── Tools: Lighthouse, Web Vitals library

INP (Interaction to Next Paint)
├── Target: < 200ms
├── Measures: Responsiveness
├── How to improve: Reduce main thread work, code splitting
└── Tools: Chrome DevTools Performance tab

CLS (Cumulative Layout Shift)
├── Target: < 0.1
├── Measures: Visual stability
├── How to improve: Set dimensions, avoid dynamic content
└── Tools: Layout Shift Debugger
```

## Frontend Performance

### Bundle Optimization

```typescript
// Code splitting
const Dashboard = lazy(() => import('./pages/Dashboard'));
const Settings = lazy(() => import('./pages/Settings'));

// Tree shaking — import specific modules
import { debounce } from 'lodash-es'; // ✅
import _ from 'lodash'; // ❌

// Dynamic imports for heavy libraries
async function loadChart() {
  const { Chart } = await import('chart.js');
  return Chart;
}

// Analyze bundle
// npx vite-bundle-visualizer
// npx source-map-explorer dist/assets/*.js
```

### Image Optimization

```html
<!-- Modern image formats -->
<picture>
  <source srcset="image.avif" type="image/avif">
  <source srcset="image.webp" type="image/webp">
  <img src="image.jpg" alt="Description" loading="lazy" decoding="async">
</picture>

<!-- Responsive images -->
<img
  srcset="small.jpg 480w, medium.jpg 800w, large.jpg 1200w"
  sizes="(max-width: 600px) 480px, (max-width: 1000px) 800px, 1200px"
  src="medium.jpg"
  alt="Description"
  loading="lazy"
>
```

### CSS Optimization

```css
/* Critical CSS inline */
<style>
  /* Above-the-fold styles */
</style>

/* Async CSS loading */
<link rel="preload" href="styles.css" as="style" onload="this.onload=null;this.rel='stylesheet'">
<noscript><link rel="stylesheet" href="styles.css"></noscript>
```

### JavaScript Optimization

```typescript
// Debounce and throttle
function debounce<T extends (...args: any[]) => any>(
  fn: T,
  delay: number
): (...args: Parameters<T>) => void {
  let timeoutId: NodeJS.Timeout;
  return (...args) => {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => fn(...args), delay);
  };
}

// Virtual scrolling for large lists
import { useVirtualizer } from '@tanstack/react-virtual';

// Web Workers for heavy computation
const worker = new Worker(new URL('./worker.ts', import.meta.url));
worker.postMessage({ data: heavyData });
worker.onmessage = (e) => console.log(e.data);
```

## Backend Performance

### Database Optimization

```sql
-- Indexing
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_orders_user_status ON orders(user_id, status);

-- Query analysis
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM orders WHERE user_id = '123' AND status = 'pending';

-- Connection pooling (Prisma)
datasources {
  db {
    url = env("DATABASE_URL")
    // Connection pool managed by Prisma
  }
}
```

### Caching Strategies

```typescript
// Application-level caching
class CacheManager {
  private cache = new Map<string, { value: any; expiry: number }>();

  get<T>(key: string): T | null {
    const item = this.cache.get(key);
    if (!item || Date.now() > item.expiry) {
      this.cache.delete(key);
      return null;
    }
    return item.value;
  }

  set<T>(key: string, value: T, ttlMs: number): void {
    this.cache.set(key, { value, expiry: Date.now() + ttlMs });
  }
}

// Redis caching
async function getCachedUser(id: string): Promise<User | null> {
  const cached = await redis.get(`user:${id}`);
  if (cached) return JSON.parse(cached);

  const user = await db.user.findUnique({ where: { id } });
  if (user) await redis.setex(`user:${id}`, 3600, JSON.stringify(user));
  return user;
}
```

### Response Optimization

```typescript
// Streaming responses
app.get('/api/large-dataset', async (req, res) => {
  res.setHeader('Content-Type', 'application/json');
  res.setHeader('Transfer-Encoding', 'chunked');

  const stream = db.query.stream();
  stream.pipe(res);
});

// Pagination
app.get('/api/users', async (req, res) => {
  const { page = 1, pageSize = 20 } = req.query;
  const offset = (page - 1) * pageSize;

  const [users, total] = await Promise.all([
    db.user.findMany({ skip: offset, take: pageSize }),
    db.user.count(),
  ]);

  res.json({
    data: users,
    meta: { total, page, pageSize, totalPages: Math.ceil(total / pageSize) },
  });
});
```

### Next.js Optimization

```typescript
// Server Components (default in App Router)
async function ProductPage({ params }: { params: { id: string } }) {
  const product = await getProduct(params.id); // Runs on server
  return <ProductCard product={product} />;
}

// ISR (Incremental Static Regeneration)
export const revalidate = 60; // Revalidate every 60 seconds

// Streaming with Suspense
export default function Page() {
  return (
    <Suspense fallback={<Skeleton />}>
      <SlowComponent />
    </Suspense>
  );
}
```

## Performance Testing

### Lighthouse CI

```yaml
# .github/workflows/lighthouse.yml
name: Lighthouse
on: [pull_request]
jobs:
  lighthouse:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Lighthouse
        uses: treosh/lighthouse-ci-action@v10
        with:
          urls: |
            https://example.com
          budgetPath: ./lighthouse-budget.json
```

### Load Testing

```javascript
// k6 load test
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 100 }, // Ramp up
    { duration: '5m', target: 100 }, // Stay at 100 users
    { duration: '2m', target: 0 },   // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<300'], // 95% of requests under 300ms
  },
};

export default function () {
  const res = http.get('https://example.com/api/users');
  check(res, { 'status was 200': (r) => r.status === 200 });
  sleep(1);
}
```

## Common Mistakes

1. **Not measuring first** — Optimizing blindly
2. **Optimizing wrong things** — Focus on bottlenecks
3. **No caching** — Unnecessary computation
4. **Large bundle sizes** — Slow initial load
5. **No image optimization** — Slow image loading
6. **No database indexes** — Slow queries
7. **No connection pooling** — Exhausted connections
8. **No monitoring** — Performance degrades over time

## Anti-Patterns

1. **Premature optimization** — Optimize before measuring
2. **Over-optimization** — Diminishing returns
3. **No performance budgets** — Unbounded growth
4. **Ignoring mobile** — Different performance characteristics
5. **No load testing** — Unprepared for traffic
6. **Synchronous operations** — Blocking the event loop
7. **No caching strategy** — Every request hits database
8. **No monitoring** — Blind to performance issues

## References

- Web.dev Performance
- Core Web Vitals
- Lighthouse Documentation
- Chrome DevTools Performance
- V8 Performance Tips
