---
id: ARCH-BE-STARTUP-TASKS
type: rules
layer: architectures
platform: [backend]
architecture: backend-service
requires: [ARCH-BE, ARCH-BE-SERVICE]
related: [PLAT-BE-SPRING, ARCH-BE-READ-VIEWS, PLAT-BE-AUTHZ]
tags: [startup, application-runner, maintenance, idempotent, advisory-lock, partitions, bootstrap, scheduler]
status: active
---

# Startup Maintenance Tasks

## When this applies

A service needs small, recurring upkeep: keep a rolling window of table partitions ahead of
time, ensure a seed row exists, grant a first administrator. It either has no scheduler or
one is not worth adding for this. On a platform that restarts instances on every deploy and
periodically (Cloud Run, Kubernetes), running the upkeep at startup is often enough.

It does **not** apply to:
- **Schema changes.** Those are migrations.
- **Heavy data work** (backfills, re-computations). Those are migrations or one-off jobs.
- **Work that must happen at a specific time**, regardless of deploys. That needs a scheduler.

## Choosing startup over a scheduler

Use a startup task only when the work keeps a *window* ahead (partitions for the next N
months), or is a one-time precondition (a bootstrap). The window has to be comfortably larger
than the longest gap between restarts. Write that assumption into the task's documentation,
because a service that stops being redeployed loses its upkeep without anyone noticing.

## Rules

```rule
id: ARCH-BE-STARTUP-IDEMP-01
statement: A startup task MUST be idempotent: running it any number of times, on any number of instances, MUST leave the same end state as running it once.
type: hard
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates ARCH-BE-STARTUP-IDEMP-01 — A startup task MUST be idempotent: running it any number of times, on any number of instances, MUST leave the same end state as running it once.
```

Use `CREATE ... IF NOT EXISTS`, `INSERT ... ON CONFLICT DO NOTHING`, or check-then-act under
the lock below.

```rule
id: ARCH-BE-STARTUP-LOCK-01
statement: A startup task that writes shared state MUST take a database lock (a transaction-scoped advisory lock with a fixed, documented key) so instances starting together do not race, and an instance that cannot get the lock MUST skip the task rather than wait.
type: hard
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates ARCH-BE-STARTUP-LOCK-01 — A startup task that writes shared state MUST take a database lock (a transaction-scoped advisory lock with a fixed, documented key) so instances starting together do not race, and an instance that cannot get the lock MUST skip the task rather than wait.
```

```kotlin
// ✅ One instance does the work; the others carry on starting
val locked = jdbc.queryForObject("SELECT pg_try_advisory_xact_lock(?)", Boolean::class.java, PARTITION_LOCK_KEY)
if (locked != true) return
```

```rule
id: ARCH-BE-STARTUP-FAIL-01
statement: A maintenance startup task MUST NOT fail application startup; it MUST catch and log its own errors at ERROR level. Only a task that is a precondition for serving requests correctly may fail startup, and it MUST be documented as such.
type: hard
scope: error-handling
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates ARCH-BE-STARTUP-FAIL-01 — A maintenance startup task MUST NOT fail application startup; it MUST catch and log its own errors at ERROR level. Only a task that is a precondition for serving requests correctly may fail startup, and it MUST be documented as such.
```

Partitions a year ahead are not a reason to refuse traffic today. A crash loop caused by
upkeep turns a slow-burning problem into an outage.

```rule
id: ARCH-BE-STARTUP-BOUND-01
statement: A startup task MUST do a small, bounded amount of work (seconds, not minutes); anything that scales with data volume MUST be a migration or a one-off job instead.
type: hard
scope: performance
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates ARCH-BE-STARTUP-BOUND-01 — A startup task MUST do a small, bounded amount of work (seconds, not minutes); anything that scales with data volume MUST be a migration or a one-off job instead.
```

```rule
id: ARCH-BE-STARTUP-OBS-01
statement: A startup task MUST log its outcome as a structured record (what it did, what it skipped, why) and MUST log a WARN when it detects drift it cannot fix itself, such as rows already in a default partition.
type: soft
scope: behavior
evidence: unproven
enforced_by: [reviewer]
violation_message: Violates ARCH-BE-STARTUP-OBS-01 — A startup task MUST log its outcome as a structured record (what it did, what it skipped, why) and MUST log a WARN when it detects drift it cannot fix itself, such as rows already in a default partition.
```

Time-dependent logic (which months to create) uses the injected `TimeProvider`
(`ARCH-BE-TIME-01`), so the window is testable across a year boundary.

## Violations

| Code smell | Rule |
|---|---|
| `CREATE TABLE analytics_events_2027_09 PARTITION OF ...` with no `IF NOT EXISTS` | `ARCH-BE-STARTUP-IDEMP-01` |
| Two instances racing to create the same partition | `ARCH-BE-STARTUP-LOCK-01` |
| A runner exception that stops the application context | `ARCH-BE-STARTUP-FAIL-01` |
| A backfill over millions of rows in an `ApplicationRunner` | `ARCH-BE-STARTUP-BOUND-01` |
