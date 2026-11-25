---
id: ARCH-WEB-APP-FEATURE-STRUCTURE
type: guide
layer: architectures
platform: [web]
architecture: [web-app]
requires: [ARCH-WEB-APP, ARCH-WEB-APP-COMPONENT, ARCH-WEB-APP-HOOK, CORE-NAMING, CORE-COUPLING]
related: [ARCH-WEB-APP-MODULES, ARCH-WEB-APP-COMPOSITION, ARCH-PC-FEATURE, PLAT-WEB-DS-COMPONENT, PLAT-WEB-NEXT, PLAT-WEB-PDF, PLAT-WEB-STATE, ARCH-WEB-APP-DATASOURCE]
tags: [feature, structure, folders, routes, app-router, public-surface, shared, promotion, migration, lib, path-alias, route-handler]
status: active
---

# Feature Structure

## Responsibility

Say where each kind of file goes, so that a new feature has an obvious shape and an
existing one can be navigated without a map. The dependency rules between layers are
owned by `ARCH-WEB-APP` (`ARCH-WEB-APP-DEP-01` to `-08`); this document owns the
folder layout, the route boundary, the public surface of a feature, and what may live
in shared code.

This restates `ARCH-PC-FEATURE` for a Next.js project.

## Layout

```
app/                                  Next.js routes, and nothing but Next.js file conventions
├── layout.tsx                        Root layout: AppProvider, theme
├── globals.css
├── (app)/region/[region]/page.tsx    Route: composes one feature page. Nothing else
├── (app)/region/[region]/error.tsx   Route boundary files live with the route
└── api/{name}/route.ts               Segment config + one call to a handler from a feature's server.ts
proxy.ts                              Request interception (`PLAT-WEB-NEXT-MW-01`); delegates to a feature's server.ts

features/{feature}/
├── components/                       {Feature}Page.tsx (server shell), {Feature}View.tsx (root view), presentational components
├── hooks/                            use{Feature}.ts, the presentation mapping, ViewState types
├── useCases/                         {Action}{Entity}UseCase.ts, only once the threshold is met
├── domain/                           Entities, value objects, pure transforms for this feature
├── data/                             DataSource and Repository interfaces, implementations, mappers, fakes, contract tests; persisted client stores
├── content/                          Static strings, tables, chart definitions
├── actions/                          Server Actions (`server` runtime)
├── api/                              Route Handler implementations (`server` runtime); app/**/route.ts calls them
├── pdf/                              Server-rendered documents (`PLAT-WEB-PDF`)
├── index.ts                          The feature's public surface (client-safe)
└── server.ts                         The server-only public surface (`server` runtime, ARCH-WEB-APP-MOD-API-02)

data/                                 Code several DataSources share (error translation, client setup). May import the SDK

shared/
├── ui/                               Presentational components two or more features use
├── domain/                           Domain code two or more features use
└── {concept}/                        Framework-free code named for what it does (dates/, money/); never lib/, utils/ or common/

composition/                          Builds and wires the graph (ARCH-WEB-APP-COMPOSITION)

scripts/                              Build-time entry points (a content snapshot); import only a feature's data/ schema modules
snapshot/                             Build-time content files (ARCH-WEB-APP-DS-SNAPSHOT-01): data, not code
assets/                               Files the server reads at run time (fonts), with their licence files
```

The folders sit at the project root or under `src/`, whichever the project chose; one root path alias
(`@/*`) covers both. Next.js only routes files under `app/`, so the `api/route.ts` that `ARCH-WEB-APP`'s
folder sketch places in a feature is the handler implementation, kept in `features/{feature}/api/`, and the
`route.ts` that Next.js finds lives in `app/` and calls it.

```rule
id: ARCH-WEB-APP-FEAT-STRUCT-01
statement: Each feature MUST live under `features/{feature}/` with its layers in the folders above, and a layer folder MUST be created only when the feature has code for it.
type: hard
scope: structure
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-FEAT-STRUCT-01 — Each feature MUST live under `features/{feature}/` with its layers in the folders above, and a layer folder MUST be created only when the feature has code for it.
```

An empty `useCases/` folder is a promise the feature has not kept
(`ARCH-WEB-APP-USECASE-01`).

```rule
id: ARCH-WEB-APP-FEAT-PLACE-01
statement: Each kind of file MUST live in the folder the feature layout assigns to its layer.
type: hard
scope: structure
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-FEAT-PLACE-01 — Each kind of file MUST live in the folder the feature layout assigns to its layer.
```

Presentation types and domain types are different things; do not mix them in one
file. The error union is shared across features by design
(`ARCH-WEB-APP-ERR-CLASSES`), so a feature does not define its own.

## Routes are thin

```rule
id: ARCH-WEB-APP-FEAT-ROUTE-01
statement: A route file (`page.tsx`, `layout.tsx`) MUST only compose features and route-level boundary files; it MUST NOT contain logic, data fetching of its own, or markup beyond layout.
type: hard
scope: structure
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-FEAT-ROUTE-01 — A route file (`page.tsx`, `layout.tsx`) MUST only compose features and route-level boundary files; it MUST NOT contain logic, data fetching of its own, or markup beyond layout.
```

```rule
id: ARCH-WEB-APP-FEAT-ROUTE-03
statement: `app/` MUST contain only Next.js file-convention files (`page`, `layout`, `route`, `loading`, `error`, `not-found`, `template`, `default`, metadata files) and global styles; a component, Server Action or helper used by one route MUST still live in a feature, and a `route.ts` MUST hold only segment config and a call to a handler exported from a feature's `server.ts`.
type: hard
scope: structure
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-FEAT-ROUTE-03 — `app/` holds only Next.js file-convention files and global styles; components, Server Actions and helpers live in a feature; a `route.ts` holds only segment config and a call to a handler from a feature's `server.ts`.
```

Next.js allows colocating any file in `app/`, which is how a `SignInForm.tsx` and an `actions.ts` end up
beside a page and outside every layer rule. The architecture check scans `features/`; a component left in
`app/` is not checked at all. Segment config (`maxDuration`, `dynamicParams`) stays in the route file as a
literal, because Next.js reads it from that file at build time.

```typescript
// app/api/pdf/route.ts: the whole file
import { generateTestPdf } from '@/features/test-paper/server';
export const maxDuration = 30;
export async function POST(request: Request) { return generateTestPdf(request); }
```

```rule
id: ARCH-WEB-APP-FEAT-ROUTE-02
statement: Composition of two or more features on one screen MUST happen in the route (or a layout), never inside either feature.
type: hard
scope: structure
evidence: unproven
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-FEAT-ROUTE-02 — Composition of two or more features on one screen MUST happen in the route (or a layout), never inside either feature.
```

The route is the one place allowed to know several features. When feature A needs to
show something feature B owns, the route renders B and passes it to A as `children`
or a slot prop. A imports nothing of B (`ARCH-WEB-APP-DEP-07`), and the cross-feature
decision does not hide in a hook "because the route felt like too many layers".

### Content routes in a web-app

Many web-apps also carry pages that are only content: a home page, an FAQ, a privacy
policy. They have no data, no state and no user action beyond links, so wrapping each in
a feature with a Hook and a DataSource adds layers that hold nothing.

```rule
id: ARCH-WEB-APP-FEAT-CONTENT-01
statement: A route whose page is only build-time content (no data access, no feature state, no user action beyond links) MAY render its content and shared presentational components directly instead of composing a feature, and MUST then follow `ARCH-WEB-CONTENT`'s text, shared-content and metadata rules; as soon as it gains data access, feature state or an action, that part MUST move into a feature.
type: hard
scope: structure
evidence: exercised
enforced_by: [planner, reviewer]
violation_message: Violates ARCH-WEB-APP-FEAT-CONTENT-01 — A content-only route MAY render content and shared presentational components directly, and MUST then follow `ARCH-WEB-CONTENT`'s text, shared-content and metadata rules; data access, state or an action MUST move into a feature.
```

The rules that apply to such a route are `ARCH-WEB-CONTENT-NOLITERAL-01` (text from a
content object), `ARCH-WEB-CONTENT-SHARED-01` (content used twice moves to
`content/shared/`) and `ARCH-WEB-CONTENT-SEO-01` (the route owns its metadata). A route
that mixes both, such as a marketing page with a sign-up form, renders the content
directly and the form as a feature, and the route composes the two
(`ARCH-WEB-APP-FEAT-ROUTE-02`). This is how a site that began as `web-content` adopts
`web-app` for its first interactive feature without restructuring every page.

Three points from the first slice (`ampm-website` home page with a competition banner):

- **Shared UI state is not feature state.** A navigation menu that opens and closes, or a download bar that
  expands on scroll, keeps the route content-only. What moves into a feature is data access, state derived
  from data, and actions.
- **Provider scope.** The route wraps only the feature in the composition's provider, so the rest of the
  page stays a Server Component. Each wrapped island builds its own graph; when a route gains a second
  island, wrap the narrowest element that contains both (or move the provider to the layout), so the page
  has one graph.
- **An optional island may render nothing.** A banner or teaser on a content page shows nothing while it
  loads, when there is nothing to show, and when its data fails; the Hook still holds the `AppError`
  (`ARCH-WEB-APP-HOOK-ERROR-01`) and the Component decides to render nothing, and the failure is logged once
  by the DataSource. A broken extra must not put an error on a page whose job is content.

## Public surface

The import side is `ARCH-WEB-APP-DEP-07`: other code imports a feature only through
this file. The export side is this rule: a small surface is what lets a feature's
insides change freely.

## Shared code

```rule
id: ARCH-WEB-APP-FEAT-SHARED-01
statement: Code MUST move to `shared/` only when a second feature actually needs it, and MUST NOT be moved there in advance of a second consumer.
type: hard
scope: structure
evidence: unproven
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-FEAT-SHARED-01 — Code MUST move to `shared/` only when a second feature actually needs it, and MUST NOT be moved there in advance of a second consumer.
```

Promotion on a guess produces shared code with one consumer and a vague owner. The
UI-specific form of this rule is `PLAT-WEB-DS-COMPONENT-01`.

```rule
id: ARCH-WEB-APP-FEAT-SHARED-02
statement: `shared/` MUST NOT host a component, type or function specific to one feature's domain, even to avoid a cross-feature import, and shared UI MUST be typed only against generic presentation shapes, never against a feature's domain model.
type: hard
scope: structure
evidence: unproven
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-FEAT-SHARED-02 — `shared/` MUST NOT host a component, type or function specific to one feature's domain, even to avoid a cross-feature import, and shared UI MUST be typed only against generic presentation shapes, never against a feature's domain model.
```

```rule
id: ARCH-WEB-APP-FEAT-DATA-01
statement: Code shared by several DataSources (provider error translation, client setup) MUST live in a top-level `data/` folder that only DataSources and the composition module import, and `shared/` MUST stay free of provider SDK imports.
type: hard
scope: structure
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-FEAT-DATA-01 — Code shared by several DataSources (provider error translation, client setup) MUST live in a top-level `data/` folder that only DataSources and the composition module import, and `shared/` MUST stay free of provider SDK imports.
```

Without a home for it, a helper such as the one that turns a Firestore failure into an `AppError` is copied into every feature's DataSource, and the copies drift. `shared/` cannot be the home, because it is imported by components and must stay SDK-free (`ARCH-WEB-APP-DEP-03`).

A `shared/` folder that collects whatever was inconvenient to import across features
becomes a second, unowned application. The fix for a cross-feature need is the route
composing the features (`ARCH-WEB-APP-FEAT-ROUTE-02`), not relocating one feature's
code into shared.

## Growth

```rule
id: ARCH-WEB-APP-FEAT-SUB-01
statement: A feature whose layer folders have become hard to scan, or whose screens have separate state, SHOULD be split into sub-features, each with the same shape one level deeper; the point at which that happens is the project's to declare.
type: soft
scope: structure
evidence: unproven
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-FEAT-SUB-01 — A feature whose layer folders have become hard to scan, or whose screens have separate state, SHOULD be split into sub-features, each with the same shape one level deeper; the point at which that happens is the project's to declare.
```

```
features/dashboard/
├── index.ts
└── features/
    ├── fault-resolution/          components/ hooks/ domain/ data/
    └── data-quality/              components/ hooks/ domain/ data/
```

A sub-feature is imported only through its parent's public surface.

## Moving an existing app into this layout

An app that grew without the framework usually has `lib/` (or `utils/`), a top-level `components/`, and
components or actions colocated in `app/`. `lib` is a banned name (`ARCH-WEB-APP-MOD-NAME-01`), and a
top-level `components/` mixes every feature's views. The move is a refactoring
(`ARCH-WEB-APP-MODULES`, "Splitting a module that has grown"): behaviour does not change while files move.

```rule
id: ARCH-WEB-APP-FEAT-MIGRATE-01
statement: Moving an app into the feature layout MUST start from a written map of every source file to its destination, MUST move one feature (or one shared concept) per step with every importer updated in the same step, MUST leave the type-check, lint, tests and `next build` passing after each step, and MUST NOT mix a move with a behaviour change or a new layer; `lib/` and a top-level `components/` MUST be gone at the end, with no re-export shim left behind.
type: hard
scope: structure
evidence: exercised
enforced_by: [planner, executor, reviewer]
violation_message: Violates ARCH-WEB-APP-FEAT-MIGRATE-01 — Map every file first; move one feature per step with all importers updated; keep type-check, lint, tests and build green after each step; never mix moves with behaviour changes or new layers; end with no `lib/`, no top-level `components/` and no shims.
```

The recipe:

1. **Safety net.** If the app has no tests, write them first for what will move: unit tests for the pure
   functions (they become `domain/`), and a smoke check that builds, starts the app and requests every
   route (a generated file's route returns its content type). Run the baseline: type-check, lint, tests,
   build.
2. **Map.** List every file in `lib/`, `components/` and every non-convention file in `app/`, and give each
   a destination: a feature's layer folder, `shared/` (only with two real consumers,
   `ARCH-WEB-APP-FEAT-SHARED-01`), `data/` (code several DataSources share), `composition/` (configuration,
   wiring) or `scripts/`. A file that holds several concepts (types, file reads and formatting in one
   module) is split by the map, each part to its layer (`ARCH-WEB-APP-MOD-COHESION-01`). Name features after
   what the user does (`question-bank`, `test-builder`, `test-paper`, `access`), not after the old files.
3. **Alias.** Keep one root alias (`@/*` → the project root or `src/`), so `@/features/...` and
   `@/shared/...` resolve with no new configuration. Do not add an alias per folder.
4. **Move, one feature per step, inner layers first** (domain, then data, then hooks and components, then
   the route), with `git mv` so history follows the file. Update every importer in the same step. Search for
   the old path as text as well as relying on the type-check: a script, a Dockerfile `COPY`, a
   `node scripts/x.mjs` that imports `lib/foo.ts` by path, or a test fixture path is not type-checked, and
   breaks only when it runs. A path read at run time (fonts, a snapshot directory) moves in the same step as
   the code that reads it, together with its configuration default.
5. **Verify and commit** after each step: type-check, lint, tests, `next build`, the smoke check.
6. **Then restructure**, in separate steps: put a DataSource interface in front of the file read, add the
   Repository with its visibility filter, turn a Context-held draft into a persisted store
   (`PLAT-WEB-STATE-PERSIST-01`), move route logic into handlers. Each is a behaviour-preserving step with
   its own tests, or a deliberate behaviour change in its own commit.
7. **Close.** Delete the empty `lib/` and `components/`, declare the architecture contract
   (`ARCH-WEB-APP-DEP-08`) and run it; check that every rule scanned files.

A feature that uses another feature's state (a question card with an "add to test" button) is composed by
the route: the card takes a slot, and the route passes the other feature's control into it
(`ARCH-WEB-APP-FEAT-ROUTE-02`). Moving the button's feature into the card's feature to avoid this is the
cross-feature import the move exists to remove.

```rule
id: ARCH-WEB-APP-FEAT-ALIAS-01
statement: An import that crosses a feature, or reaches `shared/`, `data/` or `composition/`, SHOULD use the root alias (`@/features/{feature}`, `@/shared/...`), and an import within one feature SHOULD be relative; deep relative paths that climb out of a feature (`../../`) SHOULD NOT be used.
type: soft
scope: structure
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-FEAT-ALIAS-01 — Cross-feature and shared imports use the root alias; imports within a feature are relative; no `../../` out of a feature.
```

An aliased import names the boundary it crosses, which is what the reviewer and the architecture check look
for; a relative import inside a feature keeps the feature movable as a unit.

## Naming and tests

```rule
id: ARCH-WEB-APP-FEAT-NAME-01
statement: Implementations MUST NOT use an `Impl` suffix, and a DataSource implementation MUST put the provider first, as in `FirestoreSnapshotDataSource`, not `SnapshotFirestoreDataSource`.
type: hard
scope: naming
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-FEAT-NAME-01 — Implementations MUST NOT use an `Impl` suffix, and a DataSource implementation MUST put the provider first, as in `FirestoreSnapshotDataSource`, not `SnapshotFirestoreDataSource`.
```


The doubles per layer: none for the domain, DataSource fakes for UseCases and
Repositories, a test provider with fakes for Hooks, plain props for presentational
components.

## Anti-patterns

The ban on `utils`, `helpers`, `common`, `misc` and `base` names is
`ARCH-WEB-APP-MOD-NAME-01`. The same applies to a feature folder: nothing named for a
technical grab-bag, and no `Manager`, `Helper` or `Service` object holding several
unrelated responsibilities.

## Violations

- A route file with a `fetch`, a calculation or a conditional on data
- Two features composed inside a hook or a component of one of them
- A feature `index.ts` that exports its hooks and DataSource
- `shared/` holding a type from one feature's domain
- A file moved to `shared/` with a single importer
- A feature importing another feature's `data/` folder
- Presentation types and domain types in one file
- `SnapshotFirestoreDataSource`, `FeedRepositoryImpl`
- `app/sign-in/SignInForm.tsx` or `app/sign-in/actions.ts` beside a page
- A `route.ts` that parses the body, checks access or renders
- `lib/`, a top-level `components/`, or a `lib/foo.ts` kept as a re-export of its new home
- A move and a behaviour change in one commit
- A script that imports a moved file by its old path, found only when the image build runs it
