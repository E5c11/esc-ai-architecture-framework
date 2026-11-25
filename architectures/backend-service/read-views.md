---
id: ARCH-BE-READ-VIEWS
type: rules
layer: architectures
platform: [backend]
architecture: backend-service
requires: [ARCH-BE, ARCH-BE-ENTITY]
related: [CORE-API-STABILITY, CORE-SSOT, PLAT-BE-JPA, PLAT-BE-AUTHZ]
tags: [sql-views, read-model, reporting, analytics, dashboard, database-contract, least-privilege, pii, postgres]
status: active
---

# SQL Views as a Read Contract

## When this applies

Something outside the service reads its database directly: a reporting dashboard, a BI tool,
an analyst. That is often the right call for read-only analytics. It saves building an
aggregate endpoint for every chart, and a database answers a well-indexed aggregate faster
than a service can. The risk is coupling: the reader starts depending on the service's
private tables, and an ordinary migration breaks it silently.

This document turns that direct read into a deliberate, versioned contract, the same way a
contracts package does for HTTP. It does not apply to the service's own queries.

## Shape

```
service database
├── public schema        private tables, owned by the service, change freely
└── <reader> schema      views only, owned by the service's migrations — the contract
                         ↑
                 reader login: SELECT on <reader> schema only
```

## Rules

```rule
id: ARCH-BE-VIEW-SCHEMA-01
statement: An external reader MUST read only views in a dedicated schema owned by the service; it MUST NOT be granted access to the service's base tables.
type: hard
scope: structure
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates ARCH-BE-VIEW-SCHEMA-01 — An external reader MUST read only views in a dedicated schema owned by the service; it MUST NOT be granted access to the service's base tables.
```

```rule
id: ARCH-BE-VIEW-OWNER-01
statement: Views in the reader schema MUST be created and changed only by the service's own migrations, and a migration MUST NOT use CASCADE on objects the views depend on unless it recreates the affected views in the same migration.
type: hard
scope: structure
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates ARCH-BE-VIEW-OWNER-01 — Views in the reader schema MUST be created and changed only by the service's own migrations, and a migration MUST NOT use CASCADE on objects the views depend on unless it recreates the affected views in the same migration.
```

This is what makes the contract enforceable. Postgres refuses to drop or retype a column that
a view uses. A change that would break the reader therefore fails at migration time, in the
service's repository, instead of later on someone's chart. `CASCADE` is the one way to defeat
that, so it is reserved for migrations that rebuild the views on purpose.

```rule
id: ARCH-BE-VIEW-COMPAT-01
statement: Changes to a view MUST be additive (new columns, new views); removing, renaming or changing the meaning of a column MUST be coordinated with the reader in the same change set or published as a new view.
type: hard
scope: behavior
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates ARCH-BE-VIEW-COMPAT-01 — Changes to a view MUST be additive (new columns, new views); removing, renaming or changing the meaning of a column MUST be coordinated with the reader in the same change set or published as a new view.
```

```rule
id: ARCH-BE-VIEW-PII-01
statement: Views MUST NOT expose personal identifiers (names, emails, phone numbers), free-text user content or secrets; rows reference people by opaque id only, and any need to identify a person MUST go through a permissioned API endpoint instead.
type: hard
scope: behavior
evidence: unproven
enforced_by: [reviewer, ci]
violation_message: Violates ARCH-BE-VIEW-PII-01 — Views MUST NOT expose personal identifiers (names, emails, phone numbers), free-text user content or secrets; rows reference people by opaque id only, and any need to identify a person MUST go through a permissioned API endpoint instead.
```

A read-only analytics login usually ends up shared with more people than the service's own
credentials are. Keeping identities out of the views means a viewer role can see every chart
without seeing who anyone is.

```rule
id: ARCH-BE-VIEW-SHAPE-01
statement: Views MUST expose clean facts, not business definitions: soft-deleted rows filtered (unless the view is about deletions), enum-like strings normalised, timestamps in UTC plus a local-day column where the reader reports by day, and client-supplied times clamped as in ARCH-BE-INGEST; definitions such as "active user" stay in the reader's metric registry until they are stable.
type: soft
scope: behavior
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates ARCH-BE-VIEW-SHAPE-01 — Views MUST expose clean facts, not business definitions: soft-deleted rows filtered (unless the view is about deletions), enum-like strings normalised, timestamps in UTC plus a local-day column where the reader reports by day, and client-supplied times clamped as in ARCH-BE-INGEST; definitions such as "active user" stay in the reader's metric registry until they are stable.
```

Clean-up done once in a view stops every chart from re-implementing it slightly differently.
Definitions are different: they change when the people reading the numbers change their minds.
That should not need a migration.

```rule
id: ARCH-BE-VIEW-PRUNE-01
statement: A view over a partitioned or very large table MUST keep the partition or index key filterable as a plain column, so a reader's time filter still prunes partitions and uses indexes.
type: hard
scope: performance
evidence: unproven
enforced_by: [reviewer]
violation_message: Violates ARCH-BE-VIEW-PRUNE-01 — A view over a partitioned or very large table MUST keep the partition or index key filterable as a plain column, so a reader's time filter still prunes partitions and uses indexes.
```

Filtering on `LEAST(occurred_at, received_at)` cannot prune a table partitioned by
`occurred_at`. Expose the raw key for filtering, and the corrected value as a separate column.

```rule
id: ARCH-BE-VIEW-LOGIN-01
statement: The reader MUST connect with a dedicated login holding SELECT on the reader schema only (with default privileges covering future views), read-only transactions by default, a statement timeout and a connection limit; the login MUST be created by a documented script or runbook with the password supplied at run time, never by a migration or committed file.
type: hard
scope: behavior
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates ARCH-BE-VIEW-LOGIN-01 — The reader MUST connect with a dedicated login holding SELECT on the reader schema only (with default privileges covering future views), read-only transactions by default, a statement timeout and a connection limit; the login MUST be created by a documented script or runbook with the password supplied at run time, never by a migration or committed file.
```

The timeout and the connection limit protect the service's own traffic on a small database
instance: a slow reader query or a leaking pool can't starve the service.

```rule
id: ARCH-BE-VIEW-TEST-01
statement: Every view MUST have a fixture test against a real database asserting its rows for known inputs, and an automated check MUST fail when any view exposes a column whose name suggests personal data or secrets.
type: hard
scope: testing
evidence: unproven
enforced_by: [executor, ci]
violation_message: Violates ARCH-BE-VIEW-TEST-01 — Every view MUST have a fixture test against a real database asserting its rows for known inputs, and an automated check MUST fail when any view exposes a column whose name suggests personal data or secrets.
```

## Plain or materialized

Start with plain views: on-demand queries are fine at low volume and with few readers. A view
can later become a materialized view with the same name and columns without the reader
noticing. Refreshing it is then a scheduled job (see `ARCH-BE-STARTUP-TASKS` for when a
startup task is enough).

## Violations

| Code smell | Rule |
|---|---|
| `GRANT SELECT ON ALL TABLES IN SCHEMA public TO reporting` | `ARCH-BE-VIEW-SCHEMA-01` |
| `ALTER TABLE ... DROP COLUMN ... CASCADE` with no view rebuild | `ARCH-BE-VIEW-OWNER-01` |
| A view with `email`, `first_name` or `message` | `ARCH-BE-VIEW-PII-01` |
| The same `lower(presentation_type)` in five dashboard queries | `ARCH-BE-VIEW-SHAPE-01` |
| `CREATE ROLE reporting PASSWORD '...'` in a Flyway migration | `ARCH-BE-VIEW-LOGIN-01` |
