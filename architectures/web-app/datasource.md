---
id: ARCH-WEB-APP-DATASOURCE
type: guide
layer: architectures
platform: [web]
architecture: [web-app]
requires: [ARCH-WEB-APP, ARCH-WEB-APP-ERR-CLASSES, PAT-DATA-ACCESS, PAT-OUTCOME, PAT-OBSERVER, CORE-NAMING]
related: [ARCH-WEB-APP-REPOSITORY, ARCH-WEB-APP-DOMAIN, ARCH-PC-DATASOURCE, PLAT-WEB-HTTP, PLAT-WEB-FORMS, PLAT-WEB-NEXT-DATA]
tags: [datasource, provider, mapping, parsing, outcome, subscription, firestore, rest, postgres, fake, snapshot, build-time, contract]
status: active
---

# DataSource Layer

## Responsibility

Abstract exactly one data provider. Translate provider-specific documents and
payloads into domain values. Translate provider-specific failures into the typed
error union.

That is all. No business logic. No coordination of several providers.

This restates `ARCH-PC-DATASOURCE` for a web app. It is the one layer whose code
differs between the two runtimes (`ARCH-WEB-APP`), so the rules below say where
they differ and otherwise hold for both.

## Structure

Every DataSource is an interface plus an implementation. The interface is what
every other layer imports (`ARCH-WEB-APP-DEP-02`, `ARCH-WEB-APP-DEP-04`); the
implementation is imported only by the composition module
(`ARCH-WEB-APP-DEP-06`).

```
features/{feature}/data/
├── {Entity}DataSource.ts              Interface, written in domain types imported from `domain/`
├── Firestore{Entity}DataSource.ts     Implementation over the Firestore SDK
├── Http{Entity}DataSource.ts          Implementation over the HTTP executor
├── Callable{Action}DataSource.ts      Implementation over a callable function
├── {entity}.mapper.ts                 Provider payload → domain value (parsing included)
├── Fake{Entity}DataSource.ts          In-memory implementation, for tests and previews
└── {Entity}DataSource.contract.ts     Shared contract tests run against real and fake
```

```rule
id: ARCH-WEB-APP-DS-INTERFACE-01
statement: Every DataSource MUST define an interface, and every consumer MUST depend on the interface, never on an implementation; the same applies to a Repository.
type: hard
scope: structure
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-DS-INTERFACE-01 — Every DataSource MUST define an interface, and every consumer MUST depend on the interface, never on an implementation; the same applies to a Repository.
```

```rule
id: ARCH-WEB-APP-DS-ONE-01
statement: A DataSource MUST wrap exactly one provider; two providers MUST be two DataSources, coordinated above them.
type: hard
scope: structure
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-DS-ONE-01 — A DataSource MUST wrap exactly one provider; two providers MUST be two DataSources, coordinated above them.
```

```rule
id: ARCH-WEB-APP-DS-RESPONSIBILITY-01
statement: A DataSource MUST contain only query construction, payload parsing, type mapping and error translation.
type: hard
scope: error-handling
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-DS-RESPONSIBILITY-01 — A DataSource MUST contain only query construction, payload parsing, type mapping and error translation.
```

Business decisions (which records count, how a figure is derived) belong in a
UseCase or in the domain.

## Return types

An asynchronous result is an `Outcome` (`PAT-OUTCOME`); data that changes while a
consumer is looking at it is a subscription (`PAT-OBSERVER`).

```typescript
type Unsubscribe = () => void;

interface SnapshotDataSource {
  // One-shot: a Promise of an Outcome. Never rejects for an expected failure.
  getSnapshot(id: string): Promise<Outcome<Snapshot | null>>;

  // Live: delivers an Outcome per emission; returns the way to stop.
  subscribeSnapshots(
    region: RegionId,
    onChange: (outcome: Outcome<readonly Snapshot[]>) => void,
  ): Unsubscribe;
}
```

```rule
id: ARCH-WEB-APP-DS-RETURN-01
statement: A one-shot DataSource operation MUST return `Promise<Outcome<T>>` and MUST NOT reject for an expected failure.
type: hard
scope: return-type
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-DS-RETURN-01 — A one-shot DataSource operation MUST return `Promise<Outcome<T>>` and MUST NOT reject for an expected failure.
```

```rule
id: ARCH-WEB-APP-DS-RETURN-02
statement: Data the provider pushes changes for MUST be exposed as a subscription that delivers an `Outcome` on every emission, including errors, and returns an unsubscribe function.
type: hard
scope: return-type
evidence: unproven
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-DS-RETURN-02 — Data the provider pushes changes for MUST be exposed as a subscription that delivers an `Outcome` on every emission, including errors, and returns an unsubscribe function.
```

```rule
id: ARCH-WEB-APP-DS-RETURN-03
statement: A DataSource MUST NOT turn a one-shot provider call into a subscription (for example by polling) or hide a subscription behind a one-shot call.
type: hard
scope: return-type
evidence: unproven
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-DS-RETURN-03 — A DataSource MUST NOT turn a one-shot provider call into a subscription (for example by polling) or hide a subscription behind a one-shot call.
```

Respect the provider's own contract. If the provider pushes (Firestore
`onSnapshot`), the DataSource subscribes; if it answers once (`getDoc`, `fetch`),
the DataSource is one-shot. Never collapse or inflate it. If the app needs
polling, that is a decision made above the DataSource.

```rule
id: ARCH-WEB-APP-DS-SUBSCRIBE-01
statement: A subscription MUST start only when `subscribe…` is called, MUST be one provider listener per call, and MUST be fully released by the returned unsubscribe function.
type: hard
scope: behavior
evidence: unproven
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-DS-SUBSCRIBE-01 — A subscription MUST start only when `subscribe…` is called, MUST be one provider listener per call, and MUST be fully released by the returned unsubscribe function.
```

A DataSource that opens a listener when it is constructed, or shares one listener
between callers without reference counting, leaks listeners the moment two
components mount. The hook that calls `subscribe…` returns the unsubscribe from
its effect (`PLAT-WEB-TS-CLEANUP-01`).

```rule
id: ARCH-WEB-APP-DS-PAGE-01
statement: A list read over a collection that grows MUST be paginated with a limit, a unique order (the document id as the tie-break) and a cursor (`startAfter`), and MUST NOT use `offset`.
type: hard
scope: performance
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-DS-PAGE-01 — A list read over a collection that grows MUST be paginated with a limit, a unique order (the document id as the tie-break) and a cursor (`startAfter`), and MUST NOT use `offset`.
```

Standard practice for any list a person browses. A collection that is a fixed set may be read whole.

```rule
id: ARCH-WEB-APP-DS-AGG-01
statement: Totals and breakdowns over a growing collection MUST NOT be computed by reading every document in the client; they MUST come from a server-side aggregate or a precomputed document.
type: hard
scope: performance
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-DS-AGG-01 — Totals and breakdowns over a growing collection MUST NOT be computed by reading every document in the client; they MUST come from a server-side aggregate or a precomputed document.
```

Pagination answers "the next page"; it does not answer "the rate across everything", which would need every page. How large a collection may get before this applies is a decision for the project, recorded as a project-local rule (for example a read budget), not a number in this framework.


## Parsing and mapping

Everything a provider returns is untrusted shape. A Firestore `data()` is
`DocumentData`, a `fetch` body is `unknown`, a callable's result is whatever the
function sent.

```rule
id: ARCH-WEB-APP-DS-PARSE-01
statement: A DataSource MUST parse every provider payload with a schema parser into a domain value, treating the payload as `unknown` until it has.
type: hard
scope: behavior
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-DS-PARSE-01 — A DataSource MUST parse every provider payload with a schema parser into a domain value, treating the payload as `unknown` until it has.
```

```typescript
// ❌ Wrong — the cast promises a shape nobody checked
const items = snap.docs.map(d => ({ id: d.id, ...d.data() } as FeedDoc));

// ✅ Correct — the payload is unknown until the schema accepts it
const parsed = feedSchema.safeParse({ id: d.id, ...d.data() });
if (!parsed.success) return malformed('feeds', d.id, parsed.error); // logged; names the record
```

This differs deliberately from the `web-spa` Firebase guide, whose casting
example is an SPA convention. A schema parser (`zod`, the framework's choice for
forms in `PLAT-WEB-FORMS`) turns provider drift into a typed error instead of a
wrong number on a chart.

```rule
id: ARCH-WEB-APP-DS-MALFORMED-01
statement: A payload that fails parsing MUST become an explicit error outcome that names the record, and MUST NOT be silently dropped, defaulted or counted as zero.
type: hard
scope: error-handling
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-DS-MALFORMED-01 — A payload that fails parsing MUST become an explicit error outcome that names the record, and MUST NOT be silently dropped, defaulted or counted as zero.
```

A collection read where one record is malformed returns the error; it does not
return the other records as though the read had succeeded. If a feature can
tolerate partial data, the DataSource returns the valid records together with the
rejected ones in its result type, so the caller decides and the loss is visible.

```rule
id: ARCH-WEB-APP-DS-MAPPING-01
statement: DataSource methods MUST return domain values and MUST NOT return documents, snapshots, DTOs, driver rows, `Response` objects or any other provider type.
type: hard
scope: return-type
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-DS-MAPPING-01 — DataSource methods MUST return domain values and MUST NOT return documents, snapshots, DTOs, driver rows, `Response` objects or any other provider type.
```

```rule
id: ARCH-WEB-APP-DS-MAPPING-02
statement: Mapping and parsing functions MUST live beside the DataSource that owns them, as private functions in its file or a mapper file in the same folder, and MUST NOT be inlined in a business method.
type: hard
scope: behavior
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-DS-MAPPING-02 — Mapping and parsing functions MUST live beside the DataSource that owns them, as private functions in its file or a mapper file in the same folder, and MUST NOT be inlined in a business method.
```

```rule
id: ARCH-WEB-APP-DS-EMPTY-01
statement: "Not found" for a single-record lookup and "no rows" for a list MUST be successful outcomes (`null` and an empty array), and `notFound` MUST be reserved for an operation on a specific identity that must exist.
type: hard
scope: return-type
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-DS-EMPTY-01 — "Not found" for a single-record lookup and "no rows" for a list MUST be successful outcomes (`null` and an empty array), and `notFound` MUST be reserved for an operation on a specific identity that must exist.
```

Whether an absent record is a failure is the caller's decision: a fresh account
before its first sync is not an error. Reading a snapshot that should exist and
does not is. An update or delete of a missing record is `notFound`.

## Schema change

```rule
id: ARCH-WEB-APP-DS-SCHEMA-01
statement: A change to a stored document's shape MUST ship with one of: an idempotent backfill with a dry run, a versioned reader that maps the old shape explicitly and whose exclusions are counted and shown, or a recorded decision to discard; a reader that silently defaults a missing field is none of these.
type: hard
scope: behavior
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-DS-SCHEMA-01 — A change to a stored document's shape MUST ship with one of: an idempotent backfill with a dry run, a versioned reader that maps the old shape explicitly and whose exclusions are counted and shown, or a recorded decision to discard; a reader that silently defaults a missing field is none of these.
```

This is the Firestore stand-in for a migration file, since a schemaless store has no tool to force one. Documents SHOULD carry a `schemaVersion`. When old documents cannot be reconstructed, use the versioned reader and show how many were excluded.

## Build-time snapshot

Some content changes on the publisher's schedule, not the user's: a question bank, a catalogue, a set of
rules. A `server`-runtime app can take a copy of it from the API while it is built and read that copy
from disk, so a page never waits on the API and the deployed build always shows one consistent version.
The copy is a provider like any other, and the module that reads it is a DataSource.

```
scripts/snapshot-content.ts                       Build step: fetch from the API, parse, write the files and meta.json
snapshot/                                         The files (not under public/, features/ or the top-level data/ code folder)
├── questions.json
└── meta.json                                     { source, contractVersion, takenAt }
features/{feature}/data/
├── snapshot.schema.ts                            Schemas for each file, written against the API contract's types
├── Snapshot{Entity}DataSource.ts                 Reads, parses and caches the files; server-only
└── Fake{Entity}DataSource.ts
```

```rule
id: ARCH-WEB-APP-DS-SNAPSHOT-01
statement: A snapshot of API content taken at build time MUST be read only through a server-only `Snapshot{Entity}DataSource` that receives its directory from configuration and is the only module that knows the file layout; the files MUST NOT live under `public/` or a source folder, and no page, Route Handler or script outside the build step MAY read them directly.
type: hard
scope: structure
evidence: exercised
enforced_by: [planner, reviewer]
violation_message: Violates ARCH-WEB-APP-DS-SNAPSHOT-01 — Read a build-time snapshot only through a server-only `Snapshot{Entity}DataSource` that gets its directory from configuration and alone knows the file layout; keep the files out of `public/` and source folders; nothing else reads them.
```

A file under `public/` is served to anyone as it is, around every filter the app applies
(`ARCH-WEB-APP-REP-VISIBLE-01`). The directory comes from `loadConfig` (`ARCH-WEB-APP-COMPOSE-CONFIG-01`),
which is also how a test or a fixture run points the app at another snapshot. The DataSource reads and
parses each file once and keeps the parsed promise for the life of the server graph; a failed read is not
kept, so the next request tries again. It returns domain values through `Promise<Outcome<T>>` like any
DataSource (`ARCH-WEB-APP-DS-RETURN-01`), and a missing optional file (one older snapshots do not have) is
an empty list only where the schema says the file is optional.

```rule
id: ARCH-WEB-APP-DS-SNAPSHOT-02
statement: A snapshot MUST be refreshed only by a build step that runs before `next build` and writes the files with a `meta.json` naming the source, the contract version and the time taken; while an environment is configured to read the snapshot, the app MUST NOT fetch the same content from the API at run time, as a fallback or otherwise (an environment configured to read live uses the live DataSource only, `ARCH-WEB-APP-DS-SOURCE-01`).
type: hard
scope: behavior
evidence: exercised
enforced_by: [planner, reviewer]
violation_message: Violates ARCH-WEB-APP-DS-SNAPSHOT-02 — Refresh a snapshot only in a build step before `next build`, writing a `meta.json` with source, contract version and time; never fetch the same content from the API at run time.
```

One build, one version of the content: a page that falls back to the live API shows a mix of two versions
and makes the build depend on the API at run time, which the snapshot exists to avoid. To publish new
content, rebuild and redeploy. The build step lives in `scripts/`, may import the feature's
`snapshot.schema.ts` (and nothing from `components/` or `hooks/`), and imports it by a relative path or a
package name, since a script run by Node does not resolve the `@/` alias. Run under Node's own type
stripping (22.18 and later), a relative import needs its `.ts` extension (`allowImportingTsExtensions` in
`tsconfig.json`) and the imported modules must avoid TypeScript-only runtime syntax such as `enum`. The page that shows "content as
of" reads `takenAt` through the same DataSource. Under Cache Components the read is cached for the life
of the build (`PLAT-WEB-NEXT-DATA-BUILD-01`).

### Snapshot or live, per environment

The same content can come from a build-time snapshot in one environment and from the live API in another:
a dev portal that should show content the moment it is published, a prod portal that should show one
reviewed version per deploy. Both are DataSources behind the same interface, and configuration picks one
per environment; nothing switches at run time.

```rule
id: ARCH-WEB-APP-DS-SOURCE-01
statement: When an environment may read content either from a build-time snapshot or live from the API, both MUST be DataSources implementing the same interface and passing the same contract test, the composition root MUST pick exactly one per environment from validated configuration (failing at startup on an unknown or incomplete setting), the Repository and its visibility predicate MUST be the same for both, and the app MUST NEVER fall back from one to the other at run time.
type: hard
scope: structure
evidence: exercised
enforced_by: [planner, reviewer]
violation_message: Violates ARCH-WEB-APP-DS-SOURCE-01 — Make snapshot and live reads two DataSources behind one interface and one contract test, pick one per environment in the composition root from validated config, keep one Repository and visibility predicate, and never fall back between them.
```

```rule
id: ARCH-WEB-APP-DS-LIVE-01
statement: A live DataSource for publisher-paced content MUST read through `use cache` with an explicit `cacheLife` chosen for how fast that content changes (and a `cacheTag` when the app offers a manual refresh), MUST read only the slice a page needs (for example one subject, paginated through to the end, rather than the whole catalogue per request), MUST validate every response with the same schemas as the snapshot, and MUST surface an API failure as a typed error, never as an empty list.
type: hard
scope: behavior
evidence: exercised
enforced_by: [executor, reviewer]
violation_message: Violates ARCH-WEB-APP-DS-LIVE-01 — Read live publisher-paced content through `use cache` with an explicit `cacheLife` (and a tag for manual refresh), fetch only the slice a page needs, validate responses with the snapshot's schemas, and surface failures as typed errors, not empty lists.
```

An empty list on failure is the dangerous case: a bank that silently shows "0 questions" during an API
outage looks like data. The cache lifetime is a product decision (how stale may dev be?), recorded in the
project profile. Server-only reads with `use cache` follow `PLAT-WEB-NEXT-DATA-USECACHE-01`: the subject
or page is an argument, never read from cookies inside the cached scope.

What the first live source (ampm-teacher, Next 16.3.4) needed beyond the two rules:

- **Counts are not a slice.** A picker that shows a count per subject reads each subject with a page size
  of one and takes the total from the page metadata; it never reads the records to count them. The count
  is then the raw total (hidden records included), so label it as such or count after the visibility
  predicate on the subject the page does read.
- **Small reference entities may be read whole.** An entity the API cannot filter by the slice key
  (curriculum nodes, prescribed texts) is read whole, paginated, cached with the same profile. Record which
  entities this applies to in the project profile.
- **One DataSource, per-entity readers.** When the Repository needs several entities together, build one
  DataSource from per-entity reader functions (each validated, paginated, typed errors) rather than one
  DataSource per entity.
- **Errors cross `use cache` as copies.** An error thrown inside a cached function reaches the caller as a
  plain copy, so `instanceof` on the typed error class fails. Carry the error kind in a field that survives
  serialisation (`name`, `code` or a prefixed message) and map on that, not on the class.
- **Cached functions take data, not functions.** A cached function's arguments must be serialisable, so it
  cannot take an injected `fetch`. Pass the base address as a string, use the global `fetch`, and stub it in
  tests (`vi.stubGlobal`). `use cache` is inert under vitest: prove cache hits and that failures are not
  cached against the running dev server.
- **`cacheLife` needs `expire > revalidate`.** "Cached up to five minutes" is `revalidate: 300, expire: 301`.
- **Cache Components is app-wide.** `use cache` needs `cacheComponents: true` in the shared `next.config`,
  so the snapshot environment's rendering changes too (partial prerendering, per-request reads, a
  `loading.tsx`). Check every route in both environments for the "uncached data during prerendering"
  message and give each uncached read a Suspense boundary.

```rule
id: ARCH-WEB-APP-DS-SNAPSHOT-03
statement: A snapshot MUST be typed against the API contract and validated with the same schemas three times: by the build step before it writes, by a check that runs in the build before `next build` and fails it on any mismatch, and by the DataSource when it loads; a record that fails MUST be reported by file and id, never dropped or cast.
type: hard
scope: behavior
evidence: exercised
enforced_by: [executor, reviewer, ci]
violation_message: Violates ARCH-WEB-APP-DS-SNAPSHOT-03 — Type the snapshot against the API contract and validate it with the same schemas when writing, in a build check that fails the build, and on load; report a failing record by file and id.
```

"Typed against the contract" means the schema's output type is checked against the contract's published
TypeScript types where the contract ships them (`satisfies z.ZodType<ContractQuestion>`, or a type-level
equality test), and otherwise the schema module names the contract version it mirrors and `meta.json`
records the version the API reported. A field the app does not use is left out of the schema, not typed
as `unknown`. The schema accepts what the contract allows, including records the app must not show
(deleted, unpublished, flagged); hiding them is the Repository's job, not the parser's
(`ARCH-WEB-APP-REP-VISIBLE-01`). Validating only on load turns a contract change into an error on the first
request after deploy; validating in the build turns it into a failed build that nobody deploys. The build
check is the same parser over the files, run as a script or a test in the image build and in CI
(`ARCH-WEB-APP-DS-MALFORMED-01` applies to every record).

## Error handling

Provider failures (a rejected `fetch`, a Firestore `FirebaseError`, a callable's
`FunctionsError`, a driver error) are an implementation detail of the provider. They
do not cross the DataSource boundary. The translation rule, the error union and
the unknown-failure rule are owned by `ARCH-WEB-APP-ERR-CLASSES`
(`ARCH-WEB-APP-ERR-TYPE-01`, `ARCH-WEB-APP-ERR-MAP-01`, `ARCH-WEB-APP-ERR-UNKNOWN-01`,
`ARCH-WEB-APP-ERR-CANCEL-01`); this layer is where they are applied. It adds:

Translate in one function per provider, not at every call site:

```typescript
function toAppError(e: unknown): AppError {
  // An abort never reaches here: the caller rethrows it first (ARCH-WEB-APP-ERR-CANCEL-01).
  if (isAppError(e)) return e;                              // pass through unchanged
  if (e instanceof FirebaseError) {                         // from 'firebase/app'; carries `code`
    if (e.code === 'permission-denied') return { type: 'forbidden' };
    if (e.code === 'unauthenticated')   return { type: 'unauthorized' };
    if (e.code === 'unavailable')       return { type: 'offline' };
  }
  logUnexpected(e);                                         // full cause, once
  return { type: 'unexpected', message: 'Something went wrong.' };
}
```

Test the translation against the provider's emulator, not only a fake: the Firebase SDK throws `FirebaseError` (not the `FirestoreError` class its own types suggest), so an `instanceof FirestoreError` check compiles, passes against a fake, and never matches a real failure.

Catch order, most specific first: an abort (rethrown unchanged, before any general
`catch`), an already-mapped `AppError`, a known provider error, then everything else.

## Runtime variants

### `server` runtime

The DataSource runs in a Server Action or Route Handler (or a module they call),
on a held server.

The environment-variable rule itself is `PLAT-WEB-NEXT-ENV-01`; this rule is the
architectural statement that the whole module, not only its variables, stays on
the server. Connection pooling on a scale-to-zero host is
`PLAT-WEB-NEXT-APP-DEPLOY-POOL-01`.

### `static-export` runtime

The DataSource runs in the browser. It has no secrets (`ARCH-WEB-APP-RUNTIME-02`);
the provider's access rules decide what it may read and write.

(`ARCH-WEB-APP-DS-RULES-01` now lives in `QG-WEB-TESTING`.)

When the browser is the caller, the rules are the only access control. A
DataSource whose reads and writes have no rules test has no verified security
boundary, and a rules change can silently open or close it. Include a case for
each role the app has and for a signed-out caller.

## Testing

(`ARCH-WEB-APP-DS-TEST-01` now lives in `QG-WEB-TESTING`.)

Layers above a DataSource are tested against its fake (`ARCH-WEB-APP-DEP-02`
means they cannot import anything else). The shared contract tests are what keep
the fake honest; without them the fake drifts and every test above it proves
nothing. The real implementation runs the contract against the provider's emulator
or, for HTTP, against a network-level mock (`QG-WEB-TESTING-MSW-01`), never a
mocked SDK.

## Naming

```rule
id: ARCH-WEB-APP-DS-NAMING-01
statement: A DataSource interface is named `{Entity}DataSource`, and an implementation puts the provider first (`Firestore{Entity}DataSource`).
type: hard
scope: naming
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-DS-NAMING-01 — A DataSource interface is named `{Entity}DataSource`, and an implementation puts the provider first (`Firestore{Entity}DataSource`).
```

## Construction scope

A provider client (the Firestore instance, the HTTP executor) is created once, in
the composition module, and handed to each DataSource. A DataSource is cheap and
holds no state beyond that client and any open subscriptions, so it is built once
per composition, not once per component render.

## Violations

- Business logic (which records count, a derived figure) inside a DataSource
- A document, snapshot, DTO or `Response` returned from a DataSource method
- A type assertion on a provider payload instead of parsing it
- A malformed record silently skipped, defaulted, or counted as zero
- A rejected promise or thrown error for an expected failure
- An `AppError` re-wrapped as another `AppError`
- A listener opened in a constructor, or left running after unsubscribe
- A one-shot call wrapped in a polling loop to look like a subscription
- An unbounded subscription on a collection that grows
- A `server` DataSource importable from a Client Component
- A `static-export` DataSource with no access-rules test
- A DataSource with no fake, or a fake that does not pass the contract tests
- A page that reads `snapshot/*.json` itself, or a snapshot copied into `public/`
- A snapshot file read with `JSON.parse(...) as Question[]`
- A snapshot that is only validated when the first request loads it
- A live API call used when the snapshot lacks a record
