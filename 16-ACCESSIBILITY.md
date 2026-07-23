# ACCESSIBILITY

## Web Accessibility Guide (WCAG 2.1)

---

## Purpose

Define accessibility standards and practices to ensure all users, including those with disabilities, can use the applications we build. Accessibility is not optional — it's a legal and ethical requirement.

## Scope

All user-facing interfaces.

## Core Principles (POUR)

1. **Perceivable** — Information must be presentable to users in ways they can perceive
2. **Operable** — Interface components must be operable by all users
3. **Understandable** — Information and UI operation must be understandable
4. **Robust** — Content must be robust enough for diverse user agents

## WCAG 2.1 Levels

```
Level A (Minimum)
├── Basic accessibility requirements
├── Without this, some users cannot use the site
└── Must pass for any level of compliance

Level AA (Recommended)
├── Addresses most common barriers
├── Legal requirement in many jurisdictions
└── Target for most projects

Level AAA (Enhanced)
├── Highest level of accessibility
├── Difficult to achieve for all content
└── Target for government/specialized sites
```

## Implementation Checklist

### Semantic HTML

```html
<!-- Use correct heading hierarchy -->
<h1>Page Title</h1>
  <h2>Section Title</h2>
    <h3>Subsection</h3>

<!-- Use semantic elements -->
<nav aria-label="Main navigation">
  <ul>
    <li><a href="/home">Home</a></li>
    <li><a href="/about">About</a></li>
  </ul>
</nav>

<main>
  <article>
    <header>Article Header</header>
    <section>Content</section>
  </article>
</main>

<!-- Use lists for list content -->
<ul>
  <li>Item 1</li>
  <li>Item 2</li>
</ul>
```

### ARIA Attributes

```html
<!-- Labels -->
<input type="email" aria-label="Email address" />
<input type="email" aria-labelledby="email-label" />
<span id="email-label">Email</span>
<input type="email" aria-describedby="email-help" />
<span id="email-help">We'll never share your email</span>

<!-- States -->
<button aria-pressed="false">Toggle</button>
<div aria-hidden="true">Decorative content</div>
<input aria-required="true" />
<div aria-live="polite">Dynamic content</div>

<!-- Roles -->
<div role="alert">Error message</div>
<div role="status">Loading...</div>
<div role="dialog" aria-modal="true">Modal content</div>
```

### Keyboard Navigation

```typescript
// Focus management
function Modal({ isOpen, onClose, children }: ModalProps) {
  const closeRef = useRef<HTMLButtonElement>(null);

  useEffect(() => {
    if (isOpen) {
      closeRef.current?.focus();
    }
  }, [isOpen]);

  useEffect(() => {
    const handleEscape = (e: KeyboardEvent) => {
      if (e.key === 'Escape') onClose();
    };
    if (isOpen) {
      document.addEventListener('keydown', handleEscape);
      return () => document.removeEventListener('keydown', handleEscape);
    }
  }, [isOpen, onClose]);

  if (!isOpen) return null;

  return (
    <div role="dialog" aria-modal="true" aria-labelledby="modal-title">
      <h2 id="modal-title">Modal Title</h2>
      {children}
      <button ref={closeRef} onClick={onClose}>Close</button>
    </div>
  );
}
```

### Focus Styles

```css
/* Visible focus indicators */
:focus-visible {
  outline: 2px solid #3b82f6;
  outline-offset: 2px;
}

/* Don't remove focus for mouse users */
:focus:not(:focus-visible) {
  outline: none;
}

/* Skip to main content */
.skip-link {
  position: absolute;
  top: -40px;
  left: 0;
  background: #3b82f6;
  color: white;
  padding: 8px;
  z-index: 100;
}

.skip-link:focus {
  top: 0;
}
```

### Color and Contrast

```
Minimum contrast ratios:
- Normal text: 4.5:1
- Large text (18px+): 3:1
- UI components: 3:1

Tools:
- Chrome DevTools Accessibility panel
- axe DevTools
- WebAIM Contrast Checker
```

### Images

```html
<!-- Informative images -->
<img src="chart.png" alt="Sales increased 25% from Q1 to Q2 2024" />

<!-- Decorative images -->
<img src="decorative.png" alt="" role="presentation" />

<!-- Complex images (charts, graphs) -->
<figure>
  <img src="chart.png" alt="Sales data for 2024" aria-describedby="chart-desc" />
  <figcaption id="chart-desc">
    Sales increased 25% from Q1 ($1M) to Q2 ($1.25M)
  </figcaption>
</figure>
```

### Forms

```html
<form>
  <!-- Every input needs a label -->
  <div>
    <label for="email">Email address</label>
    <input
      type="email"
      id="email"
      name="email"
      aria-required="true"
      aria-invalid="false"
      aria-describedby="email-error"
    />
    <span id="email-error" role="alert" aria-live="assertive">
      <!-- Error message appears here -->
    </span>
  </div>

  <!-- Group related fields -->
  <fieldset>
    <legend>Shipping Address</legend>
    <!-- Address fields -->
  </fieldset>

  <!-- Error summary -->
  <div role="alert" aria-live="assertive">
    <h2>Please fix the following errors:</h2>
    <ul>
      <li><a href="#email">Email is required</a></li>
    </ul>
  </div>
</form>
```

### Dynamic Content

```typescript
// Live regions for dynamic updates
<div aria-live="polite" aria-atomic="true">
  {/* Content updates announced to screen readers */}
  {searchResults.length} results found
</div>

// Loading states
<div aria-busy={isLoading} aria-live="polite">
  {isLoading ? 'Loading...' : content}
</div>

// Alerts
<div role="alert">
  {error && <p>{error.message}</p>}
</div>
```

## Testing

### Automated Testing

```typescript
// axe-core integration
import { axe, toHaveNoViolations } from 'jest-axe';

expect.extend(toHaveNoViolations);

it('should have no accessibility violations', async () => {
  const { container } = render(<MyComponent />);
  const results = await axe(container);
  expect(results).toHaveNoViolations();
});
```

### Manual Testing Checklist

```
□ Can you navigate with only keyboard?
□ Is focus visible on all interactive elements?
□ Can you reach all interactive elements?
□ Do screen readers announce all content?
□ Are form errors announced?
□ Is color contrast sufficient?
□ Does content reflow at 400% zoom?
□ Do animations respect prefers-reduced-motion?
□ Is there a skip navigation link?
□ Are all images properly labeled?
```

## Common Mistakes

1. **Missing alt text** — Every image needs a purpose
2. **No keyboard navigation** — Not everyone uses a mouse
3. **Poor focus management** — Focus gets lost in modals
4. **Inadequate contrast** — Text hard to read
5. **Missing form labels** — Screen readers can't identify fields
6. **Auto-playing media** — Surprises and distracts users
7. **No error identification** — Errors not associated with fields
8. **Missing ARIA roles** — Components not identified correctly

## Anti-Patterns

1. **Div-itis** — Using divs instead of semantic elements
2. **Click-jacking** — Divs with onClick instead of buttons
3. **Link-jacking** — Spans with onClick instead of links
4. **Focus trapping without escape** — Modal without close mechanism
5. **Inaccessible custom widgets** — Custom components without ARIA
6. **Color-only indication** — Using color to convey information
7. **Auto-playing content** — Without pause/stop controls
8. **Keyboard traps** — Focus stuck in a component

## Tools

- axe DevTools (browser extension)
- WAVE (Web Accessibility Evaluation Tool)
- Lighthouse (Chrome DevTools)
- NVDA (screen reader)
- VoiceOver (macOS/iOS)
- TalkBack (Android)

## References

- WCAG 2.1 Guidelines
- ARIA Authoring Practices Guide
- WebAIM
- Deque University
- Inclusive Components (Heydon Pickering)
