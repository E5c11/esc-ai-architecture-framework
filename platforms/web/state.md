---
id: PLAT-WEB-STATE
type: guide
layer: platforms
platform: [web]
architecture: [web-spa, web-app]
requires: [CORE-COUPLING, CORE-NAMING]
related: [ARCH-WEB, ARCH-WEB-COMPONENTS, ARCH-WEB-APP, ARCH-WEB-APP-COMPOSITION, ARCH-WEB-APP-DOMAIN, PLAT-WEB-REACT, PLAT-WEB-FIREBASE, PLAT-WEB-NEXT, PLAT-WEB-NEXT-STATIC]
tags: [state, use-state, custom-hooks, context, react-router, routing, auth-guard, local-storage, persistence, schema-version, migration, hydration, use-sync-external-store, app-router]
status: active
---

# State Management and Routing

Extends: `ARCH-WEB`, `ARCH-WEB-COMPONENTS` (`web-spa`); the state tiers apply to `ARCH-WEB-APP` as well

## Scope

The three state tiers and the Context rules apply to `web-spa` and `web-app`.
The hook-shape, hook-location and routing rules describe the SPA's
`react-router-dom` model and are `web-spa` only; `web-app` has its own
equivalents in `ARCH-WEB-APP` and `PLAT-WEB-NEXT`. `requires` deliberately lists
no architecture overview, so a `web-app` lookup does not load the SPA model.

| Rule or section | Applies to | In `web-app` |
|---|---|---|
| Tier 1 (`useState`), Tier 3 (Context) | `web-spa`, `web-app` | Same |
| `PLAT-WEB-STATE-CTX-01` | `web-spa`, `web-app` | Same |
| `PLAT-WEB-STATE-CTX-02` | `web-spa`, `web-app` | Applies wherever auth state exists in the client. In the `server` runtime auth is enforced by a server-only session helper that every protected page, Server Function and Route Handler calls (`PLAT-WEB-NEXT-MW-01`; `proxy.ts` is at most an optional, cookie-only early redirect); `AuthContext` only mirrors the signed-in state for display and is never the access boundary |
| `PLAT-WEB-STATE-HOOK-01` | `web-spa` | A `web-app` hook exposes `Outcome`-typed state (`PAT-OUTCOME`), per `ARCH-WEB-APP` |
| `PLAT-WEB-STATE-HOOK-02` | `web-spa` | A `web-app` hook lives in `features/{feature}/hooks/` (`ARCH-WEB-APP`'s feature folder structure) |
| Routing, `PLAT-WEB-ROUTE-GUARD-01`, SEO meta tags | `web-spa` | File-based routing (`PLAT-WEB-NEXT`); access is checked by the server-only session helper, not a guard component (`PLAT-WEB-NEXT-MW-01`) |
| Persisted client state, `PLAT-WEB-STATE-PERSIST-01` to `-04` | `web-spa`, `web-app` | Same, in Client Components of either runtime; the store lives in `features/{feature}/data/` and reaches hooks through the composition (`ARCH-WEB-APP-COMPOSE-CONTEXT-01`) |

In a Next.js App Router app every tier lives in Client Components (`'use client'`). Those components are
also rendered on the server (at request time, or at build time under `static-export`), so anything that
reads the browser follows `PLAT-WEB-STATE-PERSIST-03` whichever runtime the project declares.

## State management tiers

Use the simplest tier that solves the problem. Add complexity only when a simpler
tier genuinely cannot support the requirement.

### Tier 1: `useState` — local, isolated state

Default for all component-local state: form inputs, toggles, UI mode switches.

```typescript
const [value, setValue]     = useState<string>('');
const [loading, setLoading] = useState(false);
const [isOpen, setIsOpen]   = useState(false);
```

### Tier 2: Custom hook — reusable or side-effect-bearing logic

*(The shape and location rules below are `web-spa`; see Scope.)*

Use a custom hook when the same data-fetching or side-effect logic is needed
in more than one component, or when the logic is complex enough to warrant its
own file.

```rule
id: PLAT-WEB-STATE-HOOK-01
statement: Every data-fetching hook MUST return the three-field shape `{ data, loading, error }`.
type: hard
scope: return-type
enforced_by: [reviewer]
violation_message: Violates PLAT-WEB-STATE-HOOK-01 — Every data-fetching hook MUST return the three-field shape `{ data, loading, error }`.
```

The consumer (container component) guards all three states before rendering. Never return only `data` without `loading` and `error` — the container cannot safely guard without them.

```typescript
// src/hooks/useItems.ts
export const useItems = (): { items: Item[]; loading: boolean; error: string | null } => {
  const [items,   setItems]   = useState<Item[]>([]);
  const [loading, setLoading] = useState(true);
  const [error,   setError]   = useState<string | null>(null);

  useEffect(() => {
    // fetch or subscribe...
    return cleanup;
  }, []);

  return { items, loading, error };
};
```

```rule
id: PLAT-WEB-STATE-HOOK-02
statement: Custom hooks MUST live in `src/hooks/`.
type: hard
scope: behavior
enforced_by: [reviewer]
violation_message: Violates PLAT-WEB-STATE-HOOK-02 — Custom hooks MUST live in `src/hooks/`.
```

Data-fetching logic MUST NOT be embedded inside component function bodies. Components call hooks; hooks own the fetching logic.

### Tier 3: React Context — global or cross-tree shared state

Use Context for state that must be accessible across the entire component tree
without prop drilling: authentication state, theme selection, user preferences.

```typescript
// src/contexts/AuthContext.tsx
interface AuthContextValue {
  user: User | null;
  loading: boolean;
}

const AuthContext = createContext<AuthContextValue>({ user: null, loading: true });

export const AuthProvider: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const [user, setUser]       = useState<User | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    return onAuthStateChanged(auth, u => {
      setUser(u);
      setLoading(false);
    });
  }, []);

  return <AuthContext.Provider value={{ user, loading }}>{children}</AuthContext.Provider>;
};

export const useAuth = () => useContext(AuthContext);
```

```rule
id: PLAT-WEB-STATE-CTX-01
statement: Do not use Redux or Zustand unless the project grows beyond what Context + hooks can reasonably handle.
type: soft
scope: behavior
enforced_by: [reviewer]
violation_message: Violates PLAT-WEB-STATE-CTX-01 — Do not use Redux or Zustand unless the project grows beyond what Context + hooks can reasonably handle.
```

Global state managers add serialisation and devtool overhead that is not justified for dashboard or website scale.

```rule
id: PLAT-WEB-STATE-CTX-02
statement: Auth state MUST be owned by `AuthContext`.
type: hard
scope: behavior
enforced_by: [reviewer]
violation_message: Violates PLAT-WEB-STATE-CTX-02 — Auth state MUST be owned by `AuthContext`.
```

All components that need the current user call `useAuth()`. Never call `onAuthStateChanged` directly inside a component — it creates multiple listeners and the subscription is not cleaned up on unmount.

## Persisted client state

*(`web-spa` and `web-app`. Tokens are not covered here: they follow `PLAT-WEB-HTTP-BROWSER-STORE-01` or
`PLAT-WEB-STAFF-SESSION-STORE-01`.)*

State the user builds up and expects to find again on the next visit (a draft, a selection, a layout
preference) is kept in `localStorage`. That value outlives the code that wrote it: next week's deploy reads
what last month's wrote, the user can edit it in devtools, and the browser may refuse access altogether.
It is a provider like any other, and gets a module that owns it.

```
features/{feature}/
├── domain/draft.ts                 The value's type, its safe default, pure transitions (add, remove, reorder)
├── data/LocalStorageDraftStore.ts  Key, version, migrations, schema parse, read/write/subscribe
├── data/draftMigrations.ts         Pure: v1 → v2 → … → current. Tested with stored samples of every version
└── hooks/useDraft.ts               useSyncExternalStore over the store; actions = transition + write
```

```rule
id: PLAT-WEB-STATE-PERSIST-01
statement: Client state persisted in browser storage MUST be owned by one store module per feature, in that feature's `data/` folder, under one key namespaced by app and feature; no other module MAY read or write that key, and two features MUST NOT share a store.
type: hard
scope: structure
evidence: exercised
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-WEB-STATE-PERSIST-01 — Persisted client state is owned by one store module per feature, in its `data/` folder, under one app-and-feature key; nothing else touches the key and features do not share a store.
```

The store is the single source of truth for that state (`CORE-SSOT`): the hook reads from it and every
change goes through it, so the screen and the saved copy cannot disagree. It is built by the client
composition and reaches hooks through the context (`ARCH-WEB-APP-COMPOSE-CONTEXT-01`); it takes the
storage as a constructor argument (`Pick<Storage, 'getItem' | 'setItem' | 'removeItem'>`, or a function
returning it) so a test passes an in-memory one. Unlike a DataSource it is synchronous and returns a value,
not an `Outcome`: its only failure mode is "use the safe default", which `PLAT-WEB-STATE-PERSIST-02`
defines. Another feature that needs to change the state uses this feature's public surface (an action
component passed in by the route, `ARCH-WEB-APP-FEAT-ROUTE-02`), not the key.

```rule
id: PLAT-WEB-STATE-PERSIST-02
statement: The stored value MUST be an envelope carrying a schema version; reading MUST migrate an older version forward one step at a time through pure, tested functions and then parse the result with a schema parser; a value that is not valid JSON, fails the parse, or has a version newer than the code knows MUST be replaced by the safe default (with the raw value kept under one backup key), and MUST NOT be merged field by field into the default.
type: hard
scope: behavior
evidence: exercised
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-WEB-STATE-PERSIST-02 — Store a versioned envelope; migrate older versions step by step with pure tested functions, then schema-parse; invalid, unparseable or newer-than-known values become the safe default (raw value kept under one backup key), never merged into it.
```

```typescript
// features/test-draft/data/LocalStorageDraftStore.ts (abridged)
const KEY = 'portal:test-draft';                                         // app:feature
const CURRENT = 3;

function decode(raw: string | null): Draft {
  if (raw === null) return emptyDraft();
  try {
    let { version, value } = envelopeSchema.parse(JSON.parse(raw));   // { version: number, value: unknown }
    if (version > CURRENT) return discard(raw);                          // written by a newer build
    for (; version < CURRENT; version++) value = MIGRATIONS[version](value); // v1→v2, v2→v3
    const parsed = draftSchema.safeParse(value);
    return parsed.success ? parsed.data : discard(raw);
  } catch {
    return discard(raw);                                                  // not JSON, or a migration threw
  }
}
```

`{ ...emptyDraft(), ...JSON.parse(saved) }` is the pattern this rule replaces: it accepts any shape, lets a
renamed field linger forever, and turns a wrong type into a crash three screens later. A migration is a pure
function of the old value (`ARCH-WEB-APP-DOM-PURE-01`), tested with a real sample of each old version kept
in the test folder; a version is only ever added, never edited once shipped. Values written before the
envelope existed are read once from their old key, migrated, written under the new key, and the old key
removed. The stored value is plain serialisable data (`ARCH-WEB-APP-DOM-SERIAL-01`). A reset is logged once
without the value (`ARCH-WEB-APP-OBS-REDACT-01`). The single backup key is overwritten by the next discard;
it exists so a support request can recover a draft, not as a history.

```rule
id: PLAT-WEB-STATE-PERSIST-03
statement: Storage MUST NOT be touched on import, while the store is constructed, or during a render on the server; Components MUST read persisted state through `useSyncExternalStore` with a server snapshot that returns the safe default (or in an effect after mount), the safe default MUST be deterministic (no random ids, no current time), and every storage call MUST be wrapped so a failure leaves the app working in memory.
type: hard
scope: behavior
evidence: exercised
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-WEB-STATE-PERSIST-03 — No storage access on import, construction or server render; read through `useSyncExternalStore` with a server snapshot equal to the deterministic safe default (or after mount); wrap every storage call so the app keeps working in memory.
```

A Client Component is rendered on the server first, where `window` does not exist, and React hydrates
the browser's first render against that HTML. With `useSyncExternalStore(subscribe, getSnapshot,
getServerSnapshot)`, React uses the server snapshot during hydration and re-renders with the client
snapshot straight after, so the saved draft appears without a hydration mismatch. That only holds if the
default is identical on both sides: a default section with `crypto.randomUUID()` as its id renders one id on
the server and another in the browser. `getSnapshot` MUST return the same object until the value changes
(keep the decoded value in memory and decode only when the raw string changes), or React re-renders in a
loop. `localStorage` throws in some private windows and when site data is blocked; the store then keeps
the value in memory for the session. This is the persisted-state form of
`PLAT-WEB-NEXT-STATIC-BROWSER-01`.

```rule
id: PLAT-WEB-STATE-PERSIST-04
statement: The store MUST NOT write before it has read the stored value, every change MUST go through the store, which writes and then notifies its subscribers, and the store SHOULD subscribe to the `storage` event so a change made in another tab reaches this one.
type: hard
scope: behavior
evidence: exercised
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-WEB-STATE-PERSIST-04 — Never write before the stored value is read; all changes go through the store, which writes then notifies subscribers; listen for the `storage` event for other tabs.
```

An effect that saves on every state change runs once with the initial default before the effect that
restores has finished, and the saved draft is gone; a `loaded` flag is the usual patch. With the store as
the owner, the first read happens inside `getSnapshot` and a write is only possible after it, so the
ordering problem cannot occur. The `storage` event fires only in other tabs of the same origin; the store
re-decodes the new raw value and notifies, so two open tabs do not overwrite each other's edits with stale
copies.

### Testing

The migrations and the decoder are tested with plain inputs: one stored sample per version, a corrupt
string, a newer version, a value of the right version with a wrong field. The store is tested with an
in-memory storage, including one that throws on every call. The hook is tested with `renderHook` inside a
provider whose graph holds that store (`ARCH-WEB-APP-HOOK-TEST-01`), and one test renders it on the server
(`renderToString` from `react-dom/server`) to confirm it produces the default without touching storage.

## Routing

*(`web-spa` only. A `web-app` uses file-based routing; see `PLAT-WEB-NEXT`.)*

Use `react-router-dom` v6+. Route structure lives in `App.tsx`.

### Website routing

```tsx
<BrowserRouter>
  <Routes>
    <Route path="/"        element={<Home />} />
    <Route path="/about"   element={<About />} />
    <Route path="*"        element={<Navigate to="/" replace />} />
  </Routes>
</BrowserRouter>
```

Always include a catch-all `path="*"` that redirects to the home route.

### Dashboard routing — protected routes

```tsx
<BrowserRouter>
  <Routes>
    <Route path="/login" element={<LoginScreen />} />
    <Route element={<AuthGuard />}>
      <Route element={<AppShell />}>
        <Route path="/"         element={<OverviewPage />} />
        <Route path="/users"    element={<UsersPage />} />
        <Route path="/content"  element={<ContentPage />} />
      </Route>
    </Route>
  </Routes>
</BrowserRouter>
```

```rule
id: PLAT-WEB-ROUTE-GUARD-01
statement: Every protected route MUST be wrapped in an `AuthGuard`.
type: hard
scope: behavior
enforced_by: [reviewer]
violation_message: Violates PLAT-WEB-ROUTE-GUARD-01 — Every protected route MUST be wrapped in an `AuthGuard`.
```

The guard reads auth state from `AuthContext` and redirects to the login route if the user is unauthenticated.

```typescript
// src/auth/AuthGuard.tsx
const AuthGuard: React.FC = () => {
  const { user, loading } = useAuth();

  if (loading) return <LoadingSpinner />;
  if (!user)   return <Navigate to="/login" replace />;

  return <Outlet />;
};
```

The guard handles the loading state explicitly — never render the protected content
while auth state is still resolving.

### Active route detection

```typescript
const location = useLocation();
const isActive = (path: string) =>
  location.pathname === path || location.pathname.startsWith(path + '/');
```

### SEO meta tags (websites only)

Use `react-helmet-async` with `HelmetProvider` at the root. Each page declares
its own `<title>` and `<meta name="description">`:

```tsx
// main.tsx — wrap the app
<HelmetProvider><App /></HelmetProvider>

// Home.tsx — set page-specific meta
<Helmet>
  <title>Page Title – Brand Name</title>
  <meta name="description" content="Page description for search engines." />
</Helmet>
```
