---
id: PLAT-BE-PUSH
type: guide
layer: platforms
platform: [backend]
architecture: backend-service
requires: [ARCH-BE, ARCH-BE-SERVICE, PLAT-BE-SECURITY]
related: [PLAT-BE-SCHEDULED-JOBS, PLAT-BE-RESOURCE-ACCESS, PLAT-MOB-NOTIF, PLAT-MOB-FIREBASE, CORE-TESTING]
tags: [push, notifications, fcm, firebase-cloud-messaging, apns, device-tokens, reminders, deep-links]
status: active
---

# Push Notifications Sent by the Backend

The device side (permission, channels, showing a message, opening a deep link) is in
`PLAT-MOB-NOTIF`. This document covers what the backend owns: device tokens, deciding what to
send, and sending it through Firebase Cloud Messaging (FCM, which also delivers to iOS through
APNs).

## When this applies

The backend sends a message to particular users because of something that happened (homework was
set) or a time arriving (it is due tomorrow). Broadcasts typed into the Firebase console are not
covered.

## Rules

```rule
id: PLAT-BE-PUSH-TOKEN-01
statement: Device tokens MUST be stored per user and device (user id, device id, platform, token, app version, last seen), registered by an authenticated call from the app on sign-in and whenever the platform issues a new token, replaced on change, removed on sign-out, and deleted when FCM reports them unregistered or invalid.
type: hard
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-BE-PUSH-TOKEN-01 — Store tokens per user and device, register and replace them from the app, remove them on sign-out, and delete tokens FCM reports as invalid.
```

```rule
id: PLAT-BE-PUSH-PORT-01
statement: Services MUST send through one notification port (an interface such as `PushSender`) with an FCM adapter behind it, MUST NOT call the Firebase SDK directly, and the adapter MUST be replaceable by a recording fake in tests.
type: hard
scope: structure
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-BE-PUSH-PORT-01 — Send through one notification port with an FCM adapter, never the SDK from a service.
```

```rule
id: PLAT-BE-PUSH-PAYLOAD-01
statement: A push payload MUST carry a notification kind from a shared list, the text to show, and a deep link to the thing it is about, and MUST NOT carry personal data beyond what the recipient may see (PLAT-BE-RESOURCE-ACCESS), since it is shown on a lock screen; the app MUST be able to show it without a further request.
type: hard
scope: behavior
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates PLAT-BE-PUSH-PAYLOAD-01 — Send a known kind, the text and a deep link, and nothing the recipient may not see on a lock screen.
```

```rule
id: PLAT-BE-PUSH-ONCE-01
statement: Each notification MUST be recorded with a key of (kind, subject id, recipient) before it is sent, and a send whose key exists MUST be skipped, so retries and repeated triggers do not send twice; a send that fails transiently MUST be retried with backoff and then given up and logged.
type: hard
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-BE-PUSH-ONCE-01 — Record (kind, subject, recipient) before sending and skip repeats; retry transient failures with a limit.
```

```rule
id: PLAT-BE-PUSH-EVENT-01
statement: A notification caused by a change (homework set) MUST be sent after the change commits (an after-commit hook or an outbox table read by a sender), never inside the transaction that makes the change; a notification caused by time (due tomorrow) MUST be sent by a scheduled job under PLAT-BE-SCHEDULED-JOBS.
type: hard
scope: behavior
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates PLAT-BE-PUSH-EVENT-01 — Send change-driven notifications after commit and time-driven ones from a scheduled job.
```

```rule
id: PLAT-BE-PUSH-PREFS-01
statement: Each notification kind MUST be one the user can turn off, the backend MUST check that preference before sending, and quiet hours or a daily cap MUST be applied where the kind is not urgent.
type: soft
scope: behavior
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates PLAT-BE-PUSH-PREFS-01 — Check the user's preference for the kind before sending, and respect quiet hours or a cap for non-urgent kinds.
```

```rule
id: PLAT-BE-PUSH-TEST-01
statement: Push sending MUST have tests with the fake sender for: the right recipients only, no send for a user who turned the kind off, no second send for the same key, an invalid token removed, and no send when the triggering change rolls back.
type: hard
scope: testing
evidence: unproven
enforced_by: [executor, ci]
violation_message: Violates PLAT-BE-PUSH-TEST-01 — Test recipients, preferences, de-duplication, invalid-token removal and rollback with the fake sender.
```

## Violations

| Code smell | Rule |
|---|---|
| One `fcm_token` column on the user table | `PLAT-BE-PUSH-TOKEN-01` |
| `FirebaseMessaging.getInstance().send(…)` in an assignment service | `PLAT-BE-PUSH-PORT-01` |
| "Thabo scored 23% on the test" in a payload to a parent group | `PLAT-BE-PUSH-PAYLOAD-01` |
| A reminder sent again on every scheduler retry | `PLAT-BE-PUSH-ONCE-01` |
| `send()` called before `save()` commits | `PLAT-BE-PUSH-EVENT-01` |
