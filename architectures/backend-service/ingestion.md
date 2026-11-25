---
id: ARCH-BE-INGEST
type: rules
layer: architectures
platform: [backend]
architecture: backend-service
requires: [ARCH-BE, ARCH-BE-SERVICE]
related: [ARCH-BE-READ-VIEWS, CORE-SSOT]
tags: [ingestion, client-data, timestamps, clock-skew, clamping, normalisation, idempotency, analytics-events, sessions]
status: active
---

# Client-Supplied Data

## When this applies

A service stores values the client measured or chose, not values it derived itself: when an
event happened, when a session started, which question type was shown. Typical cases are
analytics events, activity and session uploads, and offline queues that sync later. The
client is not malicious, but its clock is wrong, its build is old, and its strings were
typed by several people over several releases. Without rules, every report built on the
data has to correct for that separately.

## Rules

```rule
id: ARCH-BE-INGEST-TIME-01
statement: A client-supplied timestamp MUST be treated as a claim: when it is later than the server receive time plus a named tolerance constant, the service MUST store the receive time instead and keep the original value (in the row's JSON payload or the logs).
type: hard
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates ARCH-BE-INGEST-TIME-01 — A client-supplied timestamp MUST be treated as a claim: when it is later than the server receive time plus a named tolerance constant, the service MUST store the receive time instead and keep the original value (in the row's JSON payload or the logs).
```

A future timestamp corrupts every "today" count, puts rows in the wrong partition and can
never be fixed after the fact without the original. Past timestamps are normal (offline
queues) and are stored as sent.

```rule
id: ARCH-BE-INGEST-TIME-02
statement: An event-like table that stores a client time MUST also store the server receive time.
type: hard
scope: structure
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates ARCH-BE-INGEST-TIME-02 — An event-like table that stores a client time MUST also store the server receive time.
```

The pair lets a reader measure sync lag, detect clock problems, and clamp old rows on read.

```rule
id: ARCH-BE-INGEST-IDEMP-01
statement: Any correction applied on write MUST be deterministic for a given idempotency key, so that a retried submission resolves to the same stored row and never creates a duplicate.
type: hard
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates ARCH-BE-INGEST-IDEMP-01 — Any correction applied on write MUST be deterministic for a given idempotency key, so that a retried submission resolves to the same stored row and never creates a duplicate.
```

The trap: clamping `occurred_at` to "now" makes a retry minutes later produce a different
`occurred_at`. If `occurred_at` is part of the unique key (as it must be on a table
partitioned by it), the retry becomes a second row. Look the id up first, or derive the
correction from something that does not change between retries.

```rule
id: ARCH-BE-INGEST-ENUM-01
statement: Enum-like strings from clients MUST be stored in one canonical form (case, spelling), normalised on write; a typed field with a closed set of values MUST reject unknown values with the project's validation error.
type: soft
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates ARCH-BE-INGEST-ENUM-01 — Enum-like strings from clients MUST be stored in one canonical form (case, spelling), normalised on write; a typed field with a closed set of values MUST reject unknown values with the project's validation error.
```

```rule
id: ARCH-BE-INGEST-HIST-01
statement: A new correction or normalisation rule MUST NOT rewrite existing rows in place unless a migration does so deliberately; read models (see ARCH-BE-READ-VIEWS) MUST apply the same rule on read so old and new rows agree.
type: soft
scope: behavior
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates ARCH-BE-INGEST-HIST-01 — A new correction or normalisation rule MUST NOT rewrite existing rows in place unless a migration does so deliberately; read models (see ARCH-BE-READ-VIEWS) MUST apply the same rule on read so old and new rows agree.
```

## Violations

| Code smell | Rule |
|---|---|
| `occurredAt = request.occurredAt` with no comparison to the receive time | `ARCH-BE-INGEST-TIME-01` |
| An events table with only `occurred_at` | `ARCH-BE-INGEST-TIME-02` |
| `occurredAt = minOf(request.occurredAt, now)` in a table keyed on `(id, occurred_at)` | `ARCH-BE-INGEST-IDEMP-01` |
| `MULTIPLE_CHOICE` and `multiple_choice` both in the same column | `ARCH-BE-INGEST-ENUM-01` |
