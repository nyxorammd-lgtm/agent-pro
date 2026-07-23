# OWASP

## OWASP Compliance Guide

---

## Purpose

Define compliance with OWASP Top 10, ASVS, and security testing practices. OWASP provides the industry standard for web application security.

## Scope

All web application security.

## OWASP Top 10 (2021)

### A01: Broken Access Control

```
Risk: Users can act outside intended permissions
Impact: Unauthorized data access, modification, or deletion

Prevention:
├── Deny by default
├── Implement RBAC
├── Validate permissions on every request
├── Disable directory listing
├── Log access control failures
└── Rate limit API access

Examples:
├── IDOR (Insecure Direct Object References)
├── Privilege escalation
├── CORS misconfiguration
└── Missing function-level access control
```

### A02: Cryptographic Failures

```
Risk: Sensitive data exposure due to weak encryption
Impact: Data breach, compliance violations

Prevention:
├── Classify data by sensitivity
├── Encrypt data at rest and in transit
├── Use strong algorithms (AES-256-GCM, bcrypt)
├── Proper key management
├── Avoid storing sensitive data unnecessarily
└── Use TLS 1.2+

Examples:
├── Plaintext password storage
├── Weak encryption algorithms
├── Hardcoded keys
└── Missing encryption for sensitive data
```

### A03: Injection

```
Risk: Untrusted data sent to interpreters
Impact: Data theft, data corruption, authentication bypass

Prevention:
├── Use parameterized queries
├── Validate and sanitize input
├── Use ORMs with parameterized queries
├── Escape special characters
└── Use LIMIT and other SQL controls

Examples:
├── SQL injection
├── NoSQL injection
├── OS command injection
├── LDAP injection
└── XPath injection
```

### A04: Insecure Design

```
Risk: Flaws in design and architecture
Impact: Business logic flaws, missing security controls

Prevention:
├── Threat modeling during design
├── Use secure design patterns
├── Implement defense in depth
├── Write security tests
└── Review architecture for security

Examples:
├── Missing rate limiting
├── Insufficient logging
├── Missing input validation
└── Insecure authentication flow
```

### A05: Security Misconfiguration

```
Risk: Insecure default configurations
Impact: Unauthorized access, information disclosure

Prevention:
├── Hardening process
├── Minimal platform installation
├── Review cloud storage permissions
├── Automated configuration verification
└── Segmented architecture

Examples:
├── Default credentials
├── Unnecessary features enabled
├── Missing security headers
├── Verbose error messages
└── Misconfigured CORS
```

### A06: Vulnerable and Outdated Components

```
Risk: Using components with known vulnerabilities
Impact: Exploitation of known vulnerabilities

Prevention:
├── Remove unused dependencies
├── Continuously inventory components
├── Monitor CVE databases
├── Use dependency scanning tools
└── Only obtain components from official sources

Examples:
├── Outdated npm packages
├── Unmaintained libraries
├── Known vulnerable versions
└── Lack of version pinning
```

### A07: Identification and Authentication Failures

```
Risk: Compromised authentication mechanisms
Impact: Account takeover, identity theft

Prevention:
├── Implement MFA
├── Don't ship with default credentials
├── Implement weak password checks
├── Rate limit failed login attempts
├── Use secure session management
└── Follow NIST 800-63b guidelines

Examples:
├── Credential stuffing
├── Brute force attacks
├── Session fixation
├── Missing MFA
└── Weak password policies
```

### A08: Software and Data Integrity Failures

```
Risk: Code and infrastructure without integrity verification
Impact: Supply chain attacks, unauthorized code execution

Prevention:
├── Use digital signatures
├── Verify software supply chain
├── Use CI/CD with proper controls
├── Review code changes
└── Implement SRI (Subresource Integrity)

Examples:
├── Insecure deserialization
├── Unsigned updates
├── Compromised CI/CD pipelines
└── Auto-update without verification
```

### A09: Security Logging and Monitoring Failures

```
Risk: Insufficient logging and monitoring
Impact: Undetected breaches, delayed response

Prevention:
├── Log all login attempts
├── Log access control failures
├── Use tamper-proof logging
├── Implement real-time alerting
├── Establish incident response plan
└── Test logging and monitoring

Examples:
├── Missing audit logs
├── Logs not monitored
├── No alerting on suspicious activity
└── Insufficient log retention
```

### A10: Server-Side Request Forgery (SSRF)

```
Risk: Application fetches resources from user-supplied URLs
Impact: Internal network scanning, service access

Prevention:
├── Validate and sanitize URLs
├── Use allowlists for domains
├── Disable HTTP redirections
├── Segment network access
└── Use DNS resolution validation

Examples:
├── Internal service discovery
├── File system access
├── Cloud metadata access
└── Port scanning
```

## OWASP ASVS (Application Security Verification Standard)

### Verification Levels

```
Level 1 (Basic)
├── Minimum security controls
├── Suitable for low-risk applications
└── Covers OWASP Top 10

Level 2 (Standard)
├── Moderate security controls
├── Suitable for most applications
└── Includes Level 1 + additional controls

Level 3 (Advanced)
├── High security controls
├── Suitable for high-risk applications
└── Includes Level 2 + advanced controls
```

### Key Verification Areas

```
V1: Architecture, Design and Threat Modeling
V2: Authentication
V3: Session Management
V4: Access Control
V5: Validation, Sanitization and Encoding
V6: Stored Cryptography
V7: Error Handling and Logging
V8: Data Protection
V9: Communication
V10: Malicious Code
V11: Business Logic
V12: Files and Resources
V13: API and Web Service
V14: Configuration
```

## Security Testing

### Static Analysis (SAST)

```bash
# npm audit
npm audit
npm audit fix

# Snyk
snyk test
snyk monitor

# ESLint security plugins
npm install eslint-plugin-security
```

### Dynamic Analysis (DAST)

```bash
# OWASP ZAP
zap-cli quick-scan http://localhost:3000

# Nikto
nikto -h http://localhost:3000
```

### Dependency Scanning

```bash
# Check for known vulnerabilities
npm audit --production
npx snyk test

# Check for outdated dependencies
npm outdated
npx npm-check-updates
```

## Common Mistakes

1. **Ignoring OWASP Top 10** — These are the most common vulnerabilities
2. **No security testing** — Only functional testing
3. **Missing security headers** — CSP, HSTS, etc.
4. **Insufficient logging** — Can't detect breaches
5. **No incident response plan** — Unprepared for breaches
6. **Trusting third-party code** — Verify dependencies
7. **Missing security training** — Developers unaware of risks
8. **No security review** — Code review without security focus

## References

- OWASP Top 10
- OWASP ASVS
- OWASP Testing Guide
- OWASP Cheat Sheet Series
- OWASP Juice Shop (practice)
