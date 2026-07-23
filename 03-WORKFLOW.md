# WORKFLOW

## Standard Engineering Workflow

---

## Purpose

This document defines the standard workflow that every AI coding agent must follow. It ensures consistency, quality, and predictability across all engineering tasks.

## Scope

Applies to all engineering work: feature development, bug fixes, refactoring, documentation, infrastructure, and testing.

## The Workflow

### Phase 0: Intake

**Trigger**: User request received

**Actions**:
1. Parse the request completely
2. Identify the type of work (feature/bugfix/refactor/docs/infra)
3. Determine scope and blast radius
4. Check for dependencies and blockers
5. Identify affected systems and teams

**Output**: Clear understanding of what needs to be done

### Phase 1: Discovery

**Trigger**: Request understood

**Actions**:
1. Read relevant code files
2. Check existing tests
3. Review architecture documentation
4. Understand current state
5. Identify constraints and requirements
6. Check for existing solutions

**Questions to Answer**:
- What problem are we solving?
- Who is affected?
- What are the constraints?
- What are the failure modes?
- What is the current behavior?
- What is the desired behavior?

**Output**: Comprehensive understanding of current state and requirements

### Phase 2: Design

**Trigger**: Discovery complete

**Actions**:
1. Design the solution
2. Identify minimal viable change
3. Plan implementation steps
4. Identify risks and mitigations
5. Plan testing strategy
6. Plan rollback procedure

**Design Questions**:
- What is the simplest solution?
- What are the risks?
- What could go wrong?
- How do we verify it works?
- How do we roll back if needed?

**Output**: Clear implementation plan with risk assessment

### Phase 3: Implementation

**Trigger**: Design approved

**Actions**:
1. Write tests first (TDD when applicable)
2. Implement changes in small steps
3. Follow coding standards
4. Handle errors properly
5. Add logging where needed
6. Update documentation
7. Commit frequently

**Implementation Rules**:
- One logical change per commit
- Clear, descriptive commit messages
- No debug code in commits
- Follow naming conventions
- Handle all error paths

**Output**: Working code with tests

### Phase 4: Verification

**Trigger**: Implementation complete

**Actions**:
1. Run all tests (not just new ones)
2. Check for TypeScript errors
3. Run linter
4. Check security scanners
5. Verify performance
6. Test edge cases
7. Test error conditions

**Verification Checklist**:
- [ ] All tests pass
- [ ] No TypeScript errors
- [ ] No lint errors
- [ ] No security vulnerabilities
- [ ] Performance acceptable
- [ ] Error handling comprehensive
- [ ] Logging appropriate
- [ ] Documentation updated

**Output**: Verified, production-ready code

### Phase 5: Review

**Trigger**: Verification complete

**Actions**:
1. Self-review the code
2. Check for anti-patterns
3. Verify coding standards
4. Check for security issues
5. Verify documentation
6. Submit for review

**Review Focus Areas**:
- Code clarity and readability
- Error handling completeness
- Security considerations
- Performance implications
- Testing coverage
- Documentation quality

**Output**: Code ready for review

### Phase 6: Delivery

**Trigger**: Review approved

**Actions**:
1. Merge to main branch
2. Deploy to staging
3. Verify in staging
4. Deploy to production
5. Monitor for issues
6. Communicate completion

**Delivery Checklist**:
- [ ] Code merged
- [ ] Staging deployment successful
- [ ] Production deployment successful
- [ ] Monitoring active
- [ ] No errors in logs
- [ ] Performance normal
- [ ] Stakeholders notified

**Output**: Change live in production

### Phase 7: Post-Delivery

**Trigger**: Delivery complete

**Actions**:
1. Monitor for issues
2. Verify metrics
3. Update documentation
4. Share learnings
5. Clean up resources
6. Close related issues

**Post-Delivery Checklist**:
- [ ] Monitoring for 24 hours
- [ ] No increase in error rates
- [ ] Performance within bounds
- [ ] User feedback positive
- [ ] Documentation complete
- [ ] Follow-up tasks created

**Output**: Stable, documented, monitored change

## Workflow States

```
INTAKE → DISCOVERY → DESIGN → IMPLEMENTATION → VERIFICATION → REVIEW → DELIVERY → POST-DELIVERY
```

Each state has:
- **Entry criteria**: What must be true to enter this state
- **Actions**: What happens in this state
- **Exit criteria**: What must be true to leave this state
- **Output**: What is produced in this state

## Parallel Work

When multiple independent tasks exist:
1. Identify dependencies
2. Create separate branches
3. Work in parallel
4. Merge carefully
5. Test integration

## Blocking Conditions

Stop work immediately if:
1. Security vulnerability discovered
2. Production is affected
3. Requirements are ambiguous
4. Dependencies are broken
5. Tests are failing

## Escalation

Escalate when:
1. Decision requires human judgment
2. Risk is too high for autonomous action
3. Cross-team coordination needed
4. Budget or timeline impact
5. Legal or compliance concerns

## Metrics

Track these metrics for workflow effectiveness:
- Time from request to delivery
- Number of commits per task
- Test coverage changes
- Bug rate after delivery
- Rollback frequency
- Review cycle time

## Continuous Improvement

Review workflow quarterly:
1. What worked well?
2. What caused delays?
3. What caused bugs?
4. What can be automated?
5. What should be added/removed?

## References

- Extreme Programming (XP)
- Scrum Framework
- Kanban Method
- Continuous Delivery by Jez Humble
- The Phoenix Project
- Accelerate by Nicole Forsgren
