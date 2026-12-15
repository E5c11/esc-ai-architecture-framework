---
id: PLAT-WEB-DS-COMPONENT
type: guide
layer: platforms
platform: [web]
architecture: [web-app, web-content]
requires: [CORE-COUPLING, PLAT-WEB-DS-THEME]
related: [PLAT-WEB-DS-ICONS, PLAT-WEB-NEXT]
tags: [design-system, component, shared-components, server-components, client-components, tailwind]
status: active
---

# Design System — Shared Components

## Shared component location

```rule
id: PLAT-WEB-DS-COMPONENT-01
statement: A component used by two or more features MUST move to the shared `components/ui/` directory — never be duplicated across feature-local component files.
type: soft
scope: structure
enforced_by: [reviewer]
violation_message: Violates PLAT-WEB-DS-COMPONENT-01 — promote a component used by 2+ features to `components/ui/` instead of duplicating it.
```

This mirrors `ARCH-WEB-CONTENT-SHARED-01`'s co-locate-until-reused
threshold — already governing content-object promotion for `web-content` —
restated here for components instead of content. The reuse threshold is the
same for the same reason: co-location is the right default until a second
consumer actually appears, at which point duplication (not premature
sharing) becomes the risk.

```
components/
└── ui/
    ├── Button.tsx
    ├── Card.tsx
    └── Input.tsx
features/
└── questions/
    └── components/
        └── QuestionRow.tsx   # feature-local until a second feature needs it
```

## Server-vs-Client default

A component in `components/ui/` follows the same default `PLAT-WEB-NEXT`
establishes for any component under `app/`: a Server Component unless it
itself needs browser-only APIs, local state, or event handlers. A shared
`Button` that only renders markup and forwards an `onClick` prop stays a
Server Component — passing a function as a prop from a Server Component
into a Client Component's `onClick` is fine; what pulls a component itself
across the boundary is using `useState`, `useEffect`, or a browser API
inside its own body. See `PLAT-WEB-NEXT-CLIENT-01`; this doc does not
re-derive that rule, only applies it to shared components specifically.

## Component signature convention

```tsx
interface ButtonProps {
  children: React.ReactNode;
  variant?: 'primary' | 'secondary';
  disabled?: boolean;
  onClick?: () => void;
  className?: string;
}

export function Button({ children, variant = 'primary', disabled = false, onClick, className }: ButtonProps) {
  return (
    <button
      onClick={onClick}
      disabled={disabled}
      className={cn(
        'rounded-md px-md py-sm text-label',
        variant === 'primary'   && 'bg-primary text-white hover:bg-primary-hover',
        variant === 'secondary' && 'bg-surface text-white',
        disabled && 'opacity-38 pointer-events-none',
        className,
      )}
    >
      {children}
    </button>
  );
}
```

Props default to theme tokens, not raw values (`variant` selects a token
combination, not a literal color) — the same "customization defaults to
theme values" discipline `DS-THEME-07` states for mobile, restated here
implicitly through `PLAT-WEB-DS-THEME`'s token rules: nothing about this
component's own props reintroduces a raw hex or pixel value.

A `className` escape hatch is conventional (composed last via a `cn()`
helper so caller overrides win) but should stay an escape hatch, not the
primary way callers style the component — reach for a new `variant` before
reaching for an ad hoc `className` override that fights the component's own
default styling.

## Raw controls live only in shared components

```rule
id: PLAT-WEB-DS-COMPONENT-PRIM-01
statement: Interactive HTML primitives (`<button>`, `<input>`, `<select>`, `<textarea>`, `<dialog>`, `<table>`) and their styling utilities MUST be used directly only inside the shared components in `components/ui/` (or the project's declared shared component folder); features compose those components.
type: hard
scope: structure
enforced_by: [executor, reviewer, ci]
evidence: exercised
violation_message: Violates PLAT-WEB-DS-COMPONENT-PRIM-01 — use the shared component instead of a raw control; add a variant to it if none fits.
```

The web counterpart of `PLAT-MOB-DS-M3-01` (Material 3 only inside the design system). One place for a control means its
focus ring, disabled look, busy state, touch size and spacing are fixed once and every feature gets them. A lint rule
(`no-restricted-syntax` on the JSX element names outside the shared folder) or a drift test enforces it.

## Every state is designed

```rule
id: PLAT-WEB-DS-COMPONENT-STATE-01
statement: Each shared component MUST define its hover, visible focus, disabled, busy (for anything that starts work), selected (where it applies) and error looks from tokens, and a busy control MUST block a second activation.
type: hard
scope: behavior
enforced_by: [executor, reviewer]
evidence: exercised
violation_message: Violates PLAT-WEB-DS-COMPONENT-STATE-01 — give the component its missing state (hover, focus, disabled, busy, selected or error).
```

Mirrors the mobile state variants (disabled alpha, selected container, a loading button that disables itself).

## Previews with fixture data

```rule
id: PLAT-WEB-DS-COMPONENT-PREVIEW-01
statement: The app MUST have a development-only preview route (absent from production builds) that renders every shared component in each of its states and every feature View in each of its ViewState statuses (loaded, empty, loading, error) from fixture data, without a network or a signed-in session.
type: hard
scope: structure
enforced_by: [executor, reviewer]
evidence: exercised
violation_message: Violates PLAT-WEB-DS-COMPONENT-PREVIEW-01 — add the component or View states to the preview route with fixture data.
```

The web counterpart of `@Preview` with fake data (`PLAT-MOB-DS-FAKE-01`). It is what makes a page lookable by an
automated task that cannot sign in: the screenshot gate (`QG-WEB-VISUAL`) photographs this route, and a reviewer can see
every state without setting up data. Keep it behind an environment check read in the composition config (routes may not read `process.env`), on under
`next dev` or an explicit flag, `notFound()` otherwise. With partial prerendering the not-found page may stream under
an already-sent 200; that is acceptable when the page itself is the not-found page and deployments never set the flag.
Feature-owned preview components composed by the route keep the route-layering rules.

## Images

```rule
id: PLAT-WEB-DS-COMPONENT-IMG-01
statement: Content images MUST reserve their space before they load (intrinsic `width`/`height` or an aspect-ratio box, `sizes` for responsive images, `next/image` where the app uses Next.js) and carry `alt` text by `PLAT-WEB-A11Y-ALT-01`; a missing image shows a placeholder, never a broken-image icon or a collapsed box.
type: soft
scope: behavior
enforced_by: [executor, reviewer]
evidence: unproven
violation_message: Violates PLAT-WEB-DS-COMPONENT-IMG-01 — reserve the image's space and give it a placeholder and alt text.
```

## Accessibility

```tsx
<button
  onClick={onDelete}
  aria-label="Delete question"      // PLAT-WEB-A11Y-ARIA-01 — icon-only, no visible label
>
  <TrashIcon />
</button>
```

Shared components are the highest-leverage place to get this right — an
accessibility fix inside `components/ui/Button.tsx` benefits every feature
using it, unlike a fix applied to one feature-local component.
