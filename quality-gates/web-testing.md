---
id: QG-WEB-TESTING
type: guide
layer: quality-gates
platform: [web]
architecture: [all]
requires: [QG-TESTING, CORE-TESTING]
related: [PLAT-WEB-HTTP, PLAT-WEB-FORMS]
tags: [testing, vitest, react-testing-library, msw, server-actions, proxy, e2e, server-components, emulator]
status: active
---

# Web Testing

`QG-TESTING` states the cross-platform testing philosophy and previously
carried a single line for web: "Vitest + React Testing Library for
component tests; MSW for API mocking." This doc replaces that one-liner
with real detail for every web architecture (`architecture: [all]`), not
just `web-app` — the Vitest/RTL/MSW baseline itself doesn't differ between
`web-spa`, `web-content`, and `web-app`; what differs is *what* gets
tested at the Provider boundary, covered in the `web-app`-specific sections
below.

## Baseline

Vitest is the test runner; React Testing Library renders components and
queries them the way a user would (by role/label, not by implementation
detail) — this is `QG-TESTING`'s "test behaviour, not implementation"
principle applied to a component test specifically.

```typescript
import { render, screen } from '@testing-library/react';
import { describe, it, expect } from 'vitest';

describe('QuestionRow', () => {
  it('shows the delete button when the question is deletable', () => {
    render(<QuestionRow question={mockQuestion({ deletable: true })} />);

    expect(screen.getByRole('button', { name: 'Delete question' })).toBeInTheDocument();
  });
});
```

## Server Actions

```rule
id: QG-WEB-TESTING-SA-01
statement: A Server Action is tested by calling it directly as an async function and asserting on its `Outcome`-shaped return — not by mounting a form and simulating a DOM submit.
type: hard
scope: testing
enforced_by: [reviewer]
violation_message: Violates QG-WEB-TESTING-SA-01 — call the Server Action directly; a DOM-level submit test is slower and tests React's form handling, not the action's own logic.
```

```typescript
it('returns a validation error when tokens is empty', async () => {
  const result = await createFitbQuestion({ presentation: 'fitb', tokens: [] });

  expect(result.ok).toBe(false);
  if (!result.ok) expect(result.error.type).toBe('validation');
});
```

A Server Action is already an isolated async function — the DOM, React's
rendering, and `react-hook-form`'s own submit handling are all things
`QG-WEB-TESTING-SA-01` explicitly excludes from this test's scope, since
none of them are what the action's own logic is responsible for.

## Route Handlers

```rule
id: QG-WEB-TESTING-RH-01
statement: A Route Handler MUST be tested by calling its exported method with a `Request` (or `NextRequest` when Next-specific request fields are needed), without starting a server, and asserting its status, relevant headers and body.
type: hard
scope: testing
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates QG-WEB-TESTING-RH-01 — call the exported Route Handler with a Request and assert the HTTP contract; do not start Next.js merely to test the handler's own behavior.
```

```typescript
import { describe, expect, it } from 'vitest';
import { GET } from '@/app/api/papers/[paperId]/route';

describe('GET /api/papers/[paperId]', () => {
  it('returns a downloadable PDF', async () => {
    const response = await GET(
      new Request('http://localhost/api/papers/paper-1'),
      { params: Promise.resolve({ paperId: 'paper-1' }) },
    );

    expect(response.status).toBe(200);
    expect(response.headers.get('Content-Type')).toContain('application/pdf');
    expect(response.headers.get('Content-Disposition')).toBe(
      'attachment; filename="paper-1.pdf"',
    );

    const body = new Uint8Array(await response.arrayBuffer());
    expect(new TextDecoder().decode(body.slice(0, 5))).toBe('%PDF-');
  });
});
```

Use `new Request(...)` for an ordinary HTTP request. `NextRequest` from
`next/server` is available when the handler reads `nextUrl` or `cookies`:
`new NextRequest('http://localhost/api/papers/paper-1')`. Pass the route
context that the exported handler declares for a dynamic route; a handler with
no dynamic parameters needs only the request. A `POST` test uses the same
pattern with `method`, `content-type` and `body` in the `RequestInit`.

The handler test owns the HTTP contract — status, headers and body — while its
UseCase still has its own plain TypeScript tests. It does not replace an E2E
test for Next.js routing, rewrites or a browser download.

## MSW at the Provider boundary

```rule
id: QG-WEB-TESTING-MSW-01
statement: A Provider-boundary test (a Route Handler/Server Action calling the PLAT-WEB-HTTP executor) mocks at the network layer with MSW — not by mocking the executor's own methods.
type: hard
scope: testing
enforced_by: [reviewer]
violation_message: Violates QG-WEB-TESTING-MSW-01 — mirrors QG-TEST-MOCK-01 ("mock at architectural boundaries, not within a layer"); mock the network, not the executor.
```

```typescript
import { http, HttpResponse } from 'msw';
import { setupServer } from 'msw/node';

const server = setupServer(
  http.patch('*/questions/:id', () => HttpResponse.json({ id: '1', tokens: ['a'] })),
);

it('maps a successful backend response to an Outcome', async () => {
  const result = await updateQuestion({ id: '1', tokens: ['a'] });

  expect(result).toEqual({ ok: true, data: expect.objectContaining({ id: '1' }) });
});
```

Mocking `questionsExecutor.patchJson` directly would test nothing about
whether the executor builds the right request or maps the right response —
it would only prove the calling code calls a mock the way the test told it
to. MSW intercepting at the actual network layer is what proves the
Server Action, the executor, and the error mapping all compose correctly
end to end, up to (but not including) a real backend.

A test that only needs a fake `HttpRequestExecutor` (not the real
`fetch`-based one) — a Server Action's own unit test, where the executor
itself is a collaborator to fake per `QG-TEST-SCOPE-01` — uses the fake
described in `PLAT-WEB-HTTP`'s testing section instead; MSW is specifically
for testing at the network boundary, not every test that happens to call a
Server Action.

## Proxy-gated auth

```rule
id: QG-WEB-TESTING-MW-01
statement: A `proxy.ts` matcher and its cookie-only early-redirect behavior MUST be unit tested with `unstable_doesMiddlewareMatch` and a direct call to the exported proxy function; an E2E test MAY additionally prove the routing wiring.
type: hard
scope: testing
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates QG-WEB-TESTING-MW-01 — test the proxy matcher with unstable_doesMiddlewareMatch and call the exported proxy with a NextRequest; do not assume this optional redirect is the authorization boundary.
```

Next.js 16.3.4 exports `unstable_doesMiddlewareMatch` — **not**
`unstable_doesProxyMatch` — from `next/experimental/testing/server`. It tests
whether the exported `config.matcher` selects a request. The proxy remains a
function and can be called with `NextRequest`; this unit test does not start a
server or claim to exercise Next.js's routing wiring.

```typescript
import { NextRequest } from 'next/server';
import { unstable_doesMiddlewareMatch } from 'next/experimental/testing/server';
import { config, proxy } from '@/proxy';

it('matches a protected route but not Next assets', () => {
  expect(unstable_doesMiddlewareMatch({
    config,
    url: 'https://app.test/questions',
  })).toBe(true);
  expect(unstable_doesMiddlewareMatch({
    config,
    url: 'https://app.test/_next/static/chunk.js',
  })).toBe(false);
});

it('redirects a request without the session cookie', () => {
  const response = proxy(new NextRequest('https://app.test/questions'));

  expect(response.headers.get('location')).toBe('https://app.test/sign-in');
});
```

If `proxy` is `async`, await it. Add a Playwright redirect smoke test when the
application needs to prove Next's routing wiring, but do not treat the proxy
as security enforcement. Per `PLAT-WEB-STAFF-SESSION-VERIFY-01`, every
protected Server Component, Server Function and Route Handler calls the
server-only session/permission helper itself; those calls have their own tests.

## Setup

Vitest with React Testing Library, as the Next.js guide sets it up: `vitest`,
`@vitejs/plugin-react`, `jsdom`, `@testing-library/react`, `@testing-library/dom` and
`vite-tsconfig-paths`, with `environment: 'jsdom'`. Domain and UseCase tests need none
of it and run in the default Node environment.

## localStorage-backed client state

```rule
id: QG-WEB-TESTING-STORE-01
statement: A client store backed by `localStorage` MUST be tested in Vitest's jsdom environment for an empty store, a current stored value and at least one supported older schema value.
type: hard
scope: testing
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates QG-WEB-TESTING-STORE-01 — exercise localStorage in jsdom, including migration from a supported old schema; an in-memory-only test cannot prove persisted state remains readable.
```

```typescript
// @vitest-environment jsdom
import { beforeEach, expect, it } from 'vitest';
import { loadDraft } from '@/features/questions/draftStore';

beforeEach(() => localStorage.clear());

it('migrates the version 1 draft stored by an older app', () => {
  localStorage.setItem('question-draft', JSON.stringify({
    version: 1,
    question: 'Explain photosynthesis',
    mark: 5,
  }));

  expect(loadDraft()).toEqual({
    version: 2,
    question: 'Explain photosynthesis',
    marks: 5,
  });
});
```

Use the real storage key and an actual old serialized shape from the migration
contract. Clear `localStorage` before every test so persistence from one test
cannot make another pass accidentally.

## Async Server Components

```rule
id: QG-WEB-TESTING-RSC-01
statement: An `async` Server Component MUST be covered by an end-to-end test, not a Vitest or React Testing Library test, and its logic MUST be kept small enough that this is sufficient.
type: hard
scope: testing
evidence: unproven
enforced_by: [reviewer]
violation_message: Violates QG-WEB-TESTING-RSC-01 — An `async` Server Component MUST be covered by an end-to-end test, not a Vitest or React Testing Library test, and its logic MUST be kept small enough that this is sufficient.
```

Per the Next.js documentation, Vitest does not support `async` Server Components;
synchronous Server and Client Components can be unit tested. Test an async
Server Component through Playwright against `next dev` locally or `next start`
after a production build; Vitest and React Testing Library cannot render it.
Client Components use Vitest + React Testing Library + jsdom; pure functions
use Vitest and need neither React Testing Library nor jsdom.

Add `@playwright/test@1.65.1` as a development dependency, then install the
browser used by the project (for example, `npx playwright install chromium`).

```typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  use: { baseURL: 'http://127.0.0.1:3000' },
  webServer: {
    command: process.env.CI
      ? 'npm run start -- --port 3000'
      : 'npm run dev -- --port 3000',
    url: 'http://127.0.0.1:3000',
    reuseExistingServer: !process.env.CI,
  },
});
```

In CI, run the build gate before `test:e2e`, so `next start` has a production
build to serve. The architecture keeps the Server Component shell thin
(`ARCH-WEB-APP-COMP-SERVER-01`): it obtains data through a UseCase or
DataSource and maps it to props, so layer tests cover the logic and an E2E
check covers the rendered shell.

## PDF output

```rule
id: QG-WEB-TESTING-PDF-01
statement: A generated PDF MUST have a Node smoke test that renders the document to a Buffer, opens it with a PDF parser, asserts the page count and asserts the required visible text.
type: hard
scope: testing
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates QG-WEB-TESTING-PDF-01 — render the PDF to a Buffer and parse it in Node; a React tree assertion does not prove the downloadable PDF opens or contains its required content.
```

For `@react-pdf/renderer` 4.9.0, use its Node `renderToBuffer` API. Add
`pdfjs-dist@5.4.296` as a dev dependency and import its Node-compatible legacy
build; it requires Node `>=20.16.0 || >=22.3.0` and does not need a browser.

```typescript
import { renderToBuffer } from '@react-pdf/renderer';
import { getDocument } from 'pdfjs-dist/legacy/build/pdf.mjs';
import { expect, it } from 'vitest';
import { QuestionPaper } from '@/features/papers/QuestionPaper';

it('opens the generated paper and includes its required content', async () => {
  const bytes = await renderToBuffer(
    <QuestionPaper questions={[{ text: 'Explain photosynthesis', marks: 5 }]} />,
  );
  const pdf = await getDocument({ data: new Uint8Array(bytes) }).promise;

  try {
    expect(pdf.numPages).toBe(1);
    const page = await pdf.getPage(1);
    const content = await page.getTextContent();
    const text = content.items
      .map((item) => ('str' in item ? item.str : ''))
      .join(' ');

    expect(text).toContain('Explain photosynthesis');
    expect(text).toContain('5 marks');
    expect(text).toContain('Credit: AMPM');
  } finally {
    await pdf.destroy();
  }
});
```

This is a smoke test for an openable, readable file, not a pixel-layout test.
Use the actual required question, mark and credit/attribution strings.

## Minimum Next.js gate

```rule
id: QG-WEB-TESTING-GATE-01
statement: A Next.js web app's required local and CI gate MUST run lint, `tsc --noEmit`, `vitest run` and `next build`; Playwright is a separate E2E step.
type: hard
scope: testing
evidence: exercised
enforced_by: [ci, reviewer]
violation_message: Violates QG-WEB-TESTING-GATE-01 — run lint, typecheck, unit tests and the production build in the required gate; keep browser E2E explicit and separate.
```

```json
{
  "scripts": {
    "lint": "eslint .",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "build": "next build",
    "test:e2e": "playwright test",
    "verify": "npm run lint && npm run typecheck && npm run test && npm run build"
  }
}
```

Run `npm run test:e2e` separately after `npm run build` when an E2E environment
is available. This keeps the fast, deterministic gate required while making
browser coverage visible rather than silently omitted.

## Testing by layer

Which test, with which double, for each layer. The rule for each layer is owned by its
layer document; this table is the index.

| Layer | Test | Double | Owner |
|---|---|---|---|
| Domain | Plain inputs and outputs | None | `ARCH-WEB-APP-DOMAIN` |
| UseCase, Repository | Against DataSource fakes | In-memory fake | `ARCH-WEB-APP-UC-TEST-01` |
| DataSource | Shared contract tests against the real provider's emulator (or MSW for HTTP) and against the fake | Emulator or network mock, never a mocked SDK | `ARCH-WEB-APP-DS-TEST-01`, `ARCH-WEB-APP-DS-RULES-01` |
| Hook | `renderHook` inside a test provider with fakes | Fake graph from `createApp` | `ARCH-WEB-APP-HOOK-TEST-01` |
| Presentational component | Plain props, queried by role | None | `ARCH-WEB-APP-COMP-TEST-01` |
| Root view | Hook-level fake covering each `ViewState` | Fake graph | `ARCH-WEB-APP-COMP-TEST-01` |
| Async Server Component | Playwright end-to-end | A real running app | `QG-WEB-TESTING-RSC-01` |
| proxy matcher and early redirect | Direct Vitest test; optional Playwright wiring smoke test | `NextRequest` | `QG-WEB-TESTING-MW-01` |
| Static export on its host | Direct load of every route | The real host | `PLAT-WEB-NEXT-STATIC-DIRECT-01` |


## Architecture testing rules

Moved here from the architecture documents (audit Q6): how each layer is tested, not what the layer is. The architecture keeps one soft rule, `ARCH-WEB-APP-TEST-01`.

```rule
id: ARCH-WEB-APP-COMP-TEST-01
statement: A presentational component MUST be tested with plain props and no providers, querying by role and label, and a root view MUST be tested with a Hook-level fake covering each status of the `ViewState`.
type: hard
scope: testing
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-COMP-TEST-01 — A presentational component MUST be tested with plain props and no providers, querying by role and label, and a root view MUST be tested with a Hook-level fake covering each status of the `ViewState`.
```

```rule
id: ARCH-WEB-APP-COMPOSE-TEST-01
statement: A test MUST build its own graph with `createApp` and fakes or overrides, and MUST NOT import a graph built by another module or rely on state left by another test.
type: hard
scope: testing
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-COMPOSE-TEST-01 — A test MUST build its own graph with `createApp` and fakes or overrides, and MUST NOT import a graph built by another module or rely on state left by another test.
```

```rule
id: ARCH-WEB-APP-DS-RULES-01
statement: Every read and write a `static-export` DataSource performs MUST be covered by an automated test of the provider's access rules, run against the provider's emulator.
type: hard
scope: testing
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-DS-RULES-01 — Every read and write a `static-export` DataSource performs MUST be covered by an automated test of the provider's access rules, run against the provider's emulator.
```

```rule
id: ARCH-WEB-APP-DS-TEST-01
statement: Every DataSource interface MUST ship an in-memory fake, and the fake and the real implementation MUST both pass the same contract tests.
type: hard
scope: testing
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-DS-TEST-01 — Every DataSource interface MUST ship an in-memory fake, and the fake and the real implementation MUST both pass the same contract tests.
```

```rule
id: ARCH-WEB-APP-DOM-TABLE-02
statement: A rule table or classification list that cannot be keyed by a closed type (keyword lists, mappings from free text) MUST be checked by a test for completeness and conflicts, and every `switch` over a vocabulary MUST end in an exhaustiveness check.
type: hard
scope: testing
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-DOM-TABLE-02 — A rule table or classification list that cannot be keyed by a closed type MUST be checked by a test for completeness and conflicts, and every `switch` over a vocabulary MUST end in an exhaustiveness check.
```

```rule
id: ARCH-WEB-APP-HOOK-TEST-01
statement: A Hook MUST be tested by rendering it inside a test provider that supplies fakes of its UseCases or DataSources, asserting on the state it exposes, and MUST NOT be tested against a mocked SDK or by asserting on rendered markup.
type: hard
scope: testing
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-HOOK-TEST-01 — A Hook MUST be tested by rendering it inside a test provider that supplies fakes of its UseCases or DataSources, asserting on the state it exposes, and MUST NOT be tested against a mocked SDK or by asserting on rendered markup.
```

```rule
id: ARCH-WEB-APP-UC-TEST-01
statement: A UseCase MUST be tested against the in-memory fakes of its DataSources and Repositories, with no framework, DOM, network or emulator, and every branch that makes a decision MUST have a test.
type: hard
scope: testing
enforced_by: [reviewer]
violation_message: Violates ARCH-WEB-APP-UC-TEST-01 — A UseCase MUST be tested against the in-memory fakes of its DataSources and Repositories, with no framework, DOM, network or emulator, and every branch that makes a decision MUST have a test.
```

## What not to test

Same exclusions `QG-TESTING` already states, applied here: don't test
`react-hook-form`'s own internal state, don't test that Next.js itself
performs a redirect (that's framework behavior, not this app's logic), and
don't mock MSW's own request matching — if the MSW handler isn't matching,
that's a test bug to fix, not a case to work around with a broader mock.
