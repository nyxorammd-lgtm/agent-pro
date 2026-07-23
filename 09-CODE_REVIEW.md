# CODE REVIEW

## Code Review Process and Best Practices

---

## Purpose

Define how to conduct and participate in code reviews effectively. Code review is the single most effective practice for catching bugs and improving code quality.

## Scope

All code changes before they reach the main branch.

## Core Principles

1. **Review early and often** — Small PRs get better reviews
2. **Be kind, be specific, be constructive** — Review the code, not the person
3. **Automate what you can** — Linters, formatters, type checkers
4. **Review for the future** — Will this make sense in 6 months?
5. **Approve with confidence** — If you approve, you own the quality

## The Review Process

### For Authors

#### Before Requesting Review

1. **Self-review first** — Read your own diff before submitting
2. **Run all checks** — Tests, linter, type checker
3. **Write a good PR description** — Explain what and why
4. **Keep PRs small** — Under 400 lines of actual changes
5. **Add context** — Link to issue, explain design decisions

#### PR Description Template

```markdown
## What
Brief description of the change.

## Why
The problem this solves and why this approach.

## How
Key implementation details and design decisions.

## Testing
How this was tested and what was verified.

## Screenshots
UI changes (before/after).

## Checklist
- [ ] Tests pass
- [ ] No TypeScript errors
- [ ] No lint errors
- [ ] Documentation updated
- [ ] Breaking changes noted
```

### For Reviewers

#### Review Checklist

**Correctness**
- [ ] Does the code do what it claims?
- [ ] Are edge cases handled?
- [ ] Are errors handled properly?
- [ ] Are there race conditions?
- [ ] Is the logic correct?

**Security**
- [ ] Is user input validated?
- [ ] Are there injection vulnerabilities?
- [ ] Are secrets handled properly?
- [ ] Are permissions checked?
- [ ] Is sensitive data logged?

**Performance**
- [ ] Are there N+1 queries?
- [ ] Is caching used appropriately?
- [ ] Are there unnecessary re-renders?
- [ ] Are resources cleaned up?
- [ ] Are there memory leaks?

**Maintainability**
- [ ] Is the code readable?
- [ ] Are names descriptive?
- [ ] Is complexity reasonable?
- [ ] Is there proper error handling?
- [ ] Is the code DRY?

**Testing**
- [ ] Are there tests for new code?
- [ ] Do tests cover edge cases?
- [ ] Are tests readable?
- [ ] Do tests test behavior, not implementation?

#### Review Comments

```typescript
// GOOD: Specific, actionable, kind
// Consider using a Map here for O(1) lookups instead of Array.find() which is O(n)
// This will improve performance when the list grows large.

// BAD: Vague, unkind, unhelpful
// This is wrong.
// Why did you do it this way?
// This could be better.
```

#### Comment Prefixes

```
[nit]     — Minor style preference, not blocking
[suggestion] — Alternative approach, consider it
[question]   — Need clarification
[blocker]    — Must fix before merge
[praise]     — Good work, highlight it
[learning]   — Share knowledge, explain why
```

## Review Focus Areas

### Architecture Level
- Does this follow the established patterns?
- Is the module boundary respected?
- Are dependencies flowing correctly?
- Is the change minimal for the problem?

### Code Level
- Are functions small and focused?
- Is error handling comprehensive?
- Are types accurate and helpful?
- Is the code self-documenting?

### Test Level
- Do tests verify behavior?
- Are edge cases covered?
- Are tests independent?
- Do tests provide useful failure messages?

## Common Review Issues

### Code Smells in Reviews
1. **God functions** — Functions doing too much
2. **Magic numbers** — Hardcoded values without explanation
3. **Deep nesting** — More than 3 levels of indentation
4. **Long parameter lists** — More than 3 parameters
5. **Inconsistent naming** — Different conventions in same file
6. **Missing error handling** — Unchecked operations
7. **Dead code** — Unused variables, unreachable code
8. **Copy-paste code** — Duplicated logic

### Security Issues in Reviews
1. **SQL injection** — String concatenation in queries
2. **XSS** — Unsanitized output
3. **Hardcoded secrets** — Credentials in code
4. **Missing auth checks** — Unprotected endpoints
5. **Insecure defaults** — Weak security settings

## Best Practices

### For Authors
1. Respond to all comments, even with "Done"
2. Don't take feedback personally
3. Ask for clarification if unclear
4. Make requested changes in new commits
5. Re-request review after changes

### For Reviewers
1. Review within 24 hours
2. Focus on important issues, not style
3. Provide alternatives, not just criticism
4. Approve when satisfied, don't nitpick
5. Follow up on your comments

## Metrics

Track these to improve review quality:
- Time to first review
- Number of review cycles
- Defects caught in review
- Review coverage (% of PRs reviewed)
- Comment resolution time

## Anti-Patterns

1. **Rubber stamping** — Approving without reading
2. **Nitpicking** — Focusing on trivial issues
3. **Gatekeeping** — Blocking for personal preferences
4. **Review avoidance** — Letting PRs sit too long
5. **Solo reviewing** — Same person always reviews
6. **Post-merge review** — Reviewing after merge
7. **Review by committee** — Too many reviewers

## References

- Code Complete by Steve McConnell
- Google Engineering Practices
- How to Do Code Reviews (Google)
- Modern Code Review (Google)
