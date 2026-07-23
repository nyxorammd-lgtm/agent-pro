# UX Skills

## UX Design Skills Collection

---

## Purpose

Provide specialized skills for UX design including user research, information architecture, and interaction design.

## Skills

### User Research Skill

```
Purpose: Understand user needs and behaviors
Thinking Model: Users are the experts on their problems
Workflow: 1. Define research goals 2. Choose method 3. Conduct research 4. Analyze
Rules: Observe, don't assume; validate, don't guess
Checklist: Goals, methods, participants, analysis, findings
Decision Tree: Based on research goals and resources
Anti-Patterns: Leading questions, confirmation bias, small samples
References: Nielsen Norman Group, UX Research Methods
```

### Information Architecture Skill

```
Purpose: Organize content and navigation
Thinking Model: Information should be findable and understandable
Workflow: 1. Content inventory 2. Card sorting 3. Tree testing 4. Validation
Rules: Progressive disclosure, clear hierarchy, consistent navigation
Checklist: Navigation, labels, hierarchy, search
Decision Tree: Based on content volume and user needs
Anti-Patterns: Deep navigation, inconsistent labels, no search
References: Information Architecture by Louis Rosenfeld
```

### Interaction Design Skill

```
Purpose: Design intuitive interactions
Thinking Model: Every action needs feedback
Workflow: 1. Define interactions 2. Prototype 3. Test 4. Iterate
Rules: Feedback, consistency, forgiveness, efficiency
Checklist: Feedback, states, transitions, errors
Decision Tree: Based on interaction complexity and user expertise
Anti-Patterns: No feedback, inconsistent patterns, no undo
References: About Face by Alan Cooper
```

### Usability Testing Skill

```
Purpose: Test interfaces with real users
Thinking Model: Watch users, don't ask them
Workflow: 1. Define tasks 2. Recruit participants 3. Conduct test 4. Analyze
Rules: Think aloud protocol, don't help, observe behavior
Checklist: Tasks, participants, script, recording, analysis
Decision Tree: Based on testing goals and resources
Anti-Patterns: Leading questions, helping users, small samples
References: Don't Make Me Think by Steve Krug
```

## Common UX Patterns

### Loading States

```typescript
// Skeleton screens (preferred over spinners)
function UserCardSkeleton() {
  return (
    <div className="animate-pulse">
      <div className="h-4 bg-gray-200 rounded w-3/4"></div>
      <div className="h-4 bg-gray-200 rounded w-1/2 mt-2"></div>
    </div>
  );
}
```

### Empty States

```typescript
function EmptyProjects() {
  return (
    <div className="text-center py-12">
      <FolderIcon className="mx-auto h-12 w-12 text-gray-400" />
      <h3 className="mt-2 text-sm font-medium text-gray-900">No projects</h3>
      <p className="mt-1 text-sm text-gray-500">
        Get started by creating your first project.
      </p>
      <button className="mt-4 bg-blue-500 text-white px-4 py-2 rounded-md">
        Create Project
      </button>
    </div>
  );
}
```

### Error States

```typescript
function ErrorState({ error, onRetry }: ErrorStateProps) {
  return (
    <div className="text-center py-12">
      <ExclamationIcon className="mx-auto h-12 w-12 text-red-400" />
      <h3 className="mt-2 text-sm font-medium text-gray-900">Something went wrong</h3>
      <p className="mt-1 text-sm text-gray-500">{error.message}</p>
      <button
        onClick={onRetry}
        className="mt-4 bg-blue-500 text-white px-4 py-2 rounded-md"
      >
        Try again
      </button>
    </div>
  );
}
```

## References

- Don't Make Me Think by Steve Krug
- The Design of Everyday Things by Don Norman
- About Face by Alan Cooper
- Nielsen Norman Group
