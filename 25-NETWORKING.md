# NETWORKING

## Networking Fundamentals Guide

---

## Purpose

Define networking concepts, protocols, and best practices for web applications. Understanding networking is essential for building performant, secure, and reliable systems.

## Scope

All networking in web applications.

## Core Principles

1. **Defense in depth** — Multiple layers of security
2. **Minimize latency** — Every millisecond matters
3. **Maximize reliability** — Design for failure
4. **Encrypt everything** — TLS everywhere
5. **Monitor traffic** — Know what's happening

## TCP/IP Fundamentals

### OSI Model

```
Layer 7: Application    → HTTP, HTTPS, WebSocket, DNS
Layer 6: Presentation   → TLS/SSL, Compression
Layer 5: Session        → Session management
Layer 4: Transport      → TCP, UDP
Layer 3: Network        → IP, ICMP, Routing
Layer 2: Data Link      → Ethernet, MAC addresses
Layer 1: Physical       → Cables, switches
```

### HTTP/HTTPS

```
Request:
GET /api/users HTTP/1.1
Host: example.com
Authorization: Bearer token123
Accept: application/json

Response:
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: max-age=3600

{"data": [...]}
```

### HTTP Methods

```
GET    → Read resource (idempotent, safe)
POST   → Create resource (not idempotent)
PUT    → Replace resource (idempotent)
PATCH  → Partial update (not idempotent)
DELETE → Remove resource (idempotent)
OPTIONS → Describe communication options
HEAD   → GET without response body
```

### Status Codes

```
1xx: Informational
├── 100 Continue
├── 101 Switching Protocols
└── 102 Processing

2xx: Success
├── 200 OK
├── 201 Created
├── 202 Accepted
├── 204 No Content
└── 206 Partial Content

3xx: Redirection
├── 301 Moved Permanently
├── 302 Found
├── 304 Not Modified
├── 307 Temporary Redirect
└── 308 Permanent Redirect

4xx: Client Error
├── 400 Bad Request
├── 401 Unauthorized
├── 403 Forbidden
├── 404 Not Found
├── 405 Method Not Allowed
├── 408 Request Timeout
├── 409 Conflict
├── 422 Unprocessable Entity
├── 429 Too Many Requests
└── 451 Unavailable For Legal Reasons

5xx: Server Error
├── 500 Internal Server Error
├── 502 Bad Gateway
├── 503 Service Unavailable
├── 504 Gateway Timeout
└── 507 Insufficient Storage
```

## DNS

```
DNS Resolution Process:
1. Browser cache
2. OS cache
3. Router cache
4. ISP DNS server
5. Root nameserver
6. TLD nameserver
7. Authoritative nameserver

Record Types:
A     → IPv4 address
AAAA  → IPv6 address
CNAME → Canonical name (alias)
MX    → Mail exchange
TXT   → Text record
SRV   → Service location
NS    → Nameserver
```

## TLS/SSL

```
TLS Handshake:
1. Client Hello (supported ciphers)
2. Server Hello (selected cipher)
3. Certificate exchange
4. Key exchange
5. Encrypted communication

Certificate Types:
DV (Domain Validated)     → Basic validation
OV (Organization Validated) → Organization verified
EV (Extended Validation)   → Extended verification
```

## Load Balancing

```
Algorithms:
Round Robin        → Requests distributed equally
Least Connections  → Routes to least busy server
IP Hash            → Same client → same server
Weighted           → Distribute based on weights

Health Checks:
HTTP Health Check  → GET /health
TCP Health Check   → Connect to port
Custom Check      → Application-specific
```

## CDN (Content Delivery Network)

```
How CDN Works:
1. User requests content
2. DNS resolves to nearest edge server
3. Edge server checks cache
4. If cached → serve directly
5. If not → fetch from origin, cache, serve

Benefits:
├── Reduced latency
├── Reduced bandwidth
├── DDoS protection
├── SSL termination
└── High availability
```

## WebSocket

```
WebSocket Connection:
1. Client sends HTTP upgrade request
2. Server upgrades to WebSocket
3. Bidirectional communication begins
4. Connection maintained until closed

Use Cases:
├── Real-time updates
├── Chat applications
├── Live notifications
├── Multiplayer games
└── Collaborative editing
```

## Security

### HTTPS Configuration

```nginx
# Nginx SSL configuration
ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256;
ssl_prefer_server_ciphers off;

# HSTS
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

### DDoS Protection

```
Protection Layers:
1. Network layer (firewalls, rate limiting)
2. Application layer (WAF, CAPTCHA)
3. CDN (Cloudflare, AWS CloudFront)
4. Origin server (auto-scaling)
```

## Performance

### Connection Optimization

```
Keep-Alive:
├── Reuse TCP connections
├── Reduce latency
└── Configure timeout appropriately

HTTP/2:
├── Multiplexing (parallel requests)
├── Header compression
├── Server push
└── Binary protocol

HTTP/3 (QUIC):
├── UDP-based
├── Faster handshakes
├── Better performance on lossy networks
└── 0-RTT connection
```

## Common Mistakes

1. **No HTTPS** — Data transmitted in plaintext
2. **Missing HSTS** — Doesn't force HTTPS
3. **No rate limiting** — Allows abuse
4. **No connection pooling** — Wastes resources
5. **No timeouts** — Requests hang forever
6. **No DNS failover** — Single point of failure
7. **No CDN** — High latency for distant users
8. **No monitoring** — Blind to network issues

## Anti-Patterns

1. **HTTP/1.0** — No connection reuse
2. **No compression** — Wasted bandwidth
3. **No caching** — Unnecessary requests
4. **Large payloads** — Slow transfers
5. **Synchronous requests** — Blocking operations
6. **No retry logic** — Transient failures cause errors
7. **Hardcoded IPs** — Fragile configuration
8. **No DNS TTL management** — Slow failover

## References

- HTTP/2 Specification
- TLS 1.3 Specification
- MDN Web Docs: HTTP
- High Performance Browser Networking
- TCP/IP Illustrated
