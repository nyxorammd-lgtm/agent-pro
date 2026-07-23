# SECURITY

## Security Engineering Guide

---

## Purpose

Define security engineering practices, threat modeling, and secure coding guidelines. Security is not a feature — it's a requirement for every line of code.

## Scope

All security considerations in software development.

## Core Principles

1. **Defense in depth** — Multiple layers of security
2. **Least privilege** — Minimum necessary permissions
3. **Secure by default** — Default to secure configurations
4. **Never trust input** — Validate and sanitize everything
5. **Security is everyone's job** — Not just the security team

## Threat Modeling

### STRIDE Framework

```
S — Spoofing        → Authentication
T — Tampering       → Integrity controls
R — Repudiation     → Logging and auditing
I — Information disclosure → Encryption, access control
D — Denial of service → Rate limiting, resource limits
E — Elevation of privilege → Authorization
```

### Threat Assessment Process

```
1. Identify assets (what are we protecting?)
2. Identify threats (what could go wrong?)
3. Identify vulnerabilities (what weaknesses exist?)
4. Assess risk (likelihood × impact)
5. Implement controls (how do we mitigate?)
6. Verify controls (do they work?)
```

## Secure Coding Practices

```
❌ NEVER DO THIS:
const query = `SELECT * FROM users WHERE id = '${userId}'`;
// SQL INJECTION — userId could be: '; DROP TABLE users; --

✅ ALWAYS DO THIS:
const user = await prisma.user.findUnique({
  where: { id: userId },  // Parameterized — safe
});

WHY: Parameterized queries prevent SQL injection by separating code from data
```

### Input Validation

```typescript
// Always validate at system boundaries
import { z } from 'zod';

const CreateUserSchema = z.object({
  email: z.string().email().max(255),
  name: z.string().min(1).max(100).regex(/^[a-zA-Z\s]+$/),
  password: z.string().min(8).max(128),
});

// Validate before processing
function createUser(input: unknown) {
  const validated = CreateUserSchema.parse(input); // Throws on invalid
  // Now safe to use validated data
}
```

### SQL Injection Prevention

```typescript
// NEVER: String concatenation
const query = `SELECT * FROM users WHERE id = '${userId}'`; // ❌

// ALWAYS: Parameterized queries
const user = await prisma.user.findUnique({
  where: { id: userId }, // ✅
});

// Raw queries with parameters
const user = await prisma.$queryRaw`
  SELECT * FROM users WHERE id = ${userId}
`; // ✅
```

### XSS Prevention

```typescript
// NEVER: Direct HTML insertion
element.innerHTML = userInput; // ❌

// ALWAYS: Text content or sanitize
element.textContent = userInput; // ✅

// For rich text, use a sanitizer
import DOMPurify from 'dompurify';
element.innerHTML = DOMPurify.sanitize(userInput); // ✅

// React escapes by default
<div>{userInput}</div> // ✅ (React auto-escapes)

// DANGEROUS: Only when you trust the source
<div dangerouslySetInnerHTML={{ __html: trustedHtml }} /> // ⚠️
```

### Authentication

```typescript
// Password hashing
import bcrypt from 'bcrypt';

const SALT_ROUNDS = 12;

async function hashPassword(password: string): Promise<string> {
  return bcrypt.hash(password, SALT_ROUNDS);
}

async function verifyPassword(password: string, hash: string): Promise<boolean> {
  return bcrypt.compare(password, hash);
}

// JWT best practices
import jwt from 'jsonwebtoken';

function generateToken(userId: string): string {
  return jwt.sign(
    { userId },
    process.env.JWT_SECRET,
    { expiresIn: '1h', algorithm: 'HS256' }
  );
}

function verifyToken(token: string): { userId: string } {
  return jwt.verify(token, process.env.JWT_SECRET) as { userId: string };
}
```

### Authorization

```typescript
// RBAC implementation
type Role = 'admin' | 'user' | 'guest';

const permissions: Record<Role, string[]> = {
  admin: ['read', 'write', 'delete', 'manage'],
  user: ['read', 'write'],
  guest: ['read'],
};

function authorize(userRole: Role, requiredPermission: string): boolean {
  return permissions[userRole]?.includes(requiredPermission) ?? false;
}

// Middleware
function requirePermission(permission: string) {
  return (req: Request, res: Response, next: NextFunction) => {
    if (!authorize(req.user.role, permission)) {
      return res.status(403).json({ error: 'Forbidden' });
    }
    next();
  };
}
```

### Data Protection

```typescript
// Encrypt sensitive data at rest
import crypto from 'crypto';

const ALGORITHM = 'aes-256-gcm';

function encrypt(text: string, secret: string): string {
  const key = crypto.scryptSync(secret, 'salt', 32);
  const iv = crypto.randomBytes(16);
  const cipher = crypto.createCipheriv(ALGORITHM, key, iv);
  let encrypted = cipher.update(text, 'utf8', 'hex');
  encrypted += cipher.final('hex');
  const authTag = cipher.getAuthTag();
  return `${iv.toString('hex')}:${authTag.toString('hex')}:${encrypted}`;
}

function decrypt(encryptedText: string, secret: string): string {
  const [ivHex, authTagHex, encrypted] = encryptedText.split(':');
  const key = crypto.scryptSync(secret, 'salt', 32);
  const iv = Buffer.from(ivHex, 'hex');
  const authTag = Buffer.from(authTagHex, 'hex');
  const decipher = crypto.createDecipheriv(ALGORITHM, key, iv);
  decipher.setAuthTag(authTag);
  let decrypted = decipher.update(encrypted, 'hex', 'utf8');
  decrypted += decipher.final('utf8');
  return decrypted;
}
```

### Rate Limiting

```typescript
// Token bucket algorithm
class TokenBucket {
  private tokens: number;
  private lastRefill: number;

  constructor(
    private capacity: number,
    private refillRate: number, // tokens per second
  ) {
    this.tokens = capacity;
    this.lastRefill = Date.now();
  }

  consume(): boolean {
    this.refill();
    if (this.tokens >= 1) {
      this.tokens -= 1;
      return true;
    }
    return false;
  }

  private refill() {
    const now = Date.now();
    const elapsed = (now - this.lastRefill) / 1000;
    this.tokens = Math.min(this.capacity, this.tokens + elapsed * this.refillRate);
    this.lastRefill = now;
  }
}
```

### Security Headers

```typescript
// Express/Fastify security headers
app.use(helmet());
app.use(cors({ origin: process.env.ALLOWED_ORIGINS?.split(',') }));

// Content Security Policy
app.use((req, res, next) => {
  res.setHeader(
    'Content-Security-Policy',
    "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'"
  );
  next();
});
```

## Security Checklist

```
□ Input validated at all boundaries
□ SQL queries parameterized
□ Output escaped for XSS prevention
□ Authentication on all protected routes
□ Authorization checked for all operations
□ Sensitive data encrypted at rest
□ HTTPS enforced
□ Security headers configured
□ Rate limiting implemented
□ Secrets not in code or version control
□ Dependencies scanned for vulnerabilities
□ Error messages don't leak internal details
□ Logging doesn't include sensitive data
□ CORS properly configured
□ CSRF protection enabled
```

## Common Mistakes

1. **Hardcoded secrets** — Use environment variables
2. **Client-side only validation** — Always validate server-side
3. **Missing rate limiting** — Allows brute force attacks
4. **Verbose error messages** — Leaks implementation details
5. **No HTTPS** — Data transmitted in plaintext
6. **Weak passwords** — No complexity requirements
7. **Missing CSRF protection** — Cross-site request forgery
8. **Logging sensitive data** — Passwords, tokens in logs

## Anti-Patterns

1. **Security by obscurity** — Hiding implementation details
2. **Rolling your own crypto** — Use established libraries
3. **Trusting client-side** — Always validate server-side
4. **Ignoring warnings** — Security warnings matter
5. **No security testing** — Penetration testing required
6. **Storing passwords in plaintext** — Always hash
7. **Using deprecated algorithms** — MD5, SHA1 for security
8. **No incident response plan** — Prepare for breaches

## References

- OWASP Top 10
- OWASP ASVS
- NIST Cybersecurity Framework
- CWE/SANS Top 25
- Node.js Security Checklist
- Express Security Best Practices
