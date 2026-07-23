# CHECKLISTS

## Master Checklists

---

## Purpose

Provide comprehensive checklists for every phase of software development. Checklists reduce mistakes and ensure consistency.

## Scope

All development phases.

## Pre-Commit Checklist

```
Code Quality:
□ No TypeScript errors
□ No ESLint errors (warnings acceptable with justification)
□ No console.log statements
□ No debug code
□ No TODO/FIXME comments
□ No hardcoded secrets
□ No commented-out code

Functionality:
□ Feature works as expected
□ Edge cases handled
□ Error handling present
□ Input validation present
□ Output sanitization present

Security:
□ No SQL injection vulnerabilities
□ No XSS vulnerabilities
□ Authentication required where needed
□ Authorization checked
□ Sensitive data not logged
□ HTTPS enforced

Testing:
□ Unit tests added/updated
□ Integration tests added/updated
□ All tests passing
□ Test coverage adequate

Documentation:
□ Code comments for non-obvious logic
□ JSDoc for public functions
□ README updated (if needed)
□ CHANGELOG updated (if needed)
```

## Pre-PR Checklist

```
Code:
□ All pre-commit checks pass
□ Code follows style guidelines
□ No unnecessary complexity
□ No code duplication
□ Functions are small and focused
□ Variables are well-named
□ No magic numbers

Testing:
□ Tests cover new code
□ Tests cover edge cases
□ Tests cover error conditions
□ Tests are readable
□ Tests are independent

Documentation:
□ PR description is clear
□ Changes are documented
□ Breaking changes noted
□ Screenshots included (UI changes)
□ Related issues linked

Review:
□ Self-reviewed the diff
□ No unrelated changes
□ Commit messages are clear
□ Branch is up to date with main
```

## Pre-Deploy Checklist

```
Build:
□ Build succeeds
□ No build warnings
□ Dependencies up to date
□ No security vulnerabilities

Testing:
□ All tests pass
□ Integration tests pass
□ E2E tests pass
□ Performance tests pass
□ Security tests pass

Configuration:
□ Environment variables set
□ Database migrations ready
□ Cache cleared
□ CDN invalidated

Monitoring:
□ Logging configured
□ Metrics configured
□ Alerts configured
□ Dashboards updated

Communication:
□ Team notified
□ Users notified (if needed)
□ Rollback plan ready
□ Support team briefed
```

## Post-Deploy Checklist

```
Verification:
□ Application is accessible
□ Critical paths working
□ No increase in error rates
□ Performance within bounds
□ Logs are flowing

Monitoring:
□ Error rates normal
□ Response times normal
□ Resource usage normal
□ No new alerts firing

Follow-up:
□ Team notified of success
□ Documentation updated
□ Lessons learned documented
□ Follow-up tasks created
```

## Security Review Checklist

```
Authentication:
□ Passwords hashed with bcrypt/argon2
□ JWT tokens have expiration
□ Refresh tokens properly managed
□ Session management secure
□ MFA implemented where needed

Authorization:
□ RBAC implemented
□ Permissions checked on every request
□ No IDOR vulnerabilities
□ Least privilege enforced
□ Admin routes protected

Input Validation:
□ All inputs validated
□ SQL queries parameterized
□ Output escaped for XSS
□ File uploads validated
□ Rate limiting implemented

Data Protection:
□ Sensitive data encrypted
□ HTTPS enforced
□ Security headers configured
□ CORS properly configured
□ No secrets in code

Infrastructure:
□ Firewall configured
□ SSH hardened
□ Fail2Ban enabled
□ Regular backups
□ Monitoring active
```

## Performance Review Checklist

```
Frontend:
□ Bundle size optimized
□ Images optimized
□ Code splitting implemented
□ Lazy loading implemented
□ Caching configured

Backend:
□ Database queries optimized
□ Connection pooling configured
□ Caching implemented
□ Rate limiting configured
□ Response compression enabled

Infrastructure:
□ CDN configured
□ Load balancing configured
□ Auto-scaling configured
□ Resource limits set
□ Monitoring active

Database:
□ Indexes created
□ Query performance acceptable
□ Connection limits configured
□ Backup strategy in place
□ Monitoring active
```

## Accessibility Review Checklist

```
Semantic HTML:
□ Correct heading hierarchy
□ Semantic elements used
□ Landmarks defined
□ Lists used for list content

Keyboard:
□ All interactive elements focusable
□ Focus order logical
□ Focus visible
□ Skip navigation present
□ No keyboard traps

Screen Readers:
□ Images have alt text
□ Forms have labels
□ Dynamic content announced
□ ARIA attributes used correctly
□ Color not sole indicator

Visual:
□ Color contrast sufficient
□ Text resizable
□ Content reflows at 400%
□ Animations respect prefers-reduced-motion
□ Focus indicators visible

Testing:
□ Automated testing passes
□ Manual keyboard testing done
□ Screen reader testing done
□ Color contrast verified
□ Zoom testing done
```

## Common Mistakes

1. **Skipping checklists** — "I know what I'm doing"
2. **Outdated checklists** — Not maintained
3. **Too long checklists** — Overwhelming
4. **Not customized** — Generic checklists
5. **No ownership** — No one maintains them
6. **No enforcement** — Checklists optional
7. **No feedback** — No improvement
8. **No integration** — Checklists not in workflow

## Anti-Patterns

1. **Checkbox fatigue** — Checking without thinking
2. **Ignoring failures** — "It's probably fine"
3. **No accountability** — No one owns the checklist
4. **No automation** — Manual checking only
5. **No tracking** — Can't measure effectiveness
6. **No improvement** — Checklists never updated
7. **No context** — One checklist for everything
8. **No training** — Team doesn't know how to use

## References

- The Checklist Manifesto by Atul Gawande
- Aviation Checklists
- NASA Checklists
- WHO Surgical Safety Checklist
