---
id: QG-WEB-APP-REVIEW-CHECKLIST
type: guide
layer: quality-gates
platform: [web]
architecture: [web-app]
requires: [QG-REVIEW, QG-WEB-TESTING, ARCH-WEB-APP, PLAT-WEB-STAFF-SESSION]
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

## Accessibility and generated output

- [ ] Semantic controls have accessible names, keyboard operation and visible
      focus; images and generated documents have appropriate text alternatives
      or readable text.
- [ ] Generated PDFs, exports and other user-visible output include required
      licensing, credit and attribution lines, and the relevant test asserts
      them.
