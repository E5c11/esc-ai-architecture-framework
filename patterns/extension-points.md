---
id: PAT-EXTENSION-POINTS
type: pattern
layer: pattern
platform: [all]
architecture: [all]
requires: [CORE-COUPLING, CORE-DI]
related: [PLAT-MOB-KOIN, ARCH-PC-DI, CORE-API-STABILITY, CORE-TESTING]
tags: [open-closed, ocp, extension, registry, plugin, strategy, variants, polymorphism, multibinding]
status: active
---

# Extension Points (Open/Closed by Registry)

## Statement

When a set of variants is expected to grow (question types, content sources, player modes,
markers, retry handlers, payment providers), each variant implements one interface and is found
in a registry keyed by a stable id. Adding a variant adds one module and one registration; it
does not edit the code that uses variants.

## Rationale

A `when (type)` in one place is harmless. The same `when` copied into the renderer, the
validator, the keyboard picker, the practice rules and the view model means every new variant
edits every one of them, and the one that was missed fails at runtime for that variant only.
The cost of a new variant grows with the number of places that branch, and so does the review.
A registry turns "find every place" into "implement one interface": the compiler lists what is
missing, and the code that uses the variants never changes.

The opposite mistake is just as real: an interface, a registry and dependency-injection wiring
for a set that has two members and will never have a third. Closed sets are better served by a
sealed type and an exhaustive `when`, which the compiler checks for completeness. The rules
below say when each fits.

## Closed set or open set

| | Closed set | Open set |
|---|---|---|
| Growth | Fixed by the domain (yes/no, light/dark, the HTTP methods) | Expected to grow with the product (question types, lesson sources) |
| Who adds variants | Nobody, or one place | Independent tasks, often in parallel |
| Shape | Sealed type, exhaustive `when` in one place | Interface + registry keyed by id |
| Unknown at runtime | Impossible | Normal (newer server, older client) |

```rule
id: PAT-EXT-01
statement: A set of variants expected to grow MUST be modelled as one interface per kind of variant, with implementations found in a registry keyed by a stable string id, and code outside a variant MUST NOT branch on that id; a closed set SHOULD instead be a sealed type with an exhaustive `when` in one place.
type: hard
scope: structure
evidence: exercised
enforced_by: [planner, reviewer]
violation_message: Violates PAT-EXT-01 — Move the per-variant behaviour behind one interface and look it up by id in a registry; callers must not branch on the variant id.
```

Exercised: ampm-kmp's offline outbox finds a retry handler per `opType` in a map
(`ProcessOutboxUseCase`); four features registered their handlers in separate tasks without
touching the worker.

```rule
id: PAT-EXT-02
statement: Adding a variant MUST touch only the variant's own module, its one registration and, where ids are shared across repos, the shared id list; if adding a variant needs an edit anywhere else, the missing behaviour MUST be added to the interface instead of branching at the call site.
type: hard
scope: structure
evidence: exercised
enforced_by: [planner, reviewer]
violation_message: Violates PAT-EXT-02 — The new variant edits code outside its module; add the missing operation to the variant interface instead of branching where it is used.
```

Design the interface from what callers need, not from what the first variant has. For a
question type that is typically: read its stored data, render it, say how many inputs it takes
and which keyboard, apply its practice rules, mark an answer, summarise it for review and print.

```rule
id: PAT-EXT-03
statement: An id with no registration MUST resolve to a safe fallback (skip the item, or show an "update to see this" placeholder) and be reported to the crash or log channel, never throw or crash; data from a newer server MUST NOT break an older client.
type: hard
scope: error-handling
evidence: exercised
enforced_by: [executor, reviewer]
violation_message: Violates PAT-EXT-03 — Resolve an unregistered id to a safe fallback and report it instead of crashing.
```

```rule
id: PAT-EXT-04
statement: A test MUST assert that every id in the known id list has exactly one registration, and the registry MUST fail fast (at start-up or in that test) on two registrations for the same id, never let one silently replace the other.
type: hard
scope: testing
evidence: unproven
enforced_by: [executor, ci]
violation_message: Violates PAT-EXT-04 — Add a test that every known id is registered once, and fail on duplicate registrations.
```

A map built with `associateBy { it.id }` keeps the last of two duplicates without a word; check
the size against the list of registrations.

```rule
id: PAT-EXT-05
statement: Registrations in a dependency-injection container MUST be made under an explicit key or qualifier per variant and collected as a set or map, never as several unqualified bindings of the same (possibly generic) type, which containers that erase generics treat as one binding and silently replace.
type: hard
scope: di
evidence: exercised
enforced_by: [executor, reviewer]
violation_message: Violates PAT-EXT-05 — Register each variant under its own qualifier and collect them into a set or map; do not rely on unqualified bindings of one type.
```

Koin: `single<Handler>(named(DIQualifiers.X)) { … }` per variant, and the registry as
`single<Map<String, Handler>> { getAll<Handler>().associateBy { it.id } }` (`PLAT-MOB-KOIN`). The
unqualified form is the failure recorded in ampm-kmp (erased generic bindings swapped silently).

```rule
id: PAT-EXT-06
statement: Variant ids that cross a process boundary (stored, sent over the wire, shared with other repos) MUST be defined once in the shared contracts and MUST NOT be renamed; a variant is retired by keeping its id resolvable to the fallback, never by reusing the id for something else.
type: hard
scope: naming
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates PAT-EXT-06 — Define the variant id once in the shared contracts and never rename or reuse it.
```

## Across a system

The same variant usually has a face in several repos. Each repo keeps its own registry for its own
job, keyed by the same shared id:

| Repo | Registry entry for a question type does |
|---|---|
| Content tooling | Validates authored data for the type |
| Backend | Validates and stores the type's payload (a JSON payload tagged with the id needs no migration per type) |
| Mobile app | Renders, takes input, marks, reviews |
| Web portal | Previews and prints |

## Violations

| Code smell | Rule |
|---|---|
| `when (presentation)` in more than one file for the same set | `PAT-EXT-01` |
| A new variant's pull request edits the renderer, the validator and the view model | `PAT-EXT-02` |
| `else -> error("unknown type")` on data read from the server | `PAT-EXT-03` |
| `getAll<Handler>().associateBy { it.id }` with no duplicate check or test | `PAT-EXT-04` |
| Two `single<Handler> { … }` with no qualifier | `PAT-EXT-05` |
| A type id string typed in three repos | `PAT-EXT-06` |
| An interface and registry for a set that has one member and no plan for a second | `PAT-EXT-01` (closed set) |
