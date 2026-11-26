---
id: PLAT-BE-RESOURCE-ACCESS
type: guide
layer: platforms
platform: [backend]
architecture: backend-service
requires: [ARCH-BE, ARCH-BE-SERVICE, PLAT-BE-SECURITY, PLAT-BE-AUTHZ]
related: [ARCH-BE-CONTROLLER, ARCH-BE-ERROR, ARCH-BE-PAGINATION, ARCH-BE-READ-VIEWS, CORE-TESTING]
tags: [security, authorization, ownership, relationships, idor, row-level, tenant, entitlement, tier, personal-data, minors]
status: active
---

# Resource Access: Ownership, Relationships and Entitlements

Extends: `PLAT-BE-AUTHZ`, which decides what a staff member may do by permission code. This
document decides **which records** an ordinary user may read or change, and **which paid
features** they may use.

## When this applies

A backend whose users own records (their answers, their progress) and see some of other users'
records through a relationship: a teacher sees the attempts of learners in their class, a
parent sees a child's progress, a team member sees a shared document. It applies to every
endpoint that takes or returns such a record, and to every list of them.

## Model

| Question | Answered by | Source of truth |
|---|---|---|
| Who is calling? | Authentication (`PLAT-BE-SECURITY`) | The token |
| May staff do this? | Permission codes (`PLAT-BE-AUTHZ`) | Staff roles |
| May this user see this record? | An access rule per resource kind | The relationship tables (owner, class membership, assignment) |
| May this user use this feature? | An entitlement check | The user's or their organisation's plan, on the server |

## Rules

```rule
id: PLAT-BE-RA-SCOPE-01
statement: A lookup of a record a user owns MUST be scoped to the caller in the query itself (for example `findByIdAndUserId(id, callerId)`), with the caller's id taken from the token, never from a request parameter or body.
type: hard
scope: behavior
evidence: exercised
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-BE-RA-SCOPE-01 — Scope the query to the caller's id from the token; do not load by id alone or trust a user id sent by the client.
```

Exercised: ampm-backend's user activity repositories (`findByIdUserId`, `findByUserIdAndLessonId`).

```rule
id: PLAT-BE-RA-POLICY-01
statement: Access through a relationship (a teacher to a learner's attempt through a class and an assignment) MUST be decided by one access policy per resource kind, called from the service layer, which every endpoint touching that resource kind uses; a controller MUST NOT decide access, and the same relationship check MUST NOT be written twice.
type: hard
scope: structure
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates PLAT-BE-RA-POLICY-01 — Put the relationship check in one access policy for the resource kind and call it from the service layer.
```

The policy states the relationship in words a reviewer can check against the product decision,
for example: "a learner reads their own attempts; a teacher reads an attempt when its assignment
belongs to a class the teacher owns; nobody else". Staff access goes through `PLAT-BE-AUTHZ`
permission codes, explicitly, not as a hidden exception inside the policy.

```rule
id: PLAT-BE-RA-HIDE-01
statement: A record the caller may not see MUST get the same response as a record that does not exist (404 with the same body), so ids cannot be probed; 403 is used only when the caller may know the record exists but may not perform this action on it.
type: hard
scope: error-handling
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-BE-RA-HIDE-01 — Answer "not found" for records the caller may not see; keep 403 for actions on records the caller may know about.
```

```rule
id: PLAT-BE-RA-LIST-01
statement: A list endpoint MUST apply the access rule in the query, before paging and counting, never filter a page after loading it; totals and page sizes MUST describe only what the caller may see.
type: hard
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-BE-RA-LIST-01 — Filter by the access rule in the query before paging and counting.
```

```rule
id: PLAT-BE-RA-VIEW-01
statement: A view of one user's data shown to another user (a learner's results to their teacher) MUST use its own response type holding only the fields that relationship needs (a display name, not an email, device or account details), never the owner's own response type.
type: hard
scope: structure
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates PLAT-BE-RA-VIEW-01 — Give the cross-user view its own response type with only the fields the relationship needs.
```

Where the subjects may be minors, decide with the owner what the other party sees before the
endpoint is built, and record it in the project's decision log; the response type is where that
decision is enforced.

```rule
id: PLAT-BE-RA-ENTITLE-01
statement: A paid feature MUST be checked on the server by a feature code against the plan held on the server (the user's, or the organisation's that grants it), in the service layer, never from a tier or flag sent by the client; a refusal MUST return 403 with a stable error code the client maps to an upgrade prompt.
type: hard
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-BE-RA-ENTITLE-01 — Check the feature code against the server-held plan in the service layer and refuse with a stable 403 code.
```

Feature codes, not tier names, are what services check, so moving a feature between tiers is a
data change (the same reasoning as `PLAT-BE-AUTHZ-PERM-01`).

```rule
id: PLAT-BE-RA-CHANGE-01
statement: When a relationship ends (a learner leaves or is removed from a class), access MUST follow the rule recorded for that case (for example: the teacher keeps the attempts made for their assignments, sees nothing newer), and the rule MUST be written in the access policy, not left to whatever the joins happen to return.
type: hard
scope: behavior
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates PLAT-BE-RA-CHANGE-01 — Decide and encode what access remains when the relationship ends.
```

```rule
id: PLAT-BE-RA-TEST-01
statement: Every endpoint that takes or lists a user's records MUST have tests for the owner, a related user (allowed), an unrelated user of the same role (refused, as not found), an anonymous caller, a user whose relationship has ended, and a caller without the entitlement; list tests MUST assert unrelated rows are absent and counts exclude them.
type: hard
scope: testing
evidence: unproven
enforced_by: [executor, ci]
violation_message: Violates PLAT-BE-RA-TEST-01 — Test the owner, a related user, an unrelated user, an anonymous caller, an ended relationship and a missing entitlement, including list contents and counts.
```

The unrelated-user case is the one that catches the common bug: a teacher of class B reading class
A's results by changing an id.

## Violations

| Code smell | Rule |
|---|---|
| `repository.findById(id)` in a service for a user-owned record | `PLAT-BE-RA-SCOPE-01` |
| `request.userId` used to choose whose data to load | `PLAT-BE-RA-SCOPE-01` |
| `if (attempt.classId in teacher.classIds)` in a controller | `PLAT-BE-RA-POLICY-01` |
| 403 for another class's attempt id | `PLAT-BE-RA-HIDE-01` |
| `.filter { canSee(it) }` after `findAll(pageable)` | `PLAT-BE-RA-LIST-01` |
| The learner's own profile response returned to a teacher | `PLAT-BE-RA-VIEW-01` |
| `if (request.tier == "PLUS")` | `PLAT-BE-RA-ENTITLE-01` |
| Only the owner and the allowed user are tested | `PLAT-BE-RA-TEST-01` |
