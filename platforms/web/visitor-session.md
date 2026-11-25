---
id: PLAT-WEB-VISITOR-SESSION
type: guide
layer: platforms
platform: [web]
architecture: [web-app]
runtime: [server]
requires: [ARCH-WEB-APP, PLAT-WEB-NEXT-APP, PLAT-WEB-HTTP, PAT-ANALYTICS-EVENTS]
related: [PLAT-WEB-STAFF-SESSION, PLAT-WEB-NEXT-APP-DEPLOY, ARCH-WEB-APP-COMPOSITION, ARCH-WEB-APP-ERR-FLOW, QG-WEB-TESTING]
tags: [auth, session, anonymous, visitor, cookies, analytics, events, sendBeacon, rate-limit, cloudflare, nextjs, bff]
status: active
---

# Visitor Sessions in a Server-Runtime Web App

Companion to `PLAT-WEB-STAFF-SESSION`. A staff session proves who someone is; a visitor session
gives an unnamed visitor a stable backend identity so that what they do can be recorded and, later,
kept when they create an account.

## When this applies

A public `server`-runtime web app whose backend already has anonymous users (an anonymous sign-up
endpoint that returns tokens, an upgrade endpoint that turns the anonymous user into an account) and
an events endpoint. The web app wants the same identity model as the backend's other clients, without
the browser holding backend tokens.

It does not apply when the web app needs no backend identity (record nothing, or record only
aggregate server logs), or when visitors must sign in before using anything.

## Shape

```
browser ──httpOnly sealed cookie──▶ Next.js server (backend-for-frontend)
   │ queue of events                     │ visitorSession(): open cookie, create lazily, refresh
   └─ POST /api/events (batch, beacon) ─▶│ /api/events: check catalogue, cap, forward one batch
                                         ▼
                           backend: /auth/anonymous, /auth/refresh, /analytics-events
                           (client key for this app; edge rule keyed on it)
```

## Rules

```rule
id: PLAT-WEB-VISITOR-SESSION-BFF-01
statement: A visitor's backend tokens MUST be held by the web app's server in an httpOnly, Secure, SameSite=Lax cookie sealed with authenticated encryption (PLAT-WEB-STAFF-SESSION-COOKIE-01's sealing, a separate secret and cookie name), MUST NOT reach client JavaScript, and every backend call made for the visitor MUST go through one server-only helper that opens the cookie.
type: hard
scope: behavior
evidence: exercised
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-WEB-VISITOR-SESSION-BFF-01 — Keep the visitor's backend tokens in a sealed httpOnly cookie owned by the server, never in client JavaScript, and make every backend call for the visitor through one server-only helper.
```

```rule
id: PLAT-WEB-VISITOR-SESSION-LAZY-01
statement: The anonymous backend user MUST be created on the visitor's first recorded action (a Server Function or the events route), never on page view, prefetch or a request without the app's own origin; a request that cannot create one (backend down, throttled) MUST still let the visitor use the app and drop or keep the events locally, never block the page.
type: hard
scope: behavior
evidence: exercised
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-WEB-VISITOR-SESSION-LAZY-01 — Create the anonymous user on the first recorded action, not on page view, and never let a failure to create one block the app.
```

Bots and link previews view pages; they rarely act. Lazy creation keeps the user table to people who
did something, and keeps the backend's sign-up rate limit for real visitors.

```rule
id: PLAT-WEB-VISITOR-SESSION-KEY-01
statement: The web app MUST call the backend with its own client key, held only on the server, so the backend can tell its users apart (for example set an account type from the key) and the edge can exempt it from per-IP limits on anonymous sign-up and refresh; in exchange the app MUST enforce its own per-visitor limit on user creation and refresh (keyed on a trusted client address, PLAT-WEB-NEXT-APP-DEPLOY-CFIP-01), and the backend MAY cap creations per minute for that key.
type: hard
scope: behavior
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates PLAT-WEB-VISITOR-SESSION-KEY-01 — Call the backend with the app's own server-held client key, get the edge rule keyed on it, and enforce a per-visitor creation and refresh limit in the app.
```

All of a server-side app's backend calls come from its own address. An edge limit per IP on anonymous
sign-up then counts every visitor as one client and fails after a handful. The client key is what
lets the edge tell the app apart; the app's own limit replaces the per-IP one it skips.

```rule
id: PLAT-WEB-VISITOR-SESSION-REFRESH-01
statement: Refresh MUST happen inside the session helper at most once per request, and concurrent requests from one visitor MUST NOT each spend the same refresh token (single-flight per visitor within an instance, and treat a rotated-token rejection as "re-read the cookie once", not as a lost session); a refresh that finally fails MUST start a new anonymous user on the next recorded action rather than retry in a loop.
type: hard
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-WEB-VISITOR-SESSION-REFRESH-01 — Refresh once per request with single-flight per visitor, retry a rotated-token rejection once from the cookie, and start a new anonymous user rather than loop on failure.
```

A request cannot re-read its own cookie after a concurrent request rotated the token. The first
implementation (ampm-teacher) keeps a short per-instance map from a just-spent refresh token to its
replacement and sends one flush at a time from the browser; a race across instances still ends in a new
anonymous user, which the rule accepts.

A visitor who loses their identity costs a broken history line; a refresh loop costs the backend's
rate limit for everyone behind the same key.

```rule
id: PLAT-WEB-VISITOR-SESSION-EVENTS-01
statement: Visitor events MUST be named in a shared catalogue (the same contract package the backend and dashboard read) with a prefix of their own that never reuses another client's event names; the browser MUST queue them and flush in batches (on an interval and on page hide with `navigator.sendBeacon`) to the app's own events route; that route MUST drop names not in the catalogue, cap parameter count and size, strip free text, attach platform and version on the server, and forward one batch per flush.
type: hard
scope: behavior
evidence: exercised
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-WEB-VISITOR-SESSION-EVENTS-01 — Name visitor events in the shared catalogue with their own prefix, batch them in the browser, and check, cap and forward them through the app's own events route.
```

"Strip free text" can only be enforced by shape on the server (single-token values, a length cap,
enums pinned where the catalogue has them): the server cannot tell an id from a one-word entry. Values that
come from the URL need the same check.

The events route is a public POST endpoint. Same-origin checks (`Origin` or `Sec-Fetch-Site`) and the
per-visitor limit apply to it as to any Server Function.

```rule
id: PLAT-WEB-VISITOR-SESSION-NOTICE-01
statement: Before events are recorded in an environment open to the public, the app MUST link a privacy notice from every page that says what is recorded, why, for how long and how to ask for deletion; a first-visit banner is a project choice (MAY, and it MUST NOT block use), not required by this rule; the visitor's deletion handle (a short id derived from the user id) MUST be visible on that page.
type: hard
scope: behavior
evidence: exercised
enforced_by: [planner, reviewer]
violation_message: Violates PLAT-WEB-VISITOR-SESSION-NOTICE-01 — Link a privacy notice from every page before recording events in a public environment, with the visitor's deletion handle visible.
```

The legal basis is the project's decision, recorded in its decision log; this rule only makes sure the
visitor can see what was decided. Under POPIA (s18) a findable notice is enough; ampm-teacher dropped its
banner for that reason. Laws that require consent for non-essential cookies (the EU's ePrivacy rules) need more.

```rule
id: PLAT-WEB-VISITOR-SESSION-TEST-01
statement: The session helper and events route MUST have tests for: no cookie (no user created on page view, created on first action), a valid cookie, an expired access token that refreshes, two concurrent refreshes, a refresh that fails, a tampered cookie, the backend down at creation, an event outside the catalogue, oversized params, and the per-visitor limit.
type: hard
scope: testing
evidence: exercised
enforced_by: [executor, ci]
violation_message: Violates PLAT-WEB-VISITOR-SESSION-TEST-01 — Test the visitor session's creation, refresh, concurrency, tampering and failure cases, and the events route's catalogue, caps and limit.
```

## Joining up with accounts later

The anonymous user is the account-to-be: the backend's upgrade endpoint turns it into a named account
in place, so the history stays attached. When the visitor signs in to an account that already exists
instead, the history can only follow by an explicit merge on the server, offered to the visitor and
run by the session that holds the anonymous user; the web app never copies events itself.

## Retention

Anonymous users and their raw events need a retention period and a job that enforces it. If the data
feeds product decisions, roll it into aggregates without user ids before deleting it, so the decision
data survives the deletion.
