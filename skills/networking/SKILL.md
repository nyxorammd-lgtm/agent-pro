# Networking Skills

## Networking Skills Collection

---

## Purpose

Provide specialized skills for networking including protocols, security, and optimization.

## Skills

### HTTP Protocol Skill

```
Purpose: Understand and optimize HTTP communication
Thinking Model: HTTP is the foundation of web communication
Workflow: 1. Understand requirements 2. Choose protocol 3. Implement 4. Optimize
Rules: Use HTTP/2, implement proper caching, use compression
Checklist: Methods, status codes, headers, caching, compression
Decision Tree: Based on performance and compatibility needs
Anti-Patterns: No compression, no caching, HTTP/1.0
References: HTTP/2 Specification, MDN HTTP Documentation
```

### TLS/SSL Skill

```
Purpose: Implement secure TLS/SSL configuration
Thinking Model: Encrypt everything, use modern standards
Workflow: 1. Get certificate 2. Configure TLS 3. Test 4. Monitor
Rules: Use TLS 1.3, proper cipher suites, HSTS
Checklist: Certificate, protocols, cipher suites, HSTS
Decision Tree: Based on security requirements and compatibility
Anti-Patterns: Weak ciphers, no HSTS, expired certificates
References: Mozilla SSL Configuration, Let's Encrypt
```

### DNS Skill

```
Purpose: Configure and optimize DNS
Thinking Model: DNS is the phonebook of the internet
Workflow: 1. Choose provider 2. Configure records 3. Optimize 4. Monitor
Rules: Use proper TTL, implement DNS failover, monitor resolution
Checklist: Records, TTL, failover, monitoring
Decision Tree: Based on availability and performance needs
Anti-Patterns: No failover, high TTL, single provider
References: DNS Documentation, Cloudflare DNS
```

### Load Balancing Skill

```
Purpose: Distribute traffic effectively
Thinking Model: No single point of failure
Workflow: 1. Choose algorithm 2. Configure 3. Test 4. Monitor
Rules: Health checks, session affinity, graceful degradation
Checklist: Algorithm, health checks, session affinity, monitoring
Decision Tree: Based on application type and traffic patterns
Anti-Patterns: No health checks, sticky sessions, no failover
References: Nginx Load Balancing, HAProxy
```

## Common Networking Patterns

### Keep-Alive

```nginx
# Nginx keep-alive configuration
keepalive_timeout 65;
keepalive_requests 1000;
```

### Compression

```nginx
# Nginx compression
gzip on;
gzip_vary on;
gzip_proxied any;
gzip_comp_level 6;
gzip_types text/plain text/css application/json application/javascript;
```

### Connection Pooling

```typescript
// Database connection pooling
const pool = new Pool({
  max: 20,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
});
```

## References

- HTTP/2 Specification
- TLS 1.3 Specification
- MDN Web Docs: HTTP
- High Performance Browser Networking
