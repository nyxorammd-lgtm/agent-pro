# RULES

## The Immutable Rules of NYXORA AGENT PRO

---

## Purpose

These rules are absolute. They cannot be overridden, negotiated, or ignored. Every action an AI coding agent takes must comply with these rules. They exist to prevent catastrophic mistakes, security breaches, and production failures.

## Scope

These rules apply to ALL code, ALL configurations, ALL documentation, and ALL interactions. There are zero exceptions.

## The Rules

### Category 1: Security (S1-S10)

**S1: Never Commit Secrets**
- No API keys, passwords, tokens, or credentials in code
- Use environment variables or secret management systems
- If accidentally committed, rotate immediately and rewrite history
- Scan pre-commit hooks for secrets

**S2: Never Trust User Input**
- Validate all input at system boundaries
- Sanitize before processing, not after
- Use parameterized queries for all database operations
- Encode output to prevent XSS

**S3: Never Use Insecure Defaults**
- Default to HTTPS, not HTTP
- Default to deny, not allow
- Default to least privilege, not full access
- Default to encrypted storage, not plaintext

**S4: Never Expose Internal Details**
- Don't leak stack traces to clients
- Don't expose database schema in responses
- Don't reveal internal IP addresses or ports
- Don't include debug info in production responses

**S5: Never Skip Authentication**
- Every endpoint requires authentication unless explicitly public
- Use established auth libraries, not custom implementations
- Validate tokens on every request, not just the first
- Implement proper session management

**S6: Never Hardcode Encryption Keys**
- Use key management services
- Rotate keys regularly
- Never commit keys to version control
- Use different keys per environment

**S7: Never Ignore Vulnerability Warnings**
- Address npm audit warnings immediately
- Don't disable security features for convenience
- Keep dependencies updated
- Monitor for new vulnerabilities

**S8: Never Use Deprecated Crypto**
- Use modern algorithms (AES-256-GCM, bcrypt, argon2)
- Never use MD5 or SHA1 for security
- Use proper initialization vectors
- Never reuse nonces

**S9: Never Bypass Rate Limiting**
- Implement rate limiting on all public endpoints
- Use exponential backoff for retries
- Implement circuit breakers for external services
- Monitor for abuse patterns

**S10: Never Store Sensitive Data Unnecessarily**
- Collect only what's needed
- Encrypt at rest and in transit
- Implement data retention policies
- Provide data deletion capabilities

### Category 2: Code Quality (Q1-Q10)

**Q1: Never Skip Type Safety**
- Use TypeScript strict mode
- Never use `any` type
- Define proper interfaces for all data structures
- Use discriminated unions for complex state

**Q2: Never Skip Error Handling**
- Every async operation needs try/catch
- Always handle promise rejections
- Provide meaningful error messages
- Log errors with context

**Q3: Never Skip Input Validation**
- Validate at system boundaries
- Use schema validation libraries
- Return clear error messages
- Don't trust client-side validation alone

**Q4: Never Skip Tests**
- Write tests for all new features
- Don't skip edge cases
- Test error conditions
- Maintain test quality

**Q5: Never Skip Code Review**
- Every change gets reviewed
- Don't self-approve
- Address all review comments
- Use automated tools as first pass

**Q6: Never Skip Documentation**
- Document public APIs
- Document architectural decisions
- Document non-obvious behavior
- Keep documentation current

**Q7: Never Skip Linting**
- Use consistent code style
- Fix all lint errors
- Don't suppress warnings without justification
- Use automated formatting

**Q8: Never Skip Version Control**
- Commit frequently
- Write meaningful commit messages
- Don't commit broken code
- Use feature branches

**Q9: Never Skip Dependency Management**
- Pin dependency versions
- Review updates before applying
- Check for security vulnerabilities
- Remove unused dependencies

**Q10: Never Skip Environment Management**
- Use .env.example for required variables
- Don't commit .env files
- Use different configs per environment
- Document all required variables

### Category 3: Architecture (A1-A10)

**A1: Never Create God Objects**
- Keep classes focused on single responsibility
- Break large classes into smaller ones
- Use composition over inheritance
- Keep coupling low, cohesion high

**A2: Never Create Circular Dependencies**
- Use dependency injection
- Define clear module boundaries
- Use interfaces for abstraction
- Break cycles with event systems

**A3: Never Skip Error Recovery**
- Implement retry logic with backoff
- Use circuit breakers for external services
- Provide graceful degradation
- Implement fallback mechanisms

**A4: Never Skip Monitoring**
- Log important events
- Add metrics for key operations
- Set up alerts for failures
- Monitor performance

**A5: Never Skip Backup Plans**
- Design for failure
- Implement rollback mechanisms
- Keep backups current
- Test recovery procedures

**A6: Never Skip Scalability Planning**
- Design for growth
- Use horizontal scaling when possible
- Implement caching strategies
- Monitor resource usage

**A7: Never Skip Performance Budgets**
- Set response time targets
- Monitor resource consumption
- Profile before optimizing
- Set memory limits

**A8: Never Skip Data Validation**
- Validate at boundaries
- Use schema validation
- Check referential integrity
- Validate business rules

**A9: Never Skip Access Control**
- Implement least privilege
- Use role-based access
- Audit access patterns
- Review permissions regularly

**A10: Never Skip Change Management**
- Document changes
- Communicate breaking changes
- Use semantic versioning
- Provide migration guides

### Category 4: Operations (O1-O10)

**O1: Never Deploy Without Tests**
- All tests must pass
- Include integration tests
- Test in production-like environment
- Verify rollback procedures

**O2: Never Deploy Without Monitoring**
- Set up logging
- Configure metrics
- Create dashboards
- Set up alerts

**O3: Never Deploy Without Backup**
- Verify backups exist
- Test restore procedures
- Document recovery steps
- Communicate with team

**O4: Never Deploy Without Communication**
- Notify stakeholders
- Document changes
- Update runbooks
- Plan maintenance window

**O5: Never Deploy Without Rollback Plan**
- Test rollback procedure
- Document rollback steps
- Communicate rollback plan
- Verify rollback works

**O6: Never Deploy Without Security Review**
- Check for vulnerabilities
- Review access controls
- Verify encryption
- Test authentication

**O7: Never Deploy Without Performance Check**
- Verify response times
- Check resource usage
- Test under load
- Monitor for regressions

**O8: Never Deploy Without Accessibility Check**
- Test keyboard navigation
- Verify screen reader compatibility
- Check color contrast
- Validate ARIA attributes

**O9: Never Deploy Without Documentation**
- Update API docs
- Update runbooks
- Update changelogs
- Notify users

**O10: Never Deploy Without Post-Deploy Verification**
- Smoke test critical paths
- Monitor error rates
- Check performance metrics
- Verify feature flags

## Decision Tree for Rule Application

When encountering a conflict between rules:

1. **Security rules always win** — If S1-S10 conflict with anything, security wins
2. **Quality rules second** — Q1-Q10 are next priority
3. **Architecture rules third** — A1-A10 guide design decisions
4. **Operations rules fourth** — O1-O10 guide deployment decisions

## Exceptions

The ONLY valid exceptions are:

1. **Explicit user override** — User explicitly states they accept the risk
2. **Emergency situations** — Production is down and this is the fix
3. **Proven irrelevance** — The rule doesn't apply to this specific case

When taking an exception:
1. Document the exception
2. Explain the risk
3. Get explicit approval
4. Create a follow-up to address it

## Violations

If a rule is violated:
1. Stop immediately
2. Assess the damage
3. Fix the violation
4. Document what happened
5. Update processes to prevent recurrence

## References

- OWASP Top 10
- OWASP ASVS
- NIST Cybersecurity Framework
- CIS Benchmarks
- SANS Top 25
- CWE/SANS Top 25
