---
id: ARCH-WEB-APP-ANALYTICS
type: rules
layer: architectures
platform: [web]
architecture: [web-app]
runtime: [server]
requires: [ARCH-WEB-APP, ARCH-WEB-APP-DATASOURCE, ARCH-WEB-APP-COMPOSITION, ARCH-BE-READ-VIEWS]
related: [ARCH-WEB-APP-USECASE, ARCH-WEB-APP-DOMAIN, PLAT-WEB-URL-STATE, PLAT-WEB-STAFF-SESSION, PLAT-WEB-DS-THEME, QG-WEB-TESTING]
tags: [analytics, dashboard, metrics, metric-registry, reporting, sql, postgres, time-windows, timezone, availability, kpi, charts]
status: active
---

# Analytics Dashboards

## When this applies

A `server`-runtime web app shows numbers computed from a service's data: counts, rates,
distributions and trends over time, sliced by filters. It typically reads the service's
database directly through a read contract (`ARCH-BE-READ-VIEWS`) rather than through REST.

Three things go wrong in dashboards that grow screen by screen, and this document prevents
each one:

- The same metric is defined three slightly different ways on three screens.
- "This week" means different days in different places.
- A feature that isn't tracked yet shows as 0, so it looks unused.

## Layers

```
Component   chart / table / tile                      renders a MetricResult, nothing else
Hook        (only for client-side interaction state)  never fetches metric data itself
UseCase     runMetric(metricId, filters, window)       looks the metric up in the registry
Domain      metric registry, time windows, filter types     pure, no I/O
DataSource  AnalyticsDataSource (server-only)          parameterised SQL against reader views
Provider    Postgres through a read-only login, one pool per environment
```

Metric data is fetched in Server Components or Server Functions, never in the browser
(`ARCH-WEB-APP-DS-AGG-01`, `ARCH-WEB-APP-COMPOSE-SPLIT-01`).

## Rules

### Query layer

```rule
id: ARCH-WEB-APP-ANALYTICS-SOURCE-01
statement: Analytics queries MUST read only the service's published read contract (the reader view schema of ARCH-BE-READ-VIEWS), through one server-only AnalyticsDataSource, using parameterised SQL; they MUST NOT reference the service's base tables or build SQL by string concatenation of user input.
type: hard
scope: structure
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates ARCH-WEB-APP-ANALYTICS-SOURCE-01 — Analytics queries MUST read only the service's published read contract (the reader view schema of ARCH-BE-READ-VIEWS), through one server-only AnalyticsDataSource, using parameterised SQL; they MUST NOT reference the service's base tables or build SQL by string concatenation of user input.
```

Filter values and dimension names come from the URL. A dimension name can't be a bind
parameter, so it MUST come from a closed allow-list in the registry (the `dimensions` of the
metric), never from the raw query string.

```rule
id: ARCH-WEB-APP-ANALYTICS-TYPES-01
statement: Row types for the read views MUST be generated from the database schema (not hand-written), and the build MUST fail when a view the code uses no longer matches the generated types.
type: hard
scope: structure
evidence: unproven
enforced_by: [executor, ci]
violation_message: Violates ARCH-WEB-APP-ANALYTICS-TYPES-01 — Row types for the read views MUST be generated from the database schema (not hand-written), and the build MUST fail when a view the code uses no longer matches the generated types.
```

This is the dashboard's half of the read contract: the service guarantees the views compile
against its tables, and the dashboard guarantees its code compiles against the views.

```rule
id: ARCH-WEB-APP-ANALYTICS-POOL-01
statement: Each environment MUST have its own small connection pool (a few connections), created by the composition root and selected per request from the active environment (ARCH-WEB-APP-COMPOSE-ENV-01); every query MUST carry a timeout no longer than the read login's statement timeout.
type: hard
scope: performance
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates ARCH-WEB-APP-ANALYTICS-POOL-01 — Each environment MUST have its own small connection pool (a few connections), created by the composition root and selected per request from the active environment (ARCH-WEB-APP-COMPOSE-ENV-01); every query MUST carry a timeout no longer than the read login's statement timeout.
```

### Metric registry

```rule
id: ARCH-WEB-APP-ANALYTICS-REGISTRY-01
statement: Every metric shown anywhere MUST be defined once, in a metric registry in the domain layer, with a stable id, label, plain-language definition, unit, the view(s) it reads, the dimensions it can be filtered or pivoted by, and its query; components and use cases MUST refer to metrics by id and MUST NOT carry their own SQL or formulas.
type: hard
scope: structure
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates ARCH-WEB-APP-ANALYTICS-REGISTRY-01 — Every metric shown anywhere MUST be defined once, in a metric registry in the domain layer, with a stable id, label, plain-language definition, unit, the view(s) it reads, the dimensions it can be filtered or pivoted by, and its query; components and use cases MUST refer to metrics by id and MUST NOT carry their own SQL or formulas.
```

```typescript
// domain/metrics/registry.ts
export const activeUsers = defineMetric({
  id: 'users.active',
  label: 'Active users',
  definition: 'Users who answered at least one question in the period.',
  unit: 'users',
  views: ['dashboard.answers'],
  dimensions: ['subject', 'syllabus', 'platform', 'user_type', 'province', 'age', 'grade', 'source'],
  availableFrom: null,                       // tracked since launch
  query: (q) => q.countDistinct('user_id').from('dashboard.answers').inWindow('answered_at'),
})
```

The definition text is shown to the reader (a tooltip or an info panel). The person reading
the number should never have to ask which definition it uses.

```rule
id: ARCH-WEB-APP-ANALYTICS-AVAIL-01
statement: A metric whose data depends on tracking that has not shipped to everyone MUST declare when it becomes available (the first client version, or a date), and the UI MUST show a distinct "not tracked yet" state, never 0, for any period before that point or while the share of users on a tracking version is below the metric's declared threshold.
type: hard
scope: behavior
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates ARCH-WEB-APP-ANALYTICS-AVAIL-01 — A metric whose data depends on tracking that has not shipped to everyone MUST declare when it becomes available (the first client version, or a date), and the UI MUST show a distinct "not tracked yet" state, never 0, for any period before that point or while the share of users on a tracking version is below the metric's declared threshold.
```

Zero is a measurement and "not tracked" is the absence of one. Mixing them leads people to
stop investing in features that are in fact used. A partly rolled-out metric can show its
value labelled "partial: 38% of users on v2.7+" rather than hiding it.

```rule
id: ARCH-WEB-APP-ANALYTICS-RESULT-01
statement: A metric query MUST return a typed MetricResult that distinguishes a value, an empty result (no rows match), not-yet-available, and an error; components MUST render each state differently.
type: hard
scope: return-type
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates ARCH-WEB-APP-ANALYTICS-RESULT-01 — A metric query MUST return a typed MetricResult that distinguishes a value, an empty result (no rows match), not-yet-available, and an error; components MUST render each state differently.
```

### Time windows

```rule
id: ARCH-WEB-APP-ANALYTICS-TIME-01
statement: Time windows MUST be computed in one domain module in a single, declared reporting timezone (for example Africa/Johannesburg), as calendar periods unless a metric declares otherwise (week = Monday to Sunday, month and year by calendar), and passed to queries as explicit UTC instants; no other module may compute "today", "this week" or a period boundary.
type: hard
scope: behavior
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates ARCH-WEB-APP-ANALYTICS-TIME-01 — Time windows MUST be computed in one domain module in a single, declared reporting timezone (for example Africa/Johannesburg), as calendar periods unless a metric declares otherwise (week = Monday to Sunday, month and year by calendar), and passed to queries as explicit UTC instants; no other module may compute "today", "this week" or a period boundary.
```

The server runs in UTC and the browser runs wherever the reader is, so neither one's local
time is the business's day.

```rule
id: ARCH-WEB-APP-ANALYTICS-TIME-02
statement: A period that has not ended MUST be labelled as partial, and a comparison with an earlier period MUST compare like with like (the same elapsed portion of the earlier period, or two complete periods), never a partial period against a complete one.
type: hard
scope: behavior
evidence: unproven
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-ANALYTICS-TIME-02 — A period that has not ended MUST be labelled as partial, and a comparison with an earlier period MUST compare like with like (the same elapsed portion of the earlier period, or two complete periods), never a partial period against a complete one.
```

Wednesday's "this week" against all of last week always looks like a 60% drop.

```rule
id: ARCH-WEB-APP-ANALYTICS-TIME-03
statement: Time-bucketed series MUST bucket on the read contract's local-day column (or the same timezone conversion) and MUST include empty buckets as zero-valued points, so a missing day is never silently joined across on a chart.
type: hard
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates ARCH-WEB-APP-ANALYTICS-TIME-03 — Time-bucketed series MUST bucket on the read contract's local-day column (or the same timezone conversion) and MUST include empty buckets as zero-valued points, so a missing day is never silently joined across on a chart.
```

The clock is injected (a `Clock` port in the composition root) so window boundaries are
testable across week, month, year and daylight-saving edges. This also satisfies
`PLAT-WEB-NEXT-DATA-NONDET-01`.

### Tests

```rule
id: ARCH-WEB-APP-ANALYTICS-TEST-01
statement: Every registered metric MUST have a test that runs its query against fixture rows and asserts the value, and the time-window module MUST have boundary tests (start and end of week, month and year, and a timezone edge).
type: hard
scope: testing
evidence: unproven
enforced_by: [executor, ci]
violation_message: Violates ARCH-WEB-APP-ANALYTICS-TEST-01 — Every registered metric MUST have a test that runs its query against fixture rows and asserts the value, and the time-window module MUST have boundary tests (start and end of week, month and year, and a timezone edge).
```

## Charts

Chart colours, palettes and accessibility follow `PLAT-WEB-DS-THEME` (`THEME-VIZ-01..03`). Every
chart panel is its own error boundary (`PLAT-WEB-RP-BOUNDARY-01`). Which chart and table
libraries to use is a project decision, recorded in the project profile, not here.

## Violations

| Code smell | Rule |
|---|---|
| `SELECT ... FROM public.user_answers` in the dashboard | `ARCH-WEB-APP-ANALYTICS-SOURCE-01` |
| `` `GROUP BY ${searchParams.pivot}` `` | `ARCH-WEB-APP-ANALYTICS-SOURCE-01` |
| A hand-written `type AnswerRow = {...}` | `ARCH-WEB-APP-ANALYTICS-TYPES-01` |
| Two screens each with their own `count(distinct user_id)` for "active" | `ARCH-WEB-APP-ANALYTICS-REGISTRY-01` |
| A banner-views tile showing 0 before the app sends banner events | `ARCH-WEB-APP-ANALYTICS-AVAIL-01` |
| `startOfWeek(new Date())` in a component | `ARCH-WEB-APP-ANALYTICS-TIME-01` |
| "−62% vs last week" on a Wednesday | `ARCH-WEB-APP-ANALYTICS-TIME-02` |
