---
id: PLAT-WEB-STAFF-SESSION
type: guide
layer: platforms
platform: [web]
architecture: [web-app]
runtime: [server]
requires: [ARCH-WEB-APP, PLAT-WEB-NEXT-APP, PLAT-WEB-HTTP, PLAT-BE-AUTHZ]
related: [ARCH-WEB-APP-COMPOSITION, ARCH-WEB-APP-ERR-FLOW, PLAT-WEB-A11Y, QG-WEB-TESTING]
tags: [auth, session, staff, admin, cookies, proxy, permissions, sign-in, nextjs, server-actions, environments]
status: active
---

# Staff Sessions in a Server-Runtime Web App

Extends: `PLAT-WEB-HTTP`, whose `PLAT-WEB-HTTP-AUTH-01` reads the staff token from "the
server-side session" without defining it. This document defines that session.

## When this applies

An internal `server`-runtime web app (an admin or analytics dashboard) whose users are staff of
a backend that already owns identity and permissions (`PLAT-BE-AUTHZ`). The web app signs staff
in *through that backend* and enforces the same permissions. It does not get its own user store
or role table.

## Shape

```
browser ──cookie (httpOnly, encrypted session id or sealed tokens)──▶ Next.js server
                                                                   │  proxy.ts: cookie-only check, redirect to /sign-in
                                                                   │  every page/action/route: verifySession() + requirePermission()
                                                                   ▼
                                                     backend: sign-in, refresh, GET /v1/admin/me
```

Two variants:

- **Token session** (the default, and what most rules below describe): the web app calls the
  backend on the staff member's behalf after sign-in, so it keeps their tokens, sealed in the
  cookie or behind an opaque id in a server-side store.
- **Cookie-only session** (see below): the web app needs the backend only to decide who may sign
  in, and never calls it for them afterwards. It keeps no token and no store; the cookie is the
  whole session.

## Rules

```rule
id: PLAT-WEB-STAFF-SESSION-STORE-01
statement: Backend tokens MUST live only on the server side of the web app: in an httpOnly, Secure, SameSite=Lax cookie that is encrypted (sealed) or holds an opaque id for a server-side store; they MUST NOT be readable by client JavaScript, put in local storage, or passed to Client Components as props.
type: hard
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-WEB-STAFF-SESSION-STORE-01 — Backend tokens MUST live only on the server side of the web app: in an httpOnly, Secure, SameSite=Lax cookie that is encrypted (sealed) or holds an opaque id for a server-side store; they MUST NOT be readable by client JavaScript, put in local storage, or passed to Client Components as props.
```

```rule
id: PLAT-WEB-STAFF-SESSION-VERIFY-01
statement: Every Server Component that renders protected data, every Server Function and every Route Handler MUST verify the session and the specific permission itself (through one data-access helper such as `requirePermission('analytics.read')`); a check in proxy.ts is only an early, cookie-only redirect (PLAT-WEB-NEXT-MW-01) and MUST NOT be the only check.
type: hard
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer, ci]
violation_message: Violates PLAT-WEB-STAFF-SESSION-VERIFY-01 — Every Server Component that renders protected data, every Server Function and every Route Handler MUST verify the session and the specific permission itself (through one data-access helper such as `requirePermission('analytics.read')`); a check in proxy.ts is only an early, cookie-only redirect (PLAT-WEB-NEXT-MW-01) and MUST NOT be the only check.
```

From Next.js 16, `middleware.ts` is `proxy.ts`. Its own documentation warns that a matcher
change or a moved Server Function silently loses proxy coverage. Server Functions are public
POST endpoints, so each one checks for itself. A test that lists every Server Function and Route
Handler and asserts it calls the helper turns a forgotten check into a red build. The proxy
itself can be unit tested (`PLAT-WEB-NEXT`, `quality-gates/web-testing.md`).

`unauthorized()` and `forbidden()` from `next/navigation` are experimental in 16.3 and 16.4: they
work only with `experimental.authInterrupts: true` in `next.config.ts`, and render
`unauthorized.tsx` and `forbidden.tsx`. Without the flag, the helper redirects to sign-in and
renders the forbidden page itself (a Route Handler answers 401 or 403).

```typescript
// server/auth/dal.ts (server-only)
export const requirePermission = cache(async (permission: StaffPermission) => {
  const session = await verifySession()          // unauthorized() if none or expired
  const me = await staffMe(session)              // GET /v1/admin/me, cached briefly per environment
  if (!me.permissions.includes(permission)) forbidden()
  return me
})
```

```rule
id: PLAT-WEB-STAFF-SESSION-PERM-01
statement: Permissions MUST come from the backend's "who am I" endpoint (cached for at most about a minute, per environment; in a cookie-only session, read once at sign-in under PLAT-WEB-STAFF-SESSION-COOKIE-01), never from a role or permission list kept in the web app; the UI MAY hide what the user cannot do, but hiding is never the enforcement.
type: hard
scope: behavior
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates PLAT-WEB-STAFF-SESSION-PERM-01 — Permissions MUST come from the backend's "who am I" endpoint (cached for at most about a minute, per environment; in a cookie-only session, read once at sign-in under PLAT-WEB-STAFF-SESSION-COOKIE-01), never from a role or permission list kept in the web app; the UI MAY hide what the user cannot do, but hiding is never the enforcement.
```

```rule
id: PLAT-WEB-STAFF-SESSION-ENV-01
statement: When one build talks to several backend environments (ARCH-WEB-APP-COMPOSE-ENV-01), each environment MUST have its own session (its own cookie and tokens, obtained by signing in to that environment), and switching to an environment without a session MUST lead to that environment's sign-in, never reuse another environment's tokens.
type: hard
scope: behavior
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates PLAT-WEB-STAFF-SESSION-ENV-01 — When one build talks to several backend environments (ARCH-WEB-APP-COMPOSE-ENV-01), each environment MUST have its own session (its own cookie and tokens, obtained by signing in to that environment), and switching to an environment without a session MUST lead to that environment's sign-in, never reuse another environment's tokens.
```

Development and production are separate identity stores. A development token sent to
production is at best rejected, and at worst identifies a different account.

```rule
id: PLAT-WEB-STAFF-SESSION-REFRESH-01
statement: Token refresh MUST happen on the server inside the session helper, at most once per request even when several fetches need the token, and a failed refresh MUST end the session (clear the cookie, send to sign-in) rather than retry in a loop.
type: hard
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-WEB-STAFF-SESSION-REFRESH-01 — Token refresh MUST happen on the server inside the session helper, at most once per request even when several fetches need the token, and a failed refresh MUST end the session (clear the cookie, send to sign-in) rather than retry in a loop.
```

```rule
id: PLAT-WEB-STAFF-SESSION-OUT-01
statement: Sign-out MUST revoke the refresh token at the backend and clear the session cookie for the environment, and a response from the backend saying the caller is no longer staff (or no longer has a permission) MUST take effect on the next request, not at the next sign-in; a cookie-only session, which keeps no token, revokes it at sign-in and takes a removal into account at expiry (PLAT-WEB-STAFF-SESSION-COOKIE-01).
type: hard
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-WEB-STAFF-SESSION-OUT-01 — Sign-out MUST revoke the refresh token at the backend and clear the session cookie for the environment, and a response from the backend saying the caller is no longer staff (or no longer has a permission) MUST take effect on the next request, not at the next sign-in; a cookie-only session, which keeps no token, revokes it at sign-in and takes a removal into account at expiry (PLAT-WEB-STAFF-SESSION-COOKIE-01).
```

```rule
id: PLAT-WEB-STAFF-SESSION-STATUS-01
statement: No session MUST produce the unauthorized state (sign-in) and a session without the needed permission MUST produce the forbidden state (a clear "you don't have access to this" page naming the missing capability); the two MUST NOT be conflated.
type: hard
scope: error-handling
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-WEB-STAFF-SESSION-STATUS-01 — No session MUST produce the unauthorized state (sign-in) and a session without the needed permission MUST produce the forbidden state (a clear "you don't have access to this" page naming the missing capability); the two MUST NOT be conflated.
```

```rule
id: PLAT-WEB-STAFF-SESSION-TEST-01
statement: Protected pages, Server Functions and Route Handlers MUST have tests for no session, an expired session that refreshes, an expired session whose refresh fails, a session without the permission, and a session with it; a cookie-only session replaces the two refresh cases with an expired cookie and a tampered or wrongly keyed cookie.
type: hard
scope: testing
evidence: unproven
enforced_by: [executor, ci]
violation_message: Violates PLAT-WEB-STAFF-SESSION-TEST-01 — Protected pages, Server Functions and Route Handlers MUST have tests for no session, an expired session that refreshes, an expired session whose refresh fails, a session without the permission, and a session with it; a cookie-only session replaces the two refresh cases with an expired cookie and a tampered or wrongly keyed cookie.
```

## Cookie-only session

For an app that asks the backend one question, "may this person in?", and is then
self-contained (its data is baked into the image or comes from a source that does not act as
the user). Sign-in is a Server Action that:

1. posts the credentials to the backend's sign-in endpoint and calls its "who am I" endpoint
   with the returned access token;
2. lets the person in only if the needed permission is listed (`PLAT-WEB-STAFF-SESSION-PERM-01`);
3. revokes the refresh token straight away, whatever the outcome (the app will never use it);
4. sets one cookie holding a sealed `{ subject, expiresAt }`, and returns only a message, never a
   token.

```rule
id: PLAT-WEB-STAFF-SESSION-COOKIE-01
statement: A cookie-only staff session (no server-side store, no backend token kept) MUST seal its payload with authenticated encryption under a key derived from a secret of at least 32 bytes held in a secret manager, MUST carry its expiry inside the sealed payload and treat an expired, tampered or unopenable cookie as no session, MUST hold only the identity and the expiry, MUST have a lifetime no longer than the project accepts a removed staff member keeping access, and MUST fail closed (refuse every request) when the secret is missing or too short.
type: hard
scope: behavior
evidence: exercised
enforced_by: [planner, executor, reviewer]
violation_message: Violates PLAT-WEB-STAFF-SESSION-COOKIE-01 — A cookie-only staff session (no server-side store, no backend token kept) MUST seal its payload with authenticated encryption under a key derived from a secret of at least 32 bytes held in a secret manager, MUST carry its expiry inside the sealed payload and treat an expired, tampered or unopenable cookie as no session, MUST hold only the identity and the expiry, MUST have a lifetime no longer than the project accepts a removed staff member keeping access, and MUST fail closed (refuse every request) when the secret is missing or too short.
```

```typescript
// server/auth/session.ts: AES-256-GCM, key from HKDF(SESSION_SECRET); Node's crypto, so it also runs in proxy.ts
export function sealSession(secret: string, s: { subject: string; expiresAt: number }): string   // 'v1.<iv>.<ciphertext+tag>'
export function openSession(secret: string, value: string | undefined, now = Date.now()): Session | null
//   null when absent, wrong version, failed tag check, unparseable, or expiresAt <= now
```

- **Encrypt, not only sign.** An HMAC-signed cookie is readable by anyone holding it, and the
  identity (an email) is personal data. AES-GCM gives secrecy and the tamper check in one step;
  bind a fixed associated-data string and a version prefix so the format can change later.
- **Expiry inside the seal.** The cookie's `Max-Age` is a hint to the browser; a copied cookie
  ignores it. `openSession` compares the sealed `expiresAt` with the clock.
- **What it gives up.** No store means no per-session revocation: sign-out deletes the cookie
  (a `POST` Route Handler, so a link or a prefetch cannot sign anyone out), but a copy stays valid
  until it expires, and a staff member removed at the backend keeps access until then. That is
  the lifetime limit in the rule: hours, not weeks. Rotating the secret ends every session at once
  (keep the previous key for opening only if a rotation must not sign everyone out).
- **What it gains.** Nothing to share between instances, so it works unchanged on a
  multi-instance, scale-to-zero host, and no refresh logic (`PLAT-WEB-STAFF-SESSION-REFRESH-01`
  does not apply).
- **Same checks as the token variant.** `proxy.ts` may open the cookie for an early redirect; every
  protected page, Server Function and Route Handler opens it again
  (`PLAT-WEB-STAFF-SESSION-VERIFY-01`). Validate the post-sign-in return path as a same-site path
  (starts with `/`, not `//` or `/\`).
- **Gated by configuration.** Where one image runs with and without sign-in (an open production
  build and a gated preview), a single switch turns sign-in on; with it on, a missing setting
  answers 503 for every request rather than letting requests through.

Move to the token variant as soon as the app needs to call the backend for the user, or needs
removals to take effect before the cookie expires.

## Violations

| Code smell | Rule |
|---|---|
| `localStorage.setItem('token', ...)`, or a token prop on a Client Component | `PLAT-WEB-STAFF-SESSION-STORE-01` |
| An auth check only in `proxy.ts` | `PLAT-WEB-STAFF-SESSION-VERIFY-01` |
| `const ADMINS = ['me@example.com']` in the web app | `PLAT-WEB-STAFF-SESSION-PERM-01` |
| One `session` cookie used for both the dev and prod backends | `PLAT-WEB-STAFF-SESSION-ENV-01` |
| Three parallel fetches each refreshing the token | `PLAT-WEB-STAFF-SESSION-REFRESH-01` |
| A redirect to sign-in when the user lacks a permission | `PLAT-WEB-STAFF-SESSION-STATUS-01` |
| A cookie-only session signed but not encrypted, a 30-day lifetime, or a missing secret that lets requests through | `PLAT-WEB-STAFF-SESSION-COOKIE-01` |

## Changes

- 2026-11-24: added the cookie-only variant and `PLAT-WEB-STAFF-SESSION-COOKIE-01`. `PLAT-WEB-STAFF-SESSION-PERM-01`, `-OUT-01` and `-TEST-01` now say what they mean for that variant; `PLAT-WEB-STAFF-SESSION-VERIFY-01` points to the corrected `PLAT-WEB-NEXT-MW-01`, which no longer contradicts it. Noted that `unauthorized()`/`forbidden()` need `experimental.authInterrupts`.
