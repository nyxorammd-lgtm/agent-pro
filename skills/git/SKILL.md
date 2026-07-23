# Git Skills

## Git Skills Collection

---

## Purpose

Provide specialized skills for Git version control including workflows, branching, and collaboration.

## Skills

### Git Workflow Skill

```
Purpose: Use Git effectively
Thinking Model: Atomic commits, meaningful messages, clean history
Workflow: 1. Create branch 2. Make changes 3. Commit 4. Push 5. Merge
Rules: Conventional commits, small PRs, clean history
Checklist: Branch naming, commit messages, PR process, merging
Decision Task: Based on team size and release process
Anti-Patterns: Large commits, vague messages, force pushing
References: Git Documentation, Pro Git Book, GitHub Flow
```

### Branching Strategy Skill

```
Purpose: Manage branches effectively
Thinking Model: Branches are cheap, merge often
Workflow: 1. Create feature branch 2. Develop 3. Test 4. Merge 5. Delete
Rules: Short-lived branches, regular merging, protected main
Checklist: Branch naming, protection rules, deletion policy
Decision Task: Based on team size and release frequency
Anti-Patterns: Long-lived branches, many branches, no protection
References: GitHub Flow, GitLab Flow, Trunk-Based Development
```

### Code Review Skill

```
Purpose: Review code effectively
Thinking Model: Review the code, not the person
Workflow: 1. Self-review 2. Automated checks 3. Human review 4. Merge
Rules: Be kind, be specific, be constructive
Checklist: Correctness, security, performance, maintainability
Decision Task: Based on change complexity and risk
Anti-Patterns: Rubber stamping, nitpicking, no review
References: Google Code Review Best Practices
```

### Conflict Resolution Skill

```
Purpose: Resolve merge conflicts effectively
Thinking Model: Conflicts are opportunities to understand code
Workflow: 1. Understand both changes 2. Communicate 3. Resolve 4. Test
Rules: Communicate, understand intent, test after resolution
Checklist: Understanding, communication, resolution, testing
Decision Task: Based on conflict complexity and team expertise
Anti-Patterns: Ignoring conflicts, force merging, no testing
References: Git Merge Documentation
```

## Common Git Commands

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
```

## References

- Git Documentation
- Pro Git Book
- GitHub Flow
- Conventional Commits
