# CLOUDFLARE

## Cloudflare Services Guide

---

## Purpose

Define Cloudflare services usage including CDN, Workers, Pages, R2, D1, Zero Trust, and security features. Cloudflare provides edge computing, security, and performance services.

## Scope

All Cloudflare service integration.

## Core Principles

1. **Edge-first** — Push compute closer to users
2. **Security by default** — Enable all security features
3. **Performance optimization** — Leverage edge caching
4. **Cost efficiency** — Use free tier effectively
5. **Reliability** — Cloudflare's global network

## Core Services

### CDN & Caching

```
Cache Levels:
├── Standard (default) — Cache static assets
├── Simplified — Cache based on extension
└── Aggressive — Cache everything possible

Cache Rules:
├── Static assets (JS, CSS, images): 1 month
├── API responses: No cache (or short TTL)
├── HTML pages: Short TTL with revalidation
└── Custom rules per path
```

```javascript
// Cloudflare Workers for custom caching
export default {
  async fetch(request, env) {
    const cache = caches.default;
    let response = await cache.match(request);

    if (!response) {
      response = await fetch(request);
      response = new Response(response.body, response);
      response.headers.set('Cache-Control', 'public, max-age=3600');
      await cache.put(request, response.clone());
    }

    return response;
  },
};
```

### Workers (Edge Computing)

```javascript
// Worker script
export default {
  async fetch(request, env) {
    const url = new URL(request.url);

    // Route handling
    if (url.pathname === '/api/hello') {
      return new Response(JSON.stringify({ message: 'Hello from edge!' }), {
        headers: { 'Content-Type': 'application/json' },
      });
    }

    // KV storage
    if (url.pathname === '/api/kv') {
      const key = url.searchParams.get('key');
      const value = await env.MY_KV.get(key);
      return new Response(JSON.stringify({ key, value }));
    }

    // D1 database
    if (url.pathname === '/api/users') {
      const { results } = await env.DB.prepare(
        'SELECT * FROM users LIMIT 10'
      ).all();
      return Response.json(results);
    }

    return fetch(request);
  },
};
```

### Pages (Static & SSR Hosting)

```javascript
// next.config.js for Cloudflare Pages
module.exports = {
  output: 'standalone',
  experimental: {
    runtime: 'edge',
  },
};
```

### R2 (Object Storage)

```javascript
// R2 for file uploads
export default {
  async fetch(request, env) {
    if (request.method === 'PUT') {
      const key = new URL(request.url).searchParams.get('key');
      await env.MY_BUCKET.put(key, request.body);
      return new Response('Uploaded');
    }

    if (request.method === 'GET') {
      const key = new URL(request.url).searchParams.get('key');
      const object = await env.MY_BUCKET.get(key);
      if (!object) return new Response('Not found', { status: 404 });
      return new Response(object.body);
    }
  },
};
```

### D1 (SQL Database)

```sql
-- D1 is SQLite at the edge
CREATE TABLE users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  email TEXT NOT NULL UNIQUE,
  name TEXT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);
```

### Zero Trust

```
Zero Trust Features:
├── Access policies (identity-based)
├── Device posture checks
├── Network location
├── Gateway (DNS, HTTP, Network)
└── Browser isolation

Access Policy Example:
├── Require company email
├── Require MFA
├── Check device health
└── Allow specific countries
```

## Security Features

### WAF (Web Application Firewall)

```
WAF Rules:
├── SQL injection protection
├── XSS protection
├── Rate limiting
├── Bot management
├── Custom rules
└── Managed rulesets
```

### DDoS Protection

```
DDoS Mitigation:
├── L3/L4 DDoS (network layer)
├── L7 DDoS (application layer)
├── Always-on protection
├── Automatic mitigation
└── Custom rules
```

### Rate Limiting

```
Rate Limiting Rules:
├── Per IP address
├── Per API key
├── Per endpoint
├── Custom thresholds
└── Action: block, challenge, or log
```

## Performance Optimization

```
Optimization Features:
├── Minification (JS, CSS, HTML)
├── Brotli compression
├── Image optimization (Polish)
├── Rocket Loader (async JS)
├── HTTP/2 and HTTP/3
├── TLS 1.3
└── Early hints (103)
```

## Common Mistakes

1. **Not enabling all security features** — Leave defaults
2. **No cache rules** — Inefficient caching
3. **Not using Workers** — Missing edge opportunities
4. **No monitoring** — Blind to attacks
5. **Not testing WAF rules** — Breaking legitimate traffic
6. **Ignoring free tier limits** — Unexpected costs
7. **No DNS failover** — Single point of failure
8. **Not using R2** — Missing S3 alternative

## Anti-Patterns

1. **Over-caching** — Serving stale content
2. **No cache invalidation** — Outdated content
3. **Bypassing Cloudflare** — Direct origin access
4. **No security headers** — Missing protections
5. **Ignoring analytics** — Missing insights
6. **Not using Pages** — Missing edge hosting
7. **Hardcoded secrets** — Using environment variables instead
8. **No load testing** — Unprepared for traffic

## References

- Cloudflare Documentation
- Workers Documentation
- Pages Documentation
- R2 Documentation
- D1 Documentation
- Zero Trust Documentation
