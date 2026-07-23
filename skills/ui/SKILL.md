# UI Skills

## UI Design Skills Collection

---

## Purpose

Provide specialized skills for UI design including design systems, component libraries, and responsive design.

## Skills

### Design System Skill

```
Purpose: Create and maintain consistent design systems
Thinking Model: Consistency creates familiarity, familiarity creates trust
Workflow: 1. Define tokens 2. Create components 3. Document 4. Maintain
Rules: Consistent spacing, typography, color, and interaction patterns
Checklist: Tokens, components, documentation, accessibility
Decision Tree: Based on project size and team expertise
Anti-Patterns: Inconsistent styles, no documentation, no accessibility
References: Material Design, Apple HIG, Tailwind UI
```

### Component Library Skill

```
Purpose: Build reusable UI component libraries
Thinking Model: Composition over inheritance, isolation over coupling
Workflow: 1. Design API 2. Implement 3. Test 4. Document
Rules: Single responsibility, proper typing, accessibility
Checklist: Props, variants, states, accessibility, documentation
Decision Tree: Based on component complexity and usage
Anti-Patterns: God components, prop drilling, no accessibility
References: Shadcn/UI, Radix UI, Headless UI
```

### Responsive Design Skill

```
Purpose: Create responsive, mobile-first interfaces
Thinking Model: Mobile first, progressive enhancement
Workflow: 1. Design mobile 2. Enhance for tablet 3. Enhance for desktop 4. Test
Rules: Mobile-first, flexible layouts, appropriate breakpoints
Checklist: Breakpoints, layouts, touch targets, performance
Decision Tree: Based on target devices and user needs
Anti-Patterns: Desktop-first, fixed layouts, tiny touch targets
References: Responsive Web Design, Tailwind Responsive
```

### Dark Mode Skill

```
Purpose: Implement accessible dark mode
Thinking Model: Dark mode is accessibility, not just aesthetics
Workflow: 1. Define tokens 2. Implement theme 3. Test 4. Maintain
Rules: Respect system preference, maintain contrast, test both modes
Checklist: Theme tokens, system preference, contrast, accessibility
Decision Tree: Based on design system and user needs
Anti-Patterns: Hardcoded colors, no system preference, poor contrast
References: Tailwind Dark Mode, CSS Custom Properties
```

## Common UI Patterns

### Button Variants

```typescript
const buttonVariants = {
  primary: 'bg-blue-500 text-white hover:bg-blue-600',
  secondary: 'bg-gray-200 text-gray-900 hover:bg-gray-300',
  outline: 'border border-gray-300 text-gray-700 hover:bg-gray-50',
  ghost: 'text-gray-700 hover:bg-gray-100',
  danger: 'bg-red-500 text-white hover:bg-red-600',
};
```

### Card Pattern

```typescript
function Card({ children, className }: CardProps) {
  return (
    <div className={cn(
      'bg-white rounded-lg border shadow-sm',
      className
    )}>
      {children}
    </div>
  );
}
```

### Form Field Pattern

```typescript
function FormField({ label, error, children }: FormFieldProps) {
  return (
    <div className="space-y-1">
      <label className="text-sm font-medium">{label}</label>
      {children}
      {error && <p className="text-sm text-red-500">{error}</p>}
    </div>
  );
}
```

## References

- Material Design Guidelines
- Apple Human Interface Guidelines
- Tailwind UI
- Shadcn/UI
