# Security Audit Templates

## Pre-Audit Checklist

### Preparation
- [ ] Code scan completed (SAST)
- [ ] Dependencies updated
- [ ] Secrets rotated
- [ ] Access logs reviewed
- [ ] Previous audit findings addressed

### Documentation
- [ ] Architecture diagram updated
- [ ] Data flow documented
- [ ] Access control matrix prepared
- [ ] Third-party integrations listed
- [ ] Compliance requirements identified

## Audit Areas

### 1. Authentication

#### Password Policy
- [ ] Minimum 12 characters
- [ ] Complexity requirements enforced
- [ ] Password history checked
- [ ] Account lockout after 5 failed attempts
- [ ] Password expiration (90 days)

#### Session Management
- [ ] Session timeout (15 minutes)
- [ ] Secure session tokens
- [ ] Session invalidation on logout
- [ ] Concurrent session limits
- [ ] Session fixation prevention

#### Multi-Factor Authentication
- [ ] MFA enabled for admin accounts
- [ ] MFA available for all users
- [ ] Backup codes available
- [ ] MFA bypass prevention

### 2. Authorization

#### Role-Based Access Control
- [ ] Roles defined (admin, user, guest)
- [ ] Permissions matrix documented
- [ ] Least privilege enforced
- [ ] Role assignment audit
- [ ] Privilege escalation prevention

#### API Authorization
- [ ] Every endpoint requires authentication
- [ ] Permissions checked on every request
- [ ] No IDOR vulnerabilities
- [ ] Rate limiting implemented
- [ ] API keys scoped properly

### 3. Input Validation

#### Server-Side Validation
- [ ] All inputs validated
- [ ] Schema validation implemented
- [ ] Length limits enforced
- [ ] Type validation enforced
- [ ] Format validation enforced

#### SQL Injection Prevention
- [ ] Parameterized queries used
- [ ] ORM properly configured
- [ ] No dynamic SQL
- [ ] Input sanitization
- [ ] Output encoding

#### XSS Prevention
- [ ] Output encoding implemented
- [ ] Content Security Policy configured
- [ ] HTTPOnly cookies set
- [ ] Secure headers configured
- [ ] Input sanitization

### 4. Data Protection

#### Encryption at Rest
- [ ] Database encryption enabled
- [ ] File storage encryption enabled
- [ ] Backup encryption enabled
- [ ] Key management proper
- [ ] Key rotation scheduled

#### Encryption in Transit
- [ ] HTTPS enforced
- [ ] TLS 1.2+ required
- [ ] HSTS configured
- [ ] Certificate validation
- [ ] Secure cipher suites

#### Sensitive Data
- [ ] PII identified and classified
- [ ] Data minimization applied
- [ ] Retention policy implemented
- [ ] Deletion capability available
- [ ] Consent management

### 5. Infrastructure Security

#### Network Security
- [ ] Firewall configured
- [ ] VPN for admin access
- [ ] Network segmentation
- [ ] Intrusion detection
- [ ] DDoS protection

#### Server Security
- [ ] OS hardened
- [ ] Unnecessary services disabled
- [ ] SSH hardened
- [ ] Fail2Ban enabled
- [ ] Regular updates

#### Container Security
- [ ] Non-root user
- [ ] Minimal base image
- [ ] No secrets in image
- [ ] Resource limits set
- [ ] Security scanning

### 6. Monitoring & Logging

#### Logging
- [ ] All auth events logged
- [ ] All access control failures logged
- [ ] All admin actions logged
- [ ] Logs tamper-proof
- [ ] Log retention policy

#### Monitoring
- [ ] Error rates monitored
- [ ] Performance monitored
- [ ] Security events alerted
- [ ] Anomaly detection
- [ ] Health checks

#### Alerting
- [ ] Critical alerts configured
- [ ] Alert escalation defined
- [ ] Alert fatigue managed
- [ ] Response procedures documented
- [ ] Incident response plan

## Audit Report Template

```markdown
# Security Audit Report

## Summary
- **Audit Date**: YYYY-MM-DD
- **Auditor**: [Name]
- **Scope**: [Systems audited]
- **Overall Risk**: [Low/Medium/High/Critical]

## Findings

### Critical (Must Fix)
| ID | Finding | Risk | Recommendation |
|----|---------|------|----------------|
| C01 | [Finding] | [Risk] | [Recommendation] |

### High (Should Fix)
| ID | Finding | Risk | Recommendation |
|----|---------|------|----------------|
| H01 | [Finding] | [Risk] | [Recommendation] |

### Medium (Consider Fixing)
| ID | Finding | Risk | Recommendation |
|----|---------|------|----------------|
| M01 | [Finding] | [Risk] | [Recommendation] |

### Low (Informational)
| ID | Finding | Risk | Recommendation |
|----|---------|------|----------------|
| L01 | [Finding] | [Risk] | [Recommendation] |

## Compliance Status
- [ ] OWASP Top 10
- [ ] OWASP ASVS
- [ ] GDPR
- [ ] HIPAA
- [ ] SOC 2

## Recommendations
1. [Priority 1 recommendation]
2. [Priority 2 recommendation]
3. [Priority 3 recommendation]

## Next Steps
- [ ] Address critical findings
- [ ] Schedule follow-up audit
- [ ] Update security documentation
- [ ] Train team on findings
```

## Security Testing Commands

```bash
# Static Analysis
npx eslint --ext .ts,.tsx src/
npx tsc --noEmit
npm audit --production

# Dynamic Analysis
npx owasp-zap-baseline-scan -t https://your-app.com

# Dependency Scanning
npm audit
npx snyk test

# Container Scanning
docker scout cves <image>

# Network Scanning
nmap -sV -sC your-app.com
```

## References

- OWASP Testing Guide
- OWASP ASVS
- NIST Cybersecurity Framework
- CIS Benchmarks
