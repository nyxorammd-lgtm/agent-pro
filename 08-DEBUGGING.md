# DEBUGGING

## Systematic Debugging Methodology

---

## Purpose

Define a structured approach to finding and fixing bugs. Debugging is a skill that can be learned and improved systematically.

## Scope

All debugging activities across frontend, backend, database, and infrastructure.

## Core Principles

1. **Reproduce first** — If you can't reproduce it, you can't fix it
2. **Understand before fixing** — Know WHY before you know HOW
3. **Change one thing at a time** — Isolate variables
4. **Use tools, not guesses** — Measure, don't assume
5. **Document findings** — Future you will thank present you

## The Debugging Process

### Phase 1: Reproduce

```
1. What is the exact error message?
2. What are the steps to reproduce?
3. What is the expected behavior?
4. What is the actual behavior?
5. What environment does it occur in?
6. Is it consistent or intermittent?
7. When did it start happening?
```

### Phase 2: Isolate

```
1. What changed recently?
2. Which layer is affected? (UI/API/DB/Infra)
3. Which specific component/function is failing?
4. What are the input values?
5. What is the output at each step?
6. Can you reproduce with minimal inputs?
```

### Phase 3: Hypothesize

```
1. List possible causes (rank by likelihood)
2. Design experiments to test each hypothesis
3. Start with most likely cause
4. Be prepared to discard hypotheses
5. Don't fall in love with your first theory
```

### Phase 4: Fix

```
1. Make the minimal change that fixes the issue
2. Verify the fix works
3. Verify no regressions
4. Add a test to prevent recurrence
5. Document the fix
```

### Phase 5: Learn

```
1. What was the root cause?
2. Why wasn't it caught earlier?
3. How can we prevent similar issues?
4. What did we learn?
5. What should we monitor?
```

## Debugging Tools

### Frontend

```typescript
// Browser DevTools
// 1. Console —.log, warn, error, table, group
// 2. Network — Check requests, responses, timing
// 3. Elements — Inspect DOM, styles, layout
// 4. Performance — Profile rendering, painting
// 5. Application — Check storage, service workers

// React DevTools
// 1. Component tree — See component hierarchy
// 2. Props/State — Inspect current values
// 3. Profiler — Identify slow renders
// 4. Hooks — Debug custom hooks

// Debugging techniques
console.log('DEBUG:', { variable1, variable2 });
console.table(arrayOfObjects);
console.group('Operation Name');
console.time('Operation');
// ... code ...
console.timeEnd('Operation');
console.groupEnd();
```

### Backend

```typescript
// Node.js Inspector
// node --inspect server.js
// chrome://inspect in Chrome

// Debugging techniques
// 1. Strategic logging
logger.debug('Processing request', { requestId, userId, action });

// 2. Error stack traces
try {
  await riskyOperation();
} catch (error) {
  console.error('Stack trace:', error.stack);
  throw error;
}

// 3. Process monitoring
process.on('unhandledRejection', (reason, promise) => {
  console.error('Unhandled Rejection:', reason);
});

// 4. Memory profiling
const used = process.memoryUsage();
console.log('Memory:', {
  rss: `${Math.round(used.rss / 1024 / 1024)} MB`,
  heapTotal: `${Math.round(used.heapTotal / 1024 / 1024)} MB`,
  heapUsed: `${Math.round(used.heapUsed / 1024 / 1024)} MB`,
});
```

### Database

```sql
-- PostgreSQL debugging
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'test@example.com';

-- Check slow queries
SELECT query, mean_time, calls
FROM pg_stat_statements
ORDER BY mean_time DESC
LIMIT 10;

-- Check locks
SELECT blocked_locks.pid AS blocked_pid,
       blocking_locks.pid AS blocking_pid
FROM pg_catalog.pg_locks blocked_locks
JOIN pg_catalog.pg_locks blocking_locks
  ON blocked_locks.locktype = blocking_locks.locktype
  AND blocked_locks.relation = blocking_locks.relation;
```

## Common Bug Categories

### Frontend Bugs

1. **Stale closures** — Variable captures old value
2. **Missing dependencies** — useEffect missing deps
3. **Re-render loops** — State updates in render
4. **Memory leaks** — Uncleaned subscriptions
5. **Race conditions** — Out-of-order async operations

```typescript
// Stale closure fix
useEffect(() => {
  const handler = () => {
    console.log(count); // OLD: captures initial count
    console.log(countRef.current); // NEW: always current
  };
  // ...
}, [count]);

// Memory leak fix
useEffect(() => {
  const subscription = observable.subscribe(handler);
  return () => subscription.unsubscribe(); // Cleanup
}, []);
```

### Backend Bugs

1. **Race conditions** — Concurrent modifications
2. **Connection leaks** — Unclosed database connections
3. **Missing error handling** — Unhandled promise rejections
4. **Timeout issues** — No timeout on external calls
5. **N+1 queries** — Fetching related data in loops

```typescript
// N+1 query fix
// BAD
const users = await db.user.findMany();
for (const user of users) {
  user.posts = await db.post.findMany({ where: { userId: user.id } });
}

// GOOD
const users = await db.user.findMany({
  include: { posts: true },
});
```

### Database Bugs

1. **Missing indexes** — Slow queries
2. **N+1 queries** — Inefficient data loading
3. **Missing transactions** — Inconsistent state
4. **Deadlocks** — Circular lock dependencies
5. **Data type mismatches** — Implicit conversions

## Debugging Checklist

- [ ] Can you reproduce the issue?
- [ ] Have you checked the logs?
- [ ] Have you checked the network tab?
- [ ] Have you verified the database state?
- [ ] Have you checked for recent changes?
- [ ] Have you tested with different inputs?
- [ ] Have you checked the environment?
- [ ] Have you checked for race conditions?
- [ ] Have you checked for memory leaks?
- [ ] Have you verified the fix doesn't break other features?

## Anti-Patterns in Debugging

1. **Rubber duck debugging without structure** — Talk through systematically
2. **Binary search debugging** — Comment out code randomly
3. **Shotgun approach** — Change everything at once
4. **Premature optimization** — Fix performance before fixing correctness
5. **Copy-paste solutions** — Understand before applying
6. **Ignoring error messages** — Read them carefully
7. **Not checking the basics** — Typos, wrong env vars, expired tokens

## References

- Debugging by David Agans
- How to Debug (Steve McConnell)
- The Art of Debugging
- Chrome DevTools Documentation
- Node.js Debugging Guide
