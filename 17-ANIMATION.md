# ANIMATION

## Animation Principles and Implementation Guide

---

## Purpose

Define animation principles, implementation patterns, and performance considerations for web applications. Animation should enhance UX, not distract from it.

## Scope

All animations in web applications.

## Core Principles

1. **Purpose-driven** — Every animation must have a reason
2. **Performant** — Use GPU-accelerated properties only
3. **Accessible** — Respect prefers-reduced-motion
4. **Consistent** — Follow established timing and easing
5. **Subtle** — Less is more

## Animation Timing

### Duration Guidelines

```
Micro-interactions: 100-200ms
├── Button hover/active states
├── Toggle switches
├── Checkbox animations
└── Focus transitions

Small transitions: 200-300ms
├── Dropdown menus
├── Tooltips
├── Toast notifications
└── Tab switches

Medium transitions: 300-500ms
├── Modal open/close
├── Page transitions
├── Accordion expand
└── Card expand

Large transitions: 500-700ms
├── Page transitions (complex)
├── 3D rotations
├── Complex morphing
└── Choreographed sequences
```

### Easing Functions

```css
/* Standard easing (most common) */
transition: all 300ms cubic-bezier(0.4, 0, 0.2, 1);

/* Decelerate (elements entering) */
transition: all 300ms cubic-bezier(0, 0, 0.2, 1);

/* Accelerate (elements exiting) */
transition: all 300ms cubic-bezier(0.4, 0, 1, 1);

/* Sharp (snappy interactions) */
transition: all 200ms cubic-bezier(0.4, 0, 0.6, 1);
```

## CSS Animations

### Transitions

```css
/* Hover effects */
.button {
  transition: background-color 200ms ease, transform 200ms ease;
}

.button:hover {
  background-color: #2563eb;
  transform: translateY(-1px);
}

.button:active {
  transform: translateY(0);
}

/* Focus styles */
.input {
  transition: border-color 200ms ease, box-shadow 200ms ease;
}

.input:focus {
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}
```

### Keyframe Animations

```css
/* Fade in */
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

/* Slide up */
@keyframes slideUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

/* Scale in */
@keyframes scaleIn {
  from { opacity: 0; transform: scale(0.95); }
  to { opacity: 1; transform: scale(1); }
}

/* Spin */
@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.animate-fade-in {
  animation: fadeIn 300ms ease forwards;
}

.animate-slide-up {
  animation: slideUp 300ms ease forwards;
}
```

## Framer Motion

### Basic Animations

```typescript
import { motion } from 'framer-motion';

// Fade in
<motion.div
  initial={{ opacity: 0 }}
  animate={{ opacity: 1 }}
  transition={{ duration: 0.3 }}
>
  Content
</motion.div>

// Slide up on mount
<motion.div
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.3, ease: 'easeOut' }}
>
  Content
</motion.div>

// Hover effects
<motion.button
  whileHover={{ scale: 1.02 }}
  whileTap={{ scale: 0.98 }}
>
  Click me
</motion.button>
```

### Layout Animations

```typescript
// Shared layout animations
import { LayoutGroup, motion } from 'framer-motion';

<LayoutGroup>
  {items.map(item => (
    <motion.div
      key={item.id}
      layout
      layoutId={item.id}
      transition={{ duration: 0.3 }}
    >
      {item.content}
    </motion.div>
  ))}
</LayoutGroup>
```

### Page Transitions

```typescript
// Next.js + Framer Motion
'use client';

import { motion, AnimatePresence } from 'framer-motion';
import { usePathname } from 'next/navigation';

export function PageTransition({ children }: { children: React.ReactNode }) {
  const pathname = usePathname();

  return (
    <AnimatePresence mode="wait">
      <motion.div
        key={pathname}
        initial={{ opacity: 0, y: 20 }}
        animate={{ opacity: 1, y: 0 }}
        exit={{ opacity: 0, y: -20 }}
        transition={{ duration: 0.3 }}
      >
        {children}
      </motion.div>
    </AnimatePresence>
  );
}
```

## Three.js / React Three Fiber

### Basic 3D Scene

```typescript
import { Canvas } from '@react-three/fiber';
import { OrbitControls, PerspectiveCamera } from '@react-three/drei';

function Scene() {
  return (
    <Canvas>
      <PerspectiveCamera makeDefault position={[0, 0, 5]} />
      <ambientLight intensity={0.5} />
      <pointLight position={[10, 10, 10]} />
      <mesh>
        <boxGeometry args={[1, 1, 1]} />
        <meshStandardMaterial color="blue" />
      </mesh>
      <OrbitControls />
    </Canvas>
  );
}
```

### Performance Optimization

```typescript
// Use instanced meshes for many identical objects
import { Instances, Instance } from '@react-three/drei';

function ManyBoxes() {
  return (
    <Instances>
      <boxGeometry />
      <meshStandardMaterial />
      {positions.map((pos, i) => (
        <Instance key={i} position={pos} />
      ))}
    </Instances>
  );
}

// Use frustum culling
<mesh frustumCulled={true}>
  <boxGeometry />
  <meshStandardMaterial />
</mesh>
```

## Performance

### GPU-Accelerated Properties

```
✅ Good (GPU-accelerated):
- transform (translate, scale, rotate)
- opacity
- filter

❌ Bad (triggers layout/paint):
- width, height
- top, left, right, bottom
- margin, padding
- border-width
- font-size
```

### Animation Performance Rules

```
1. Animate only transform and opacity
2. Use will-change sparingly
3. Avoid animating large elements
4. Use requestAnimationFrame for JS animations
5. Batch DOM reads and writes
6. Use CSS containment
7. Test on low-end devices
```

## Accessibility

```css
/* Respect user preferences */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

```typescript
// Check motion preference
const prefersReducedMotion = window.matchMedia(
  '(prefers-reduced-motion: reduce)'
).matches;

// Skip animations if user prefers reduced motion
const variants = {
  initial: { opacity: 0, y: prefersReducedMotion ? 0 : 20 },
  animate: { opacity: 1, y: 0 },
};
```

## Common Mistakes

1. **Animating layout properties** — Causes reflows
2. **No reduced motion support** — Accessibility violation
3. **Over-animating** — Too many animations distract
4. **Inconsistent timing** — Different durations everywhere
5. **No easing** — Linear animations feel robotic
6. **Animating hidden elements** — Performance waste
7. **Missing cleanup** — Animation leaks
8. **No performance testing** — Animations lag on low-end devices

## References

- Framer Motion Documentation
- React Three Fiber Documentation
- CSS Animations Guide (MDN)
- Web Animations API
- Material Design Motion Guidelines
- Animation at Work by Rachel Hinman
