---
id: PLAT-WEB-URL-STATE
type: guide
layer: platforms
platform: [web]
architecture: [web-app]
runtime: [server]
requires: [ARCH-WEB-APP, PLAT-WEB-NEXT-APP]
related: [ARCH-WEB-APP-ANALYTICS, PLAT-WEB-NEXT-DATA, PLAT-WEB-STATE, ARCH-WEB-APP-HOOK]
tags: [url-state, search-params, query-string, filters, pivot, shareable-links, zod, nextjs, server-components]
status: active
---

# Filter and View State in the URL

## When this applies

A screen whose content depends on choices the reader makes: filters, a time window, a pivot
layout, a sort, a tab. If someone would ever want to send the screen to a colleague, bookmark
it, or press Back to undo a filter, those choices belong in the URL rather than in component
state or local storage. Dashboards and admin lists are the typical case.

It does not apply to transient interaction state such as an open dropdown, hover, or a draft
that hasn't been applied yet. That stays in the hook (`ARCH-WEB-APP-HOOK`).

## Rules

```rule
id: PLAT-WEB-URL-STATE-SCHEMA-01
statement: Each URL-backed state MUST have one schema (for example a zod object) that parses search params into a typed value with defaults and serialises the value back; every reader and writer of that state MUST go through the schema, never `searchParams.get` with ad-hoc parsing.
type: hard
scope: structure
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-WEB-URL-STATE-SCHEMA-01 — Each URL-backed state MUST have one schema (for example a zod object) that parses search params into a typed value with defaults and serialises the value back; every reader and writer of that state MUST go through the schema, never `searchParams.get` with ad-hoc parsing.
```

```typescript
// domain/filters/schema.ts
export const filtersSchema = z.object({
  period: z.enum(['today', 'week', 'month', 'year', 'lifetime']).catch('week'),
  subject: z.array(z.string()).catch([]),
  platform: z.array(z.enum(['android', 'huawei', 'ios', 'web'])).catch([]),
  rows: z.array(z.string()).max(3).catch([]),       // pivot: dimensions as rows
  cols: z.array(z.string()).max(1).catch([]),       // pivot: dimension as columns
})
export type Filters = z.infer<typeof filtersSchema>
export const parseFilters = (params: SearchParamsRecord): Filters => filtersSchema.parse(toObject(params))
export const serializeFilters = (f: Filters, defaults: Filters): URLSearchParams => /* omit defaults */
```

```rule
id: PLAT-WEB-URL-STATE-INVALID-01
statement: An invalid or unknown parameter value MUST fall back to the default for that field (and unknown parameters MUST be ignored), never throw or render an error page; a link from an older version of the app keeps working.
type: hard
scope: error-handling
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-WEB-URL-STATE-INVALID-01 — An invalid or unknown parameter value MUST fall back to the default for that field (and unknown parameters MUST be ignored), never throw or render an error page; a link from an older version of the app keeps working.
```

```rule
id: PLAT-WEB-URL-STATE-SERVER-01
statement: Server Components MUST read URL state from the page's `searchParams` prop (a Promise in this Next.js version, awaited inside a Suspense boundary) and pass the parsed value down as props; data fetching MUST depend on the parsed value, not on client state, so the server renders the right data for a shared link on first load.
type: hard
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-WEB-URL-STATE-SERVER-01 — Server Components MUST read URL state from the page's `searchParams` prop (a Promise in this Next.js version, awaited inside a Suspense boundary) and pass the parsed value down as props; data fetching MUST depend on the parsed value, not on client state, so the server renders the right data for a shared link on first load.
```

```rule
id: PLAT-WEB-URL-STATE-WRITE-01
statement: Client code MUST change URL state only by navigating to the serialised URL (router replace for refinements such as a filter change, push for a new destination such as changing view); it MUST omit fields equal to their default and keep parameter order stable, so equal states produce equal URLs.
type: hard
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-WEB-URL-STATE-WRITE-01 — Client code MUST change URL state only by navigating to the serialised URL (router replace for refinements such as a filter change, push for a new destination such as changing view); it MUST omit fields equal to their default and keep parameter order stable, so equal states produce equal URLs.
```

Equal URLs for equal states also make the URL a good cache key.

```rule
id: PLAT-WEB-URL-STATE-SHARED-01
statement: State shared across several screens (such as a global filter bar) MUST use the same parameter names and schema on every screen, and navigation between those screens MUST carry the shared parameters over.
type: hard
scope: behavior
evidence: unproven
enforced_by: [reviewer]
violation_message: Violates PLAT-WEB-URL-STATE-SHARED-01 — State shared across several screens (such as a global filter bar) MUST use the same parameter names and schema on every screen, and navigation between those screens MUST carry the shared parameters over.
```

```rule
id: PLAT-WEB-URL-STATE-SAFE-01
statement: URL state MUST NOT contain personal data, secrets or tokens, and any value from it that reaches a query MUST be validated against an allow-list or bound as a parameter (see ARCH-WEB-APP-ANALYTICS-SOURCE-01).
type: hard
scope: behavior
evidence: unproven
enforced_by: [reviewer]
violation_message: Violates PLAT-WEB-URL-STATE-SAFE-01 — URL state MUST NOT contain personal data, secrets or tokens, and any value from it that reaches a query MUST be validated against an allow-list or bound as a parameter (see ARCH-WEB-APP-ANALYTICS-SOURCE-01).
```

URLs end up in browser history, server logs, analytics and screenshots.

## Pivot layout

A pivot table is one more piece of URL state. Which dimensions are rows, which is the column,
and which are filters are all fields in the same schema. Moving a dimension from a filter to a
row is therefore an ordinary URL change: the reader can share it and Back undoes it. Allowed
dimensions per metric come from the metric registry (`ARCH-WEB-APP-ANALYTICS-REGISTRY-01`).

## Violations

| Code smell | Rule |
|---|---|
| `const subject = searchParams.get('subject')?.split(',')` in a component | `PLAT-WEB-URL-STATE-SCHEMA-01` |
| A 500 page for `?period=fortnight` | `PLAT-WEB-URL-STATE-INVALID-01` |
| Filters in `useState`, with data fetched in `useEffect` | `PLAT-WEB-URL-STATE-SERVER-01` |
| `?period=week&subject=` when week is the default | `PLAT-WEB-URL-STATE-WRITE-01` |
| `?filter=` on one screen and `?subject=` on the next | `PLAT-WEB-URL-STATE-SHARED-01` |
| `?email=jane@example.com` | `PLAT-WEB-URL-STATE-SAFE-01` |
