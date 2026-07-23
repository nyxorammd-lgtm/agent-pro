# Frontend Skills

## Frontend Engineering Skills Collection

---

## Purpose

Provide specialized skills for frontend engineering tasks including React, Next.js, TypeScript, and UI implementation.

## Skills

### React Component Skill

```
Purpose: Build reusable, performant React components
Thinking Model: Composition, isolation, performance
Workflow: 1. Design component 2. Implement 3. Test 4. Optimize
Rules: Single responsibility, proper typing, memo when needed
Checklist: Props, state, effects, performance, accessibility
Decision Tree: Class vs function, state management, optimization
Anti-Patterns: God components, prop drilling, unnecessary re-renders
References: React Docs, React Patterns, Kent C. Dodds
```

### Next.js Skill

```
Purpose: Build production-grade Next.js applications
Thinking Model: Server-first, performance, SEO
Workflow: 1. Choose router 2. Implement pages 3. Optimize 4. Deploy
Rules: App Router for new projects, Server Components by default
Checklist: Routing, data fetching, caching, deployment
Decision Tree: App Router vs Pages Router based on requirements
Anti-Patterns: Client components everywhere, no caching, large bundles
References: Next.js Docs, Vercel Blog, Next.js Examples
```

### TypeScript Skill

```
Purpose: Write type-safe, maintainable TypeScript
Thinking Model: Type safety, clarity, strictness
Workflow: 1. Define types 2. Implement 3. Verify 4. Refine
Rules: Strict mode, no any, proper interfaces, branded types
Checklist: Types, interfaces, generics, strict mode
Decision Tree: Interface vs type based on use case
Anti-Patterns: Using any, loose types, inconsistent naming
References: TypeScript Handbook, TypeScript Deep Dive
```

### State Management Skill

```
Purpose: Manage application state effectively
Thinking Model: Right tool for right state, minimal complexity
Workflow: 1. Identify state type 2. Choose tool 3. Implement 4. Test
Rules: Server state → TanStack Query, client state → Zustand
Checklist: Server state, client state, form state, URL state
Decision Tree: TanStack Query vs Zustand vs useState based on state type
Anti-Patterns: Redux for everything, prop drilling, no caching
References: TanStack Query Docs, Zustand Docs
```

### Performance Skill

```
Purpose: Optimize frontend performance
Thinking Model: Measure first, optimize bottlenecks
Workflow: 1. Profile 2. Identify bottlenecks 3. Optimize 4. Verify
Rules: Core Web Vitals, bundle optimization, rendering optimization
Checklist: LCP, INP, CLS, bundle size, rendering performance
Decision Tree: Memo, useMemo, useCallback based on measurement
Anti-Patterns: Premature optimization, over-memoization, large bundles
References: Web.dev, Core Web Vitals, Lighthouse
```

## Common Frontend Patterns

### Compound Components

```typescript
interface TabsProps {
  defaultValue: string;
  children: React.ReactNode;
}

function Tabs({ defaultValue, children }: TabsProps) {
  const [activeTab, setActiveTab] = useState(defaultValue);
  return (
    <TabsContext.Provider value={{ activeTab, setActiveTab }}>
      <div>{children}</div>
    </TabsContext.Provider>
  );
}
```

### Custom Hooks

```typescript
function useLocalStorage<T>(key: string, initialValue: T) {
  const [value, setValue] = useState<T>(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue] as const;
}
```

### Error Boundary

```typescript
class ErrorBoundary extends Component<ErrorBoundaryProps, ErrorBoundaryState> {
  state: ErrorBoundaryState = { hasError: false, error: null };

  static getDerivedStateFromError(error: Error) {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    logger.error('React error boundary caught', { error, errorInfo });
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback;
    }
    return this.props.children;
  }
}
```

## References

- React Documentation
- Next.js Documentation
- TypeScript Handbook
- Tailwind CSS Documentation
