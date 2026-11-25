---
id: PLAT-WEB-PDF
type: guide
layer: platforms
platform: [web]
architecture: [web-app]
runtime: [server]
requires: [ARCH-WEB-APP, PLAT-WEB-NEXT-APP, ARCH-WEB-APP-COMPOSITION, ARCH-WEB-APP-DOMAIN]
related: [ARCH-WEB-APP-FEATURE-STRUCTURE, ARCH-WEB-APP-REPOSITORY, ARCH-WEB-APP-DATASOURCE, PLAT-WEB-NEXT-APP-DEPLOY, PLAT-WEB-NEXT, QG-WEB-TESTING, ORCH-WEB-APP]
tags: [pdf, react-pdf, route-handler, fonts, images, licensing, attribution, limits, server-runtime, download]
status: active
---

# Server-Side PDF Generation

Extends: `PLAT-WEB-NEXT-APP` (Route Handlers), `ARCH-WEB-APP-COMPOSITION`

For the **`server`** runtime: a document (a test paper, an invoice, a report) that the app builds on the
server and returns as a download. Written for `@react-pdf/renderer` 4.9 on Next.js 16.3; the API names
below were checked against that package's type declarations and the Next.js 16.3 documentation shipped in
`node_modules/next/dist/docs/`. A `static-export` project has no server to render on; it either renders in
the browser (a different guide) or does not generate PDFs.

## Shape

```
app/api/{document}/route.ts                 Segment config + one call to the feature's handler. Nothing else
features/{feature}/
├── api/generate{Document}.ts                 The handler: access check, parse, resolve, clearance, render, respond
├── domain/{document}Model.ts                 Pure: domain values → the document model (layout, numbering, totals)
├── pdf/{Document}Document.tsx                Pure: model → <Document>. react-pdf primitives only. server-only
├── pdf/fonts.ts                              registerPdfFonts(dir): idempotent, called by the server composition
└── server.ts                                 The server-only public surface (ARCH-WEB-APP-MOD-API-02)
assets/fonts/                                 Font files and their licence files, shipped with the app
```

The flow is the `server` data flow of `ARCH-WEB-APP` with a file at the end:

```
request (ids + options) → parse → Repository / UseCase (content from the app's own source)
  → clearance check (domain) → model builder (domain) → Document component → renderToBuffer → Response
```

## The route

```rule
id: PLAT-WEB-PDF-ROUTE-01
statement: A PDF MUST be generated in a Route Handler on the Node.js runtime (the default; never `edge`), whose `route.ts` holds only segment config and a call to the feature's handler, and the response MUST set `Content-Type: application/pdf` and a `Content-Disposition` with a filename built from a sanitised slug, never from raw input.
type: hard
scope: structure
evidence: exercised
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-WEB-PDF-ROUTE-01 — Generate a PDF in a Route Handler on the Node.js runtime (never `edge`); `route.ts` holds only segment config and a call to the feature's handler; the response sets `Content-Type: application/pdf` and a `Content-Disposition` whose filename is a sanitised slug.
```

```typescript
// app/api/pdf/route.ts
import { generateTestPdf } from '@/features/test-paper/server';

export const maxDuration = 30;                       // literal: segment config is read at build time

export async function POST(request: Request) {
  return generateTestPdf(request);
}
```

Next.js 16 runs Route Handlers on Node.js by default and has deprecated the Edge runtime, so the
`runtime` export is left out (its documentation says to remove it); `export const runtime = 'nodejs'` is
harmless but adds nothing. `@react-pdf/renderer` is on Next.js's built-in `serverExternalPackages` list, so
it needs no `next.config` entry. Use `attachment` in `Content-Disposition` for a download and `inline` for a
preview frame; the filename is a slug of the title (`[a-z0-9-]`) plus `.pdf`, so a quote or a newline in a
title cannot break the header.

Render with `renderToBuffer(element)`, which resolves to a Node `Buffer`; return it as
`new Response(new Uint8Array(buffer), { headers })`. `renderToStream` returns a Node readable stream and is
worth it only for documents too large to hold in memory, which the limits below should rule out.
`renderToString` is deprecated.

## Input and content

```rule
id: PLAT-WEB-PDF-INPUT-01
statement: The request MUST carry only identifiers and options, parsed with a schema parser and bounded (item count, string lengths, numeric ranges); every piece of content printed MUST be resolved on the server from the app's own Repository or UseCase, never taken from the request body, and the handler MUST check access before doing any work.
type: hard
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-WEB-PDF-INPUT-01 — The request carries only ids and options, schema-parsed and bounded; all printed content is resolved on the server through the Repository or UseCase, never from the body; access is checked first.
```

A client that posts the question text would print whatever it likes under the app's name, including
content the app has hidden or may not distribute. The client sends ids, marks and layout choices; the
server reloads the rest. Persisted client state (`PLAT-WEB-STATE-PERSIST-01`) is input like any other: a
draft saved before a migration is parsed again here. The status codes are part of the contract: `401`
without access, `400` for input that does not parse (with the reason), `422` when it parses but names ids
that no longer exist or may not be printed (with the ids), so the client can tell the user which items to
remove. Access is checked in the handler itself through the server-only session helper, never only in `proxy.ts`
(`PLAT-WEB-NEXT-MW-01`; `PLAT-WEB-STAFF-SESSION-VERIFY-01` where staff sessions apply).

## Licensing and attribution

```rule
id: PLAT-WEB-PDF-CLEAR-01
statement: Generated output MUST include only material the app is cleared to distribute, decided by one pure domain predicate over the resolved content and applied on the server for every item; an item that is not cleared MUST fail the request with its id and reason, never be dropped silently or printed anyway, and the user interface MUST use the same predicate to stop it being chosen.
type: hard
scope: behavior
evidence: exercised
enforced_by: [planner, executor, reviewer]
violation_message: Violates PLAT-WEB-PDF-CLEAR-01 — Output includes only material cleared for distribution, decided by one pure domain predicate applied on the server to every resolved item; an uncleared item fails the request with its id and reason, and the UI uses the same predicate.
```

Viewing and distributing are different permissions. Material the app may show on screen (a past-paper
extract, a licensed image) may still be one the app may not hand out as a file. The predicate lives in the
feature's `domain/` (for example `printability(question, stimuliById)`), takes the item and everything it
depends on (an item that needs an uncleared source is itself uncleared; a group prints whole or not at
all), and is the only place the decision is made: the card that disables "add", the builder that warns, and
the handler that refuses all call it. The client's own flag is never trusted. Clearance is narrower than
visibility: an item hidden everywhere is filtered out by the Repository before it reaches this check
(`ARCH-WEB-APP-REP-VISIBLE-01`).

```rule
id: PLAT-WEB-PDF-CREDIT-01
statement: Every third-party item that appears in generated output MUST carry its credit line (source, author or owner, and licence where the licence requires it), taken from the item's own data and printed beside the item or in a credits section of the same file; an item whose licence requires a credit and that has none MUST be treated as not cleared.
type: hard
scope: behavior
evidence: exercised
enforced_by: [planner, executor, reviewer]
violation_message: Violates PLAT-WEB-PDF-CREDIT-01 — Every third-party item in generated output carries its credit line from its own data, beside the item or in the file's credits section; a required credit that is missing makes the item uncleared.
```

The file travels without the app around it: it is printed, photocopied and shared, so a credit shown only
on the web page is lost. The credit is data on the item (or its source record), never a string written into
the Document component, so a new source does not need a code change. A missing required credit fails the
clearance predicate, which turns an attribution gap into a visible refusal instead of an unattributed copy.
Embedded fonts are third-party material too: use a font whose licence permits embedding, and ship its
licence file beside it.

## The document is pure

```rule
id: PLAT-WEB-PDF-DOC-01
statement: The Document component MUST be a pure function of a fully resolved model (no I/O, no environment or clock reads, no data loading, no clearance decisions), and layout logic (ordering, numbering, totals, labels) MUST live in a pure model builder in the feature's `domain/`, so each can be tested without a server.
type: hard
scope: structure
evidence: exercised
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-WEB-PDF-DOC-01 — The Document component is a pure function of a resolved model (no I/O, env, clock, loading or clearance); ordering, numbering, totals and labels live in a pure model builder in `domain/`.
```

```typescript
// features/test-paper/api/generateTestPdf.ts (abridged)
const model = buildPaperModel({ kind, details, sections, stimuli, generatedOn });   // domain, pure
const pdf = await renderToBuffer(TestPaperDocument(model));                          // called as a function
```

`renderToBuffer` is typed to take a `ReactElement<DocumentProps>`. Calling the component as a function
returns the `<Document>` element it renders, which satisfies the type; `<TestPaperDocument {...model} />`
is an element of the wrapper's props and does not. A date printed on the paper is part of the model,
passed in by the handler (`ARCH-WEB-APP-DOM-CLOCK-01`). The Document file imports `server-only`
(`PLAT-WEB-NEXT-SERVERONLY-01`) because it reads font and image buffers the server prepared.

## Fonts and images

```rule
id: PLAT-WEB-PDF-FONT-01
statement: Fonts MUST be local files shipped with the app and registered once, through an idempotent `registerPdfFonts(dir)` that the server composition calls before the first render, and MUST NOT be registered on import or loaded from a remote URL.
type: hard
scope: behavior
evidence: exercised
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-WEB-PDF-FONT-01 — Fonts are local files registered once by an idempotent `registerPdfFonts(dir)` called from the server composition; never on import, never from a remote URL.
```

`Font.register` and `Font.registerHyphenationCallback` write to a process-wide store, which is the "global
registry" `ARCH-WEB-APP-COMPOSE-GLOBAL-01` keeps out of module scope. A guard flag makes repeat calls (hot
reload, tests) harmless. The font directory comes from configuration (`ARCH-WEB-APP-COMPOSE-CONFIG-01`).
The built-in PDF fonts cover Latin-1 only, so content with symbols (θ, √, −, subscripts) needs a font that
has them, such as DejaVu. Files read by path at run time are not traced into a `standalone` build: copy them
into the image or list them in `outputFileTracingIncludes` (`PLAT-WEB-NEXT-APP-DEPLOY`).

```rule
id: PLAT-WEB-PDF-IMAGE-01
statement: An image in generated output MUST come from a local file or from an origin on an allow list held in configuration, MUST NOT be a URL taken from the request, and SHOULD be fetched by the server with a timeout and a size cap and passed to react-pdf as data (`{ data, format }`) rather than as a URL react-pdf fetches itself; an image that cannot be loaded MUST fail the document with a typed error, not print a gap.
type: hard
scope: behavior
evidence: exercised
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-WEB-PDF-IMAGE-01 — PDF images come from local files or an allow-listed origin, never a request URL; fetch them server-side with a timeout and size cap and pass `{ data, format }`; a failed image fails the document.
```

react-pdf's `<Image src>` accepts a URL, a `Buffer`, `{ data, format: 'png' | 'jpg' }`, a request object
or a (possibly async) factory, and decodes PNG and JPEG only; any other format fails the render. Given a
URL it fetches the file itself, during rendering, with no timeout the app controls. Fetching first keeps
the timeout, the size cap, the format check and the error translation in the app's own code
(`ARCH-WEB-APP-ERR-MAP-01`). A question printed without the figure it refers to is wrong, not degraded.

## Limits

```rule
id: PLAT-WEB-PDF-LIMIT-01
statement: A PDF endpoint MUST declare and enforce limits on its input (items, sections, text lengths) and on the output size, MUST set a time budget (`maxDuration` and the host's request timeout) that a maximal document fits inside, and SHOULD cap concurrent renders per instance and rate-limit callers.
type: hard
scope: performance
evidence: exercised
enforced_by: [planner, reviewer]
violation_message: Violates PLAT-WEB-PDF-LIMIT-01 — Declare and enforce input and output-size limits, a time budget a maximal document fits inside (`maxDuration`, host timeout), and cap concurrent renders and caller rate.
```

Layout is CPU-bound and runs on the request's event loop, so one very large document delays every other
request on the instance. The numbers are the project's (`platforms/web/README.md`, "Project-set values"):
measure the largest document the limits allow and set the time budget above it. `maxDuration` is read by
platforms that honour it; on a container host (Cloud Run) the service's own request timeout and
concurrency setting are what apply, so set both. A rate limit belongs in front of the app (a CDN or proxy
rule), not in per-instance memory.

## Testing

```rule
id: PLAT-WEB-PDF-TEST-01
statement: PDF generation MUST be tested at three levels: the clearance predicate and the model builder with plain inputs, a render test per document kind that renders a representative model with `renderToBuffer` and checks the result is a PDF containing the expected text, and the handler for each status it returns.
type: hard
scope: testing
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates PLAT-WEB-PDF-TEST-01 — Test the clearance predicate and model builder with plain inputs, render each document kind with `renderToBuffer` and check its text, and test the handler for every status it returns.
```

The render test catches what only the layout engine finds (a style that crashes past a page count, a
missing glyph, an image format react-pdf cannot decode). Check the text with a PDF text extractor rather
than comparing bytes, which change with every render. Include a model at the declared limits, so the time
budget is measured rather than assumed. The handler tests build the server graph with fake DataSources
(`ARCH-WEB-APP-COMPOSE-TEST-01`) and cover `401`, `400`, `422` (missing and not cleared) and `200` with
its headers.

## Violations

- Question or item text taken from the request body and printed
- An uncleared item silently left out of the file, or a client-side flag trusted to decide clearance
- A third-party image or extract printed with no credit line
- `Font.register` at the top of a module, or a font loaded from a URL
- `<Image src={userSuppliedUrl}>`, or an image URL from an origin nobody allow-listed
- A WebP or SVG passed to `<Image>`
- Data loading, `new Date()` or `process.env` inside the Document component
- Numbering and totals computed inside JSX instead of a tested model builder
- `export const runtime = 'edge'` on a PDF route
- A filename header built from the raw title
- No item cap, or a document at the cap that takes longer than the host's timeout
