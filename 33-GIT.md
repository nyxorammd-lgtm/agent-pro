# GIT

## Git and Version Control Guide

---

## Purpose

Define Git workflows, conventional commits, semantic versioning, branching strategies, and best practices. Git is the foundation of collaborative software development.

## Scope

All version control practices.

## Core Principles

1. **Atomic commits** — One logical change per commit
2. **Meaningful messages** — Describe what and why
3. **Small PRs** — Easier to review, less risk
4. **Protected branches** — No direct pushes to main
5. **Clean history** — Rebase before merge

## Conventional Commits

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]

Types:
├── feat:     New feature
├── fix:      Bug fix
├── docs:     Documentation only
├── style:    Code style (formatting, no logic change)
├── refactor: Code refactoring
├── perf:     Performance improvement
├── test:     Adding tests
├── build:    Build system or dependencies
├── ci:       CI/CD changes
├── chore:    Other changes
├── revert:   Revert a commit

Examples:
feat(auth): add OAuth 2.0 login with Google
fix(api): prevent N+1 query in user listing
docs(readme): update installation instructions
refactor(user-service): extract validation logic
test(auth): add integration tests for login flow
perf(database): add index for user queries
chore(deps): update dependencies
```

## Semantic Versioning

```
MAJOR.MINOR.PATCH
  │      │      │
  │      │      └── Patch: Bug fixes (backward compatible)
  │      └── Minor: New features (backward compatible)
  └── Major: Breaking changes

Examples:
1.0.0 → 1.0.1 (bug fix)
1.0.0 → 1.1.0 (new feature)
1.0.0 → 2.0.0 (breaking change)

Pre-release:
1.0.0-alpha.1
1.0.0-beta.1
1.0.0-rc.1
```

## Branching Strategy

### GitHub Flow

```
main
├── Always deployable
├── Protected branch
├── Requires PR review
└── All tests must pass

feature/*
├── Created from main
├── Short-lived (< 1 week)
├── Named: feat/xxx, fix/xxx
└── Deleted after merge

release/*
├── Created from main
├── For release preparation
├── Bug fixes only
└── Merged to main and tagged
```

### Branch Naming

```
feat/user-authentication
fix/login-redirect
docs/api-documentation
refactor/user-service
test/auth-integration
chore/dependency-update
hotfix/security-patch
```

## Pull Request Process

### PR Template

```markdown
## Summary
Brief description of changes.

## Type
- [ ] Bug fix
- [ ] New feature
- [ ] Refactoring
- [ ] Documentation
- [ ] Other

## Changes
- [ ] Change 1
- [ ] Change 2

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing performed

## Screenshots
[If applicable]

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No breaking changes (or documented)
- [ ] Related issue linked
```

### Code Review Checklist

```
□ Does the code do what it claims?
□ Are edge cases handled?
□ Are errors handled properly?
□ Are there security concerns?
□ Is the code readable and maintainable?
□ Are there tests for new code?
□ Is the PR size reasonable (< 400 lines)?
□ Are there any TODOs or FIXMEs?
```

## Git Commands

### Daily Workflow

```bash
# Start new feature
git checkout main
git pull origin main
git checkout -b feat/my-feature

# Work
git add .
git commit -m "feat: add new feature"

# Keep up to date
git fetch origin
git rebase origin/main

# Push and create PR
git push -u origin feat/my-feature

# After merge, cleanup
git checkout main
git pull origin main
git branch -d feat/my-feature
```

### Useful Commands

```bash
# Interactive rebase (clean history)
git rebase -i HEAD~3

# Amend last commit
git commit --amend

# Stash changes
git stash
git stash pop

# Cherry-pick commit
git cherry-pick <commit-hash>

# View log
git log --oneline --graph --all

# Find who wrote a line
git blame file.ts

# Search commits
git log --grep="search term"
git log -S "function_name"
```

## Common Mistakes

1. **Large PRs** — Hard to review, risky
2. **Vague commit messages** — "fix stuff", "update"
3. **Direct pushes to main** — No review, no safety net
4. **Not rebasing** — Messy merge history
5. **Committing secrets** — Credentials in code
6. **Not linking issues** — No context for changes
7. **Self-approving PRs** — No code review
8. **Long-lived branches** — Merge conflicts accumulate

## Anti-Patterns

1. **Force pushing to shared branches** — Destroys others' work
2. **Committing generated files** — node_modules, dist
3. **Not using .gitignore** — Unnecessary files tracked
4. **Reverting with new commits** — Use git revert
5. **Rewriting published history** — Use git revert
6. **Not tagging releases** — No version history
7. **Merging without tests** — Broken code in main
8. **Large binary files** — Use Git LFS

## References

- Git Documentation
- Pro Git Book
- GitHub Flow
- Conventional Commits
- Semantic Versioning
- Git Best Practices
