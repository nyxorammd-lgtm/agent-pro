# AUTH

## Authentication & Authorization Guide

---

## Purpose

Define authentication and authorization patterns, JWT best practices, OAuth 2.0 implementation, RBAC, session management, MFA, and SSO. Auth is the gatekeeper of your application.

## Scope

All authentication and authorization systems.

## Core Principles

1. **Never roll your own auth** — Use established libraries
2. **Defense in depth** — Multiple layers of security
3. **Least privilege** — Minimum necessary permissions
4. **Secure by default** — Default to deny
5. **Audit everything** — Log all auth events

## Authentication Methods

```
❌ NEVER DO THIS:
// Storing token in localStorage (XSS vulnerable)
localStorage.setItem('token', jwt);
// Any XSS attack can steal this token

✅ ALWAYS DO THIS:
// Storing token in httpOnly cookie (XSS safe)
res.cookie('token', jwt, {
  httpOnly: true,   // JavaScript can't access
  secure: true,     // HTTPS only
  sameSite: 'lax',  // CSRF protection
});

WHY: httpOnly cookies are immune to XSS attacks, localStorage is not
```

### JWT (JSON Web Tokens)

```typescript
// Token structure
// Header.Payload.Signature

// Generate token
import jwt from 'jsonwebtoken';

interface TokenPayload {
  userId: string;
  email: string;
  role: Role;
}

function generateAccessToken(payload: TokenPayload): string {
  const secret = process.env.JWT_SECRET;
  if (!secret) throw new Error('JWT_SECRET environment variable is required');
  return jwt.sign(payload, secret, {
    expiresIn: '15m',
    algorithm: 'HS256',
  });
}

function generateRefreshToken(userId: string): string {
  const secret = process.env.JWT_REFRESH_SECRET;
  if (!secret) throw new Error('JWT_REFRESH_SECRET environment variable is required');
  return jwt.sign({ userId }, secret, {
    expiresIn: '7d',
    algorithm: 'HS256',
  });
}

// Verify token
function verifyAccessToken(token: string): TokenPayload {
  const secret = process.env.JWT_SECRET;
  if (!secret) throw new Error('JWT_SECRET environment variable is required');
  return jwt.verify(token, secret) as TokenPayload;
}

// Token refresh flow
app.post('/auth/refresh', async (req, res) => {
  const { refreshToken } = req.body;

  try {
    const payload = jwt.verify(refreshToken, process.env.JWT_REFRESH_SECRET);
    const user = await db.user.findUnique({ where: { id: payload.userId } });

    if (!user || user.refreshToken !== refreshToken) {
      return res.status(401).json({ error: 'Invalid refresh token' });
    }

    const newAccessToken = generateAccessToken({
      userId: user.id,
      email: user.email,
      role: user.role,
    });

    res.json({ accessToken: newAccessToken });
  } catch (error) {
    res.status(401).json({ error: 'Invalid token' });
  }
});
```

### Session-Based Authentication

```typescript
import session from 'express-session';
import RedisStore from 'connect-redis';

// Session configuration
app.use(session({
  store: new RedisStore({ client: redisClient }),
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    secure: process.env.NODE_ENV === 'production',
    httpOnly: true,
    maxAge: 24 * 60 * 60 * 1000, // 1 day
    sameSite: 'lax',
  },
}));

// Login
app.post('/auth/login', async (req, res) => {
  const { email, password } = req.body;
  const user = await authenticateUser(email, password);

  if (!user) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }

  req.session.userId = user.id;
  res.json({ user: { id: user.id, email: user.email } });
});
```

### OAuth 2.0

```typescript
// OAuth 2.0 Authorization Code Flow
// 1. Redirect to authorization server
// 2. User authorizes
// 3. Authorization server redirects back with code
// 4. Exchange code for tokens

// NextAuth.js implementation
import NextAuth from 'next-auth';
import GitHub from 'next-auth/providers/github';
import Google from 'next-auth/providers/google';

export const { handlers, signIn, signOut, auth } = NextAuth({
  providers: [
    GitHub({
      clientId: process.env.GITHUB_ID,
      clientSecret: process.env.GITHUB_SECRET,
    }),
    Google({
      clientId: process.env.GOOGLE_ID,
      clientSecret: process.env.GOOGLE_SECRET,
    }),
  ],
  callbacks: {
    async jwt({ token, user }) {
      if (user) {
        token.role = user.role;
      }
      return token;
    },
    async session({ session, token }) {
      session.user.role = token.role;
      return session;
    },
  },
});
```

## Authorization

### RBAC (Role-Based Access Control)

```typescript
// Role definitions
enum Role {
  GUEST = 'guest',
  USER = 'user',
  EDITOR = 'editor',
  ADMIN = 'admin',
}

// Permission matrix
const permissions: Record<Role, string[]> = {
  [Role.GUEST]: ['read:public'],
  [Role.USER]: ['read:public', 'read:own', 'write:own'],
  [Role.EDITOR]: ['read:public', 'read:own', 'write:own', 'write:any'],
  [Role.ADMIN]: ['read:public', 'read:own', 'write:own', 'write:any', 'delete:any', 'manage'],
};

// Middleware
function authorize(...requiredPermissions: string[]) {
  return (req: Request, res: Response, next: NextFunction) => {
    const userRole = req.user.role;
    const userPermissions = permissions[userRole];

    const hasPermission = requiredPermissions.every(
      perm => userPermissions.includes(perm)
    );

    if (!hasPermission) {
      return res.status(403).json({ error: 'Forbidden' });
    }

    next();
  };
}

// Usage
app.get('/api/users', authorize('read:any'), listUsers);
app.delete('/api/users/:id', authorize('delete:any'), deleteUser);
```

### ABAC (Attribute-Based Access Control)

```typescript
// More fine-grained than RBAC
interface Policy {
  subject: { role: string; department: string };
  action: string;
  resource: { type: string; owner: string; department: string };
  condition?: (context: any) => boolean;
}

const policies: Policy[] = [
  {
    subject: { role: 'admin', department: '*' },
    action: 'delete',
    resource: { type: '*', owner: '*', department: '*' },
  },
  {
    subject: { role: 'user', department: 'engineering' },
    action: 'write',
    resource: { type: 'document', owner: '${subject.id}', department: 'engineering' },
  },
];

function evaluatePolicy(user: User, action: string, resource: Resource): boolean {
  return policies.some(policy =>
    matchRole(user.role, policy.subject.role) &&
    matchDepartment(user.department, policy.subject.department) &&
    action === policy.action &&
    matchResource(resource, policy.resource)
  );
}
```

## Multi-Factor Authentication (MFA)

```typescript
// TOTP (Time-based One-Time Password)
import speakeasy from 'speakeasy';

// Generate secret
function generateMFASecret(userId: string) {
  const secret = speakeasy.generateSecret({
    name: `MyApp:${userId}`,
    issuer: 'MyApp',
  });
  return secret;
}

// Verify token
function verifyMFAToken(secret: string, token: string): boolean {
  return speakeasy.totp.verify({
    secret,
    encoding: 'base32',
    token,
    window: 1, // Allow 1 step variance
  });
}

// Setup flow
app.post('/auth/mfa/setup', async (req, res) => {
  const secret = generateMFASecret(req.user.id);
  await db.user.update({
    where: { id: req.user.id },
    data: { mfaSecret: secret.base32 },
  });

  const qrCodeUrl = secret.otpauth_url;
  res.json({ qrCodeUrl, secret: secret.base32 });
});

// Verification flow
app.post('/auth/mfa/verify', async (req, res) => {
  const { token } = req.body;
  const user = await db.user.findUnique({ where: { id: req.user.id } });

  if (verifyMFAToken(user.mfaSecret, token)) {
    await db.user.update({
      where: { id: req.user.id },
      data: { mfaEnabled: true },
    });
    res.json({ success: true });
  } else {
    res.status(401).json({ error: 'Invalid token' });
  }
});
```

## Session Management

```typescript
// Session security
const sessionConfig = {
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    secure: process.env.NODE_ENV === 'production', // HTTPS only
    httpOnly: true, // Not accessible via JavaScript
    maxAge: 24 * 60 * 60 * 1000, // 1 day
    sameSite: 'lax', // CSRF protection
  },
};

// Session invalidation
app.post('/auth/logout', (req, res) => {
  req.session.destroy((err) => {
    if (err) {
      return res.status(500).json({ error: 'Logout failed' });
    }
    res.clearCookie('connect.sid');
    res.json({ success: true });
  });
});
```

## Common Mistakes

1. **Rolling your own auth** — Use established libraries
2. **Weak passwords** — Enforce complexity requirements
3. **No rate limiting on login** — Allows brute force
4. **Missing MFA** — Single factor is not enough
5. **Tokens without expiration** — Unlimited access
6. **Storing tokens in localStorage** — XSS vulnerable
7. **No session invalidation** — Logout doesn't work
8. **Missing CSRF protection** — Cross-site request forgery

## Anti-Patterns

1. **Security questions** — Insecure recovery method
2. **Password hints** — Leaks password information
3. **Emailing passwords** — Insecure transmission
4. **Storing passwords in plaintext** — Always hash
5. **Using MD5/SHA1 for passwords** — Use bcrypt/argon2
6. **No account lockout** — Allows brute force
7. **Revealing whether email exists** — Enumeration vulnerability
8. **Client-side auth checks only** — Always validate server-side

## References

- JWT.io
- OAuth 2.0 Specification
- OWASP Authentication Cheat Sheet
- OWASP Session Management Cheat Sheet
- NIST 800-63b (Digital Identity Guidelines)
