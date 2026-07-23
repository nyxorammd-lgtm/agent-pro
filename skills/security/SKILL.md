# Security Skills

## Security Engineering Skills Collection

---

## Purpose

Provide specialized skills for security engineering tasks including vulnerability assessment, secure coding, and compliance.

## Skills

### OWASP Compliance Skill

```
Purpose: Ensure compliance with OWASP Top 10 and ASVS
Thinking Model: Defense in depth, least privilege
Workflow: 1. Assess 2. Identify vulnerabilities 3. Mitigate 4. Verify
Rules: Validate all input, parameterize queries, encrypt sensitive data
Checklist: OWASP Top 10, ASVS levels, security testing
Decision Tree: Based on application risk level and data sensitivity
Anti-Patterns: Ignoring warnings, rolling your own crypto, no testing
References: OWASP Top 10, OWASP ASVS, OWASP Cheat Sheets
```

### Authentication Security Skill

```
Purpose: Implement secure authentication systems
Thinking Model: Never trust, always verify
Workflow: 1. Choose method 2. Implement securely 3. Test 4. Monitor
Rules: Hash passwords, use MFA, secure session management
Checklist: Password hashing, JWT security, session management, MFA
Decision Tree: Based on security requirements and user experience needs
Anti-Patterns: Weak passwords, no MFA, insecure storage
References: OWASP Auth Cheat Sheet, NIST 800-63b
```

### Input Validation Skill

```
Purpose: Validate and sanitize all user input
Thinking Model: Never trust input, validate at boundaries
Workflow: 1. Identify inputs 2. Define validation 3. Implement 4. Test
Rules: Server-side validation, schema validation, output encoding
Checklist: All inputs validated, SQL injection prevented, XSS prevented
Decision Tree: Based on input source and data type
Anti-Patterns: Client-side only validation, no sanitization
References: OWASP Input Validation Cheat Sheet
```

### Security Testing Skill

```
Purpose: Test applications for security vulnerabilities
Thinking Model: Assume breach, test defenses
Workflow: 1. Scan 2. Test 3. Analyze 4. Remediate
Rules: Automated scanning, manual testing, penetration testing
Checklist: SAST, DAST, dependency scanning, penetration testing
Decision Tree: Based on application type and risk level
Anti-Patterns: No testing, ignoring results, no remediation
References: OWASP Testing Guide, SAST Tools, DAST Tools
```

## Common Security Patterns

### Content Security Policy

```typescript
app.use((req, res, next) => {
  res.setHeader(
    'Content-Security-Policy',
    "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'"
  );
  next();
});
```

### Rate Limiting

```typescript
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // limit each IP to 100 requests per windowMs
  message: 'Too many requests',
});

app.use('/api/', limiter);
```

### Input Sanitization

```typescript
import DOMPurify from 'dompurify';

function sanitize(input: string): string {
  return DOMPurify.sanitize(input);
}
```

## References

- OWASP Top 10
- OWASP ASVS
- OWASP Testing Guide
- NIST Cybersecurity Framework
