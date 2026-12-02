---
id: PAT-ACTION-GATE
type: pattern
layer: pattern
platform: [all]
architecture: [all]
requires: [CORE-COUPLING, CORE-DI, PAT-OUTCOME]
related: [PAT-EXTENSION-POINTS, ARCH-PC-APP-VM, ARCH-PC-ERROR-FLOW, PLAT-BE-RESOURCE-ACCESS, PLAT-WEB-STATE]
tags: [gate, prompt, consent, terms, acceptance, app-wide, dialog, scaffold, legal, suspend]
status: active
---

# Action Gate (an action waits for an app-wide decision)

## Statement

When an action may only go ahead after the user decides something that is not part of the
screen they are on (accepts terms, acknowledges a privacy notice, gives or refuses consent),
the feature asks a **gate** before the action and waits for its answer. The gate decides
whether a prompt is needed, queues it in **one app-scoped prompt queue**, and **one host in the
app shell** renders it. The server checks the same requirement again and refuses the action
with a stable error when it is missing; the client routes that error back to the same gate.

## Rationale

The naive shapes both fail as the number of gated actions grows:

- **Every screen listens** for "is there something to accept?" and draws its own dialog. Each new
  document edits every screen that might need it, screens that forget it let the action through,
  and two screens can show the same dialog at once.
- **One app-level view model owns the documents** and every feature reaches into it. Feature
  state leaks into the shell, and the shell starts to know every feature's rules.

A gate turns both into one call per gated action. Features stay ignorant of documents,
versions and dialogs; the shell stays a layout with app-wide hosts (as it already hosts the
snackbar); and the server, which records the decision, is the only authority on whether the
action is allowed.

## Shape

```
Feature ViewModel / UseCase
   │  result = gate.require(requirement, context)      ← suspends
   ▼
Gate (domain port, app-scoped implementation)
   │  asks the source of truth: is a current decision recorded?
   │  no → enqueue Prompt(id, kind, payload) and await its answer
   ▼
PromptQueue (app-scoped, one prompt visible at a time)
   ▼
PromptHost (one composable / component in the app shell)
   │  renders the prompt for its kind, sends the user's decision back
   ▼
Gate records the decision on the server, resumes the caller with the result
```

The result is a closed set, returned as a value (not thrown): **Granted** (go ahead),
**Declined** (the user said no: close this feature only), **Unavailable** (could not check or
record, e.g. offline: treat like any other failure of the action).

## Rules

```rule
id: PAT-GATE-01
statement: A feature MUST obtain an app-wide decision (terms, notices, consent) by calling a gate port before the gated action and acting on its result; it MUST NOT observe the list of documents, compare versions, or render the prompt itself.
type: hard
scope: structure
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates PAT-GATE-01 — Call the gate before the action and act on Granted/Declined/Unavailable; move document lookup and the dialog out of the feature.
```

The gate's port lives in a shared core module and takes a stable requirement id (e.g.
`school.join`) plus an optional context (e.g. the school id). Adding a gated action is one call
in that feature; adding a new document is data, not code.

```rule
id: PAT-GATE-02
statement: Prompts MUST go through one app-scoped prompt queue that shows at most one prompt at a time, de-duplicates by prompt id, and is rendered by exactly one host in the app shell; the queue MUST NOT be scoped to a screen, a navigation graph or a composable.
type: hard
scope: structure
evidence: unproven
enforced_by: [reviewer]
violation_message: Violates PAT-GATE-02 — Use the single app-scoped prompt queue and its shell host; do not create per-screen prompt state.
```

App scope keeps a prompt alive across configuration changes and screen changes; one host keeps
two prompts from stacking.

```rule
id: PAT-GATE-03
statement: The gate MUST return a closed result (Granted, Declined, Unavailable) as a value; a user's refusal MUST NOT be thrown as an exception, and Declined MUST close only the gated feature, never the app.
type: hard
scope: return-type
evidence: unproven
enforced_by: [reviewer]
violation_message: Violates PAT-GATE-03 — Return Declined as a value and close only this feature; exceptions are for failures, not for a user's choice.
```

```rule
id: PAT-GATE-04
statement: When the coroutine or promise waiting on the gate is cancelled, its prompt MUST be withdrawn from the queue unless another waiter still needs it; a prompt MUST NOT outlive all of its waiters.
type: hard
scope: behavior
evidence: unproven
enforced_by: [reviewer, ci]
violation_message: Violates PAT-GATE-04 — Withdraw the prompt when its last waiter is cancelled (e.g. the user left the screen).
```

```rule
id: PAT-GATE-05
statement: The server MUST check the same requirement on the gated endpoint and refuse a missing decision with one stable error code that names the requirement; when the refused user is the one who decides, the client MUST map that error to the gate and, if Granted, retry the action once.
type: hard
scope: error-handling
evidence: exercised
enforced_by: [planner, reviewer]
violation_message: Violates PAT-GATE-05 — Enforce the requirement on the server with its error code, and route that error to the gate on the client.
```

```rule
id: PAT-GATE-09
statement: When an action by one user (an approver) depends on another user's decision (the subject's), the server MUST refuse the approver with the same requirement error, the approver's client MUST show the subject's status instead of a prompt (the approver cannot decide for them), and every list the approver acts from MUST carry that status so the action can be disabled before it is tried.
type: hard
scope: behavior
evidence: exercised
enforced_by: [planner, reviewer]
violation_message: Violates PAT-GATE-09 — Show the subject's decision status to the approver and disable the action; never prompt the approver to accept on someone else's behalf.
```

Exercised: ampm-backend's legal module (2026-12-02). A coordinator approving a learner's school join is
refused until the learner accepts the school's notice; the school and class member views carry
`noticeStatus` (accepted, declined, pending) so the portal shows "hasn't accepted" and the coordinator
can speak to the parent. The learner's join request itself is not gated: the requirement guards the
approval, so the request (and the approver's view of it) exists before the decision.

The client-side call is for a good experience; the server check is the guarantee. A feature that
forgets the gate still ends correct: the server refuses, the error routes to the gate, the
user decides, the action is retried. On mobile the mapping uses the error flow's existing custom
action (ARCH-PC-ERROR-FLOW: the domain exception's primary action names the requirement); on the
web, the API client recognises the code.

```rule
id: PAT-GATE-06
statement: Decisions MUST be recorded on the server as append-only evidence (who, which requirement and version, decision, context, client version, time); a client MAY cache a Granted decision for display but MUST ask the server (directly or through the gated endpoint) before treating an action as allowed.
type: hard
scope: behavior
evidence: unproven
enforced_by: [reviewer]
violation_message: Violates PAT-GATE-06 — Record the decision on the server as evidence; a device-only flag is not proof of acceptance.
```

```rule
id: PAT-GATE-07
statement: While there is one kind of prompt it SHOULD be a single prompt type rendered directly; when a second kind is added, prompt kinds MUST become an extension point (PAT-EXT-01): one renderer per kind found by kind id, and the host MUST NOT branch on the kind.
type: soft
scope: structure
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates PAT-GATE-07 — Register a renderer per prompt kind; the host looks it up by id.
```

```rule
id: PAT-GATE-08
statement: The gate MUST NOT be used for navigation, onboarding steps, errors or marketing messages; it is only for decisions an action depends on.
type: hard
scope: structure
evidence: unproven
enforced_by: [reviewer]
violation_message: Violates PAT-GATE-08 — Use navigation, the error flow or app messages instead; the gate is for decisions an action depends on.
```

## New versions outside an action

Some decisions are asked again when a new version appears, not before an action. These are
checked **once, at app level** (on start and when the app returns to the foreground), and the
pending ones go through the same queue and host. Screens do nothing for them.

## Platform notes

### Mobile (Kotlin Multiplatform, pragmatic-clean)

- **Port:** an interface in a core module (`suspend fun require(requirement, context): GateResult`),
  bound once in Koin as a `single`; the implementation and the queue are `single`s too.
- **Host:** one composable in the app shell (beside the `SnackbarHost`, ARCH-PC-APP-VM) collects the
  queue's current prompt as state and renders the prompt; it is not a feature and holds no feature
  rules. The Compose `AppState` does not own the queue: view models and use cases cannot wait on a
  Compose state holder.
- **Callers:** the view model calls the gate inside its action (it suspends in `viewModelScope`, so
  leaving the screen cancels the wait: PAT-GATE-04), then calls the use case only on Granted.
- **Server error:** the data source translates the server's requirement code into a domain
  exception whose primary action is the error flow's custom action carrying the requirement id;
  the view model's error handling calls the gate and retries once on Granted.

### Web (React / Next.js)

- One provider in the root layout owns the queue and renders the host; a hook returns a function
  that resolves to the result. Anything it needs from the server is read after load, never during
  the layout's request.
- The API client recognises the requirement error and calls the same function before one retry.

### Backend

- One policy per requirement, called by the gated endpoints in the resource-access layer
  (PLAT-BE-RESOURCE-ACCESS); a missing decision is a 403 with the requirement's error code.
- Documents are versioned and immutable once published; a decision row is never updated, only
  added (a withdrawal is a new row).

## Anti-patterns

| Anti-pattern | Why it fails |
|---|---|
| Each screen checks "anything to accept?" and draws a dialog | Every new document edits every screen; forgotten screens let actions through |
| The app-level view model holds documents and features read them | Feature rules leak into the shell |
| A device-only "accepted" flag | Not evidence; lost on reinstall; can't be shown to a school |
| Throwing on Declined | A user's choice is not a failure; error UI appears for a normal outcome |
| A prompt kept after the user left the action | A dialog appears for an action nobody is doing any more |

## Exercised

Not yet. Precedent: ampm-kmp's referral competition rules acceptance (a per-feature dialog,
`RulesAcceptanceDialog`, and `campaign_acceptance` rows per rules version on the backend, with the
"18 or older, or a parent or guardian agrees" tick). That feature-local version is what this pattern generalises; the first users are the
learner privacy notice on joining a school or class and the coordinator's acknowledgement
(ampm-kmp `plan/active/legal-acceptance.md`).
