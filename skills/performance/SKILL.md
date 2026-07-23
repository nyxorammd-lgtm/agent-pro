# Performance Skills

## Performance Engineering Skills Collection

---

## Purpose

Provide specialized skills for performance optimization including profiling, caching, and monitoring.

## Skills

### Frontend Performance Skill

```
Purpose: Optimize frontend performance
Thinking Model: Measure first, optimize bottlenecks
Workflow: 1. Profile 2. Identify bottlenecks 3. Optimize 4. Verify
Rules: Core Web Vitals, bundle optimization, rendering optimization
Checklist: LCP, INP, CLS, bundle size, rendering performance
Decision Tree: Based on performance metrics and user impact
Anti-Patterns: Premature optimization, over-memoization, large bundles
References: Web.dev, Core Web Vitals, Lighthouse
```

### Backend Performance Skill

```
Purpose: Optimize backend performance
Thinking Model: Profile before optimizing, measure impact
Workflow: 1. Profile 2. Identify bottlenecks 3. Optimize 4. Verify
Rules: Database optimization, caching, connection pooling
Checklist: Query performance, caching, connection pooling, monitoring
Decision Tree: Based on performance metrics and resource usage
Anti-Patterns: N+1 queries, no caching, synchronous operations
References: Node.js Performance, PostgreSQL Performance
```

### Caching Strategy Skill

```
Purpose: Implement effective caching
Thinking Model: Cache what changes rarely, invalidate correctly
Workflow: 1. Identify cacheable data 2. Choose strategy 3. Implement 4. Monitor
Rules: TTL-based, event-based, or write-through based on needs
Checklist: Cache keys, TTL, invalidation, monitoring
Decision Tree: Based on data volatility and consistency needs
Anti-Patterns: Over-caching, no invalidation, cache stampede
References: Redis Docs, HTTP Caching, Cache-Control
```

### Database Performance Skill

```
Purpose: Optimize database performance
Thinking Model: Indexes speed reads, slow writes
Workflow: 1. Profile queries 2. Add indexes 3. Optimize queries 4. Monitor
Rules: Index strategically, avoid N+1, use connection pooling
Checklist: Indexes, query plans, connection pooling, monitoring
Decision Tree: Based on query patterns and data volume
Anti-Patterns: Missing indexes, N+1 queries, no monitoring
References: PostgreSQL Performance, Use The Index Luke
```

## Common Performance Patterns

### Debounce

```typescript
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
```

### Throttle

```typescript
function throttle<T extends (...args: any[]) => any>(
  fn: T,
  limit: number
): (...args: Parameters<T>) => void {
  let inThrottle: boolean;
  return (...args) => {
    if (!inThrottle) {
      fn(...args);
      inThrottle = true;
      setTimeout(() => (inThrottle = false), limit);
    }
  };
}
```

### Memoization

```typescript
function memoize<T extends (...args: any[]) => any>(fn: T): T {
  const cache = new Map();
  return ((...args: any[]) => {
    const key = JSON.stringify(args);
    if (cache.has(key)) {
      return cache.get(key);
    }
    const result = fn(...args);
    cache.set(key, result);
    return result;
  }) as T;
}
```

## References

- Web.dev Performance
- Core Web Vitals
- Lighthouse Documentation
- Node.js Performance Best Practices
