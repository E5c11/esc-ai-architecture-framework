---
id: QG-WEB-APP-REVIEW-CHECKLIST
type: guide
layer: quality-gates
platform: [web]
architecture: [web-app]
requires: [QG-REVIEW, QG-WEB-TESTING, ARCH-WEB-APP, PLAT-WEB-STAFF-SESSION, PLAT-WEB-DS-LAYOUT, PLAT-WEB-DS-FEEDBACK, QG-WEB-VISUAL]
tags: [review, checklist, nextjs, server-components, route-handlers, accessibility, licensing]
status: active
---

# Web App Review Checklist

Use with `QG-REVIEW` for a Next.js `web-app` change.

## Server and client boundary

- [ ] Server Components, Route Handlers and Server Functions keep secrets and
      privileged provider access on the server; Client Components receive only
      the data they need.
- [ ] No secret, token, server-only module or privileged environment variable
      can enter a Client Component bundle.
- [ ] An interactive component is marked `'use client'` only where needed; the
      Server Component shell remains thin.

## HTTP and authorization

- [ ] Every Route Handler validates untrusted input, rejects unknown or invalid
      fields, and enforces a request/body size limit appropriate to its route.
- [ ] Expensive Route Handlers, Server Functions and PDF/export routes have a
      rate limit appropriate to their caller and cost.
- [ ] Every protected Server Component, Server Function and Route Handler calls
      the server-only staff-session and permission helper itself; `proxy.ts` is
      only an optional cookie-only early redirect.

## Routes and failure states

- [ ] Changed route segments cover their expected `error.tsx` and `not-found`
      behavior, including a useful recovery or navigation path.
- [ ] Route Handler tests assert status, relevant headers and body; generated
      PDF tests open the buffer and assert its page count and required text.

## Layout (PLAT-WEB-DS-LAYOUT)

- [ ] Every changed page is framed by the shared page shell; no page writes its own container.
- [ ] Tables use the shared table component; no text touches a border or divider.
- [ ] The changed pages were looked at in a browser at 390 px and at desktop width, against the visual checklist in
      `PLAT-WEB-DS-LAYOUT`, and what was seen is recorded (`QG-WEB-VISUAL`).
- [ ] Raw controls only inside shared components; changed states are on the preview route.

## Feedback (PLAT-WEB-DS-FEEDBACK)

- [ ] No browser `confirm`/`alert`/`prompt`; confirmations are the shared dialog, worded as the action.
- [ ] Every action shows its result; busy controls block double submits; related counts refresh.
- [ ] Loading, empty and error states designed; targets at least 44×44 px; nothing hover-only.

## Accessibility and generated output

- [ ] Semantic controls have accessible names, keyboard operation and visible
      focus; images and generated documents have appropriate text alternatives
      or readable text.
- [ ] Generated PDFs, exports and other user-visible output include required
      licensing, credit and attribution lines, and the relevant test asserts
      them.
