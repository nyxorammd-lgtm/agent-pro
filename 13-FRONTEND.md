# FRONTEND

## Frontend Engineering Guide

---

## Purpose

Define frontend engineering best practices for React, Next.js, TypeScript, Tailwind, and Shadcn. Covers component architecture, state management, performance optimization, and production patterns.

## Scope

All frontend development.

## Core Principles

1. **Performance is a feature** — Slow UIs lose users
2. **Accessibility is mandatory** — Not an afterthought
3. **Component composition > inheritance** — Build from small pieces
4. **Server-first** — Use SSR/ISR when possible
5. **Type safety everywhere** — TypeScript strict mode

## Component Architecture

```
❌ NEVER DO THIS:
function Page() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  // 200 lines of logic, JSX, and styles in one component
}

✅ ALWAYS DO THIS:
function Page() {
  return (
    <Suspense fallback={<Skeleton />}>
      <UserProfile />
    </Suspense>
  );
}

function UserProfile() {
  const { user, loading, error } = useUser();  // Custom hook
  if (loading) return <Spinner />;
  if (error) return <ErrorMessage error={error} />;
  return <UserCard user={user} />;
}

WHY: Small, focused components are easier to test, reuse, and maintain
```

### Atomic Design

```
atoms/     → Button, Input, Badge, Icon
molecules/ → SearchBar, FormField, CardHeader
organisms/ → Navigation, ProductCard, UserMenu
templates/ → PageLayout, DashboardLayout
pages/     → Home, ProductDetail, Settings
```

### Component Patterns

```typescript
// Compound Components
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

Tabs.List = function TabsList({ children }: { children: React.ReactNode }) {
  return <div role="tablist">{children}</div>;
};

Tabs.Tab = function Tab({ value, children }: { value: string; children: React.ReactNode }) {
  const { activeTab, setActiveTab } = useTabsContext();
  return (
    <button
      role="tab"
      aria-selected={activeTab === value}
      onClick={() => setActiveTab(value)}
    >
      {children}
    </button>
  );
};
```

### Render Props vs Hooks

```typescript
// Prefer hooks over render props
// OLD: Render Props
<MouseTracker render={(pos) => <Crosshair x={pos.x} y={pos.y} />} />

// NEW: Custom Hook
function useMousePosition() {
  const [pos, setPos] = useState({ x: 0, y: 0 });
  useEffect(() => {
    const handler = (e: MouseEvent) => setPos({ x: e.clientX, y: e.clientY });
    window.addEventListener('mousemove', handler);
    return () => window.removeEventListener('mousemove', handler);
  }, []);
  return pos;
}
```

## State Management

### Decision Framework

```
What kind of state?
├── Server state → TanStack Query
├── URL state → URL search params
├── Form state → React Hook Form + Zod
├── Complex client state → Zustand
├── Simple local state → useState
└── Component state → useReducer
```

### Server State (TanStack Query)

```typescript
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

function UserList() {
  const { data: users, isLoading, error } = useQuery({
    queryKey: ['users'],
    queryFn: () => fetch('/api/users').then(r => r.json()),
    staleTime: 5 * 60 * 1000, // 5 minutes
  });

  const queryClient = useQueryClient();
  const createUser = useMutation({
    mutationFn: (input: CreateUserInput) =>
      fetch('/api/users', { method: 'POST', body: JSON.stringify(input) }),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['users'] });
    },
  });

  if (isLoading) return <Skeleton />;
  if (error) return <Error message={error.message} />;

  return (
    <ul>
      {users.map(user => <li key={user.id}>{user.name}</li>)}
    </ul>
  );
}
```

### Client State (Zustand)

```typescript
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface CartStore {
  items: CartItem[];
  addItem: (item: CartItem) => void;
  removeItem: (id: string) => void;
  total: () => number;
}

export const useCartStore = create<CartStore>()(
  persist(
    (set, get) => ({
      items: [],
      addItem: (item) => set((state) => ({ items: [...state.items, item] })),
      removeItem: (id) => set((state) => ({
        items: state.items.filter(i => i.id !== id),
      })),
      total: () => get().items.reduce((sum, item) => sum + item.price * item.quantity, 0),
    }),
    { name: 'cart-storage' }
  )
);
```

## Performance Optimization

### Bundle Optimization

```typescript
// Code splitting
const Dashboard = lazy(() => import('./pages/Dashboard'));
const Settings = lazy(() => import('./pages/Settings'));

// Tree shaking — import specific modules
import { debounce } from 'lodash-es'; // ✅
import _ from 'lodash'; // ❌

// Dynamic imports for heavy libraries
async function loadChart() {
  const { Chart } = await import('chart.js');
  return Chart;
}
```

### Rendering Optimization

```typescript
// Memoization
const ExpensiveList = memo(function ExpensiveList({ items }: { items: Item[] }) {
  return items.map(item => <ExpensiveItem key={item.id} item={item} />);
});

// useMemo for expensive computations
const sortedItems = useMemo(() => {
  return items.sort((a, b) => a.name.localeCompare(b.name));
}, [items]);

// useCallback for stable references
const handleClick = useCallback((id: string) => {
  onSelect(id);
}, [onSelect]);

// Virtual scrolling for large lists
import { useVirtualizer } from '@tanstack/react-virtual';
```

### Next.js Optimization

```typescript
// Server Components (default in App Router)
async function ProductPage({ params }: { params: { id: string } }) {
  const product = await getProduct(params.id); // Runs on server
  return <ProductCard product={product} />;
}

// ISR (Incremental Static Regeneration)
export const revalidate = 60; // Revalidate every 60 seconds

// Streaming with Suspense
export default function Page() {
  return (
    <Suspense fallback={<Skeleton />}>
      <SlowComponent />
    </Suspense>
  );
}
```

## CSS/Tailwind Patterns

```typescript
// Responsive design
<div className="w-full md:w-1/2 lg:w-1/3 p-4">

// Dark mode
<div className="bg-white dark:bg-gray-900 text-black dark:text-white">

// Animations
<div className="transition-all duration-300 hover:scale-105">

// Conditional classes
import { cn } from '@/lib/utils';
<div className={cn(
  "base-classes",
  isActive && "active-classes",
  variant === "primary" && "primary-classes",
)}>
```

## Common Mistakes

1. **Unnecessary re-renders** — Memoize expensive components
2. **Missing keys** — Always use stable, unique keys
3. **Inline functions in JSX** — Creates new reference each render
4. **Missing error boundaries** — Catch rendering errors
5. **No loading states** — Always show loading indicators
6. **Missing accessibility** — Keyboard navigation, ARIA
7. **Hydration mismatches** — Server and client render must match
8. **Bundle bloat** — Use dynamic imports and tree shaking

## References

- React Documentation (react.dev)
- Next.js Documentation
- Tailwind CSS Documentation
- TanStack Query Documentation
- Zustand Documentation
