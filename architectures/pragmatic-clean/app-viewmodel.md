---
id: ARCH-PC-APP-VM
type: guide
layer: architecture
platform: [mobile]
architecture: [pragmatic-clean]
requires: [ARCH-PC-VIEWMODEL, ARCH-PC-VIEW, PLAT-MOB-KOIN]
related: [PLAT-MOB-NAV, PLAT-MOB-COMPOSE, ARCH-PC-COMPOSITION, PAT-ACTION-GATE]
tags: [viewmodel, app-viewmodel, scaffold, app-state, top-bar, bottom-bar, snackbar, global-state, prompt-host, gate]
status: active
---

# App-Level State and the App Shell

## What belongs at app level

The app shell (the scaffold around the navigation host) owns only what every screen shares:

- **Scaffold slots:** the top bar, the floating action button, bottom bar visibility.
- **App-wide hosts:** the snackbar host, and the prompt host of PAT-ACTION-GATE.
- **App-wide state:** the signed-in session and connectivity, read from their own sources
  (they are not copied into the shell).

Nothing that belongs to one feature: no feature's lists, rules, documents or flags.

```rule
id: ARCH-PC-APPVM-01
statement: App-level state MUST hold only scaffold slots, app-wide hosts and app-wide session or connectivity state; a feature's data, rules or flags MUST NOT be stored in it.
type: hard
scope: structure
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-PC-APPVM-01 — Keep feature state in the feature's ViewModel; the shell only hosts slots and app-wide hosts.
```

Exercised: ampm-kmp's `AppState` (`core/designsystem/.../data/AppState.kt`) holds the nav controller,
the snackbar host state, and the top bar, FAB and bottom-bar slots, and nothing feature-specific.

## Two kinds of app-level holder

| Holder | Lives in | Who uses it | Example |
|---|---|---|---|
| **UI state holder** (`AppState`) | Compose, `remember`ed once at the app root | Composables: screens set slots, the scaffold reads them | top bar, FAB, bottom bar, snackbar host state |
| **App-scoped services** | Koin `single`s | ViewModels and use cases, and the shell's hosts | the session, connectivity, the prompt queue and gate |

A ViewModel or use case MUST NOT depend on the Compose `AppState`: it cannot be injected, and
it dies with the composition. Anything a ViewModel must wait on (a prompt's answer) is an
app-scoped service; the shell's host bridges it to the UI.

```rule
id: ARCH-PC-APPVM-02
statement: ViewModels and use cases MUST NOT reference the Compose app state holder; app-wide behaviour they need (session, connectivity, prompts) MUST be an app-scoped service injected by DI, with a host in the shell rendering it.
type: hard
scope: di
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-PC-APPVM-02 — Inject an app-scoped service instead of passing AppState into a ViewModel.
```

## The AppState contract

- Created once with `rememberAppState()` at the app root and passed to the scaffold and the
  navigation host; navigation graph builders pass it on to the screens that set slots.
- Scoped to the app (activity / window), never to a navigation graph: slots must survive moving
  between graphs, and a graph-scoped holder would reset them.
- Exposes slots as Compose `State` (read by the scaffold) and setters (called by screens).

## Slots: the ownership token

A screen claims the top bar (or FAB) with `setTopBar { … }`, which returns a token, and releases
it in `onDispose` with `clearTopBar(token)`. The clear only takes effect if no other screen has
claimed the slot since, so a departing screen cannot clear the bar the arriving screen just set.

```rule
id: ARCH-PC-APPVM-03
statement: A screen that sets a scaffold slot MUST keep the token returned by the setter and clear the slot only with that token in a DisposableEffect's onDispose; it MUST NOT call the token-less clear from a screen.
type: hard
scope: behavior
evidence: exercised
enforced_by: [reviewer]
violation_message: Violates ARCH-PC-APPVM-03 — Keep the token from setTopBar/setFab and clear with it in onDispose.
```

Exercised: screens in `feature/classroom` use `val token = appState.setTopBar { … }` and
`onDispose { appState.clearTopBar(token) }`. A screen that sets a slot with an empty `onDispose`
leaves its bar on every later screen that sets none (found in ampm-kmp's Home top bar, 2026-11-30).
Both found violations (Home's empty `onDispose`, `WatchScreen`'s token-less clear) were fixed on 2026-12-02;
to hide the bar, a screen claims an empty one (`setTopBar(null)`) and keeps the token. Navigation code that clears
the bar just before navigating away is not a screen and is outside this rule.

**Bottom bar:** visibility is state set on entering a destination, not something to undo on leave:
use `LaunchedEffect(Unit) { appState.setShowBottomBar(…) }` per destination. Each destination states
its own visibility, so no cleanup is needed and order of enter/leave does not matter.

## App-wide hosts

The scaffold renders each app-wide host once:

- **Snackbar:** `SnackbarHost(appState.snackbarHostState)`; screens call `appState.showSnackbar(…)`.
- **Prompt host (PAT-ACTION-GATE):** one composable beside the snackbar host that collects the
  app-scoped prompt queue's current prompt and renders it. The queue and the gate are Koin `single`s;
  ViewModels call the gate, never the host.

```rule
id: ARCH-PC-APPVM-04
statement: Each app-wide host (snackbar, prompt host) MUST be rendered exactly once, by the app shell; features MUST NOT render their own copy of an app-wide host.
type: hard
scope: structure
evidence: unproven
enforced_by: [reviewer]
violation_message: Violates ARCH-PC-APPVM-04 — Render app-wide hosts only in the shell; features use the shared host.
```

Screens that keep a local `SnackbarHostState` for a message only they show are allowed; it is a
screen's own component, not a second app-wide host.

## What not to do

- Store a feature's state in the app state "because two screens need it": share it through the
  feature's repository instead.
- Pass the `NavController` or `AppState` into a ViewModel.
- Clear a slot with an empty `onDispose` or without the token.
- Draw an app-wide prompt (terms, notices, consent) inside a feature screen.
