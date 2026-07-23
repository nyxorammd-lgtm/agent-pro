# FINAL_CHECKLIST

## Final Quality Checklist

---

## Purpose

Provide a comprehensive final checklist for any project or task. This is the last gate before declaring work complete.

## Scope

All project completion activities.

## Code Quality

```
□ TypeScript compiles without errors
□ ESLint passes without errors
□ No console.log statements in production code
□ No TODO/FIXME comments without tickets
□ No hardcoded secrets or credentials
□ No commented-out code
□ All functions have clear, descriptive names
□ No magic numbers (use named constants)
□ Error handling is comprehensive
□ Input validation is present
□ Output sanitization is present
```

## Testing

```
□ Unit tests pass
□ Integration tests pass
□ E2E tests pass (if applicable)
□ Test coverage meets minimum threshold
□ Edge cases are tested
□ Error conditions are tested
□ Performance tests pass (if applicable)
□ Security tests pass (if applicable)
```

## Security

```
□ No SQL injection vulnerabilities
□ No XSS vulnerabilities
□ No CSRF vulnerabilities
□ No authentication bypass
□ No authorization bypass
□ No sensitive data exposed
□ No hardcoded secrets
□ Rate limiting implemented
□ Input validation present
□ Output encoding present
```

## Performance

```
□ Response times within budget
□ No N+1 queries
□ Caching implemented where needed
□ Images optimized
□ Bundle size optimized
□ No memory leaks
□ Connection pooling configured
□ Resource limits set
```

## Accessibility

```
□ Keyboard navigation works
□ Screen reader compatible
□ Color contrast sufficient
□ Focus indicators visible
□ ARIA attributes correct
□ Images have alt text
□ Forms have labels
□ Dynamic content announced
```

## Documentation

```
□ README is updated
□ API documentation is updated
□ Code comments explain why, not what
□ Changelog is updated
□ Breaking changes documented
□ Migration guide provided (if needed)
□ Examples are provided
```

## Deployment

```
□ Environment variables configured
□ Database migrations ready
□ Health checks working
□ Monitoring configured
□ Alerting configured
□ Logging configured
□ Rollback plan documented
□ Deployment tested in staging
```

## Code Review

```
□ Self-review completed
□ All review comments addressed
□ PR description is clear
□ PR size is reasonable (< 400 lines)
□ Related issues linked
□ Screenshots included (UI changes)
□ Breaking changes noted
□ Tests included
```

## Final Verification

```
□ Feature works as expected
□ Edge cases handled
□ Error messages are helpful
□ Loading states present
□ Empty states present
□ Success states present
□ Mobile responsive (if applicable)
□ Dark mode works (if applicable)
```

## Common Mistakes

1. **Skipping checklist** — "I know what I'm doing"
2. **Rushing to complete** — "It's good enough"
3. **Ignoring warnings** — "It's just a warning"
4. **Not testing edge cases** — "It won't happen"
5. **Not documenting** — "I'll do it later"
6. **Not reviewing** — "It looks fine to me"
7. **Not verifying** — "It should work"
8. **Not communicating** — "They'll figure it out"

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
- Quality Assurance Best Practices
- Code Review Best Practices
- Deployment Best Practices
