---
id: PLAT-BE-AUTHZ
type: guide
layer: platforms
platform: [backend]
architecture: backend-service
requires: [ARCH-BE, ARCH-BE-CONTROLLER, PLAT-BE-SECURITY]
related: [ARCH-BE-SERVICE, ARCH-BE-ERROR, CORE-TESTING]
tags: [security, authorization, permissions, roles, rbac, staff, admin, method-security, preauthorize, bootstrap]
status: active
---

# Permission-Based Authorization

Extends: `PLAT-BE-SECURITY` (which covers *who* the caller is) with *what the caller may do*.

## When this applies

A backend has a protected area that only some authenticated callers may use, and different
callers may do different things there. Typical cases are an internal staff or admin API
next to a public app API, or an operator tool where some people read and others also edit.
It does not apply when every authenticated caller may do everything their token allows; a
plain `authenticated()` rule is enough there.

## Model

Two concepts, kept apart:

| Concept | Lives in | Changes by |
|---|---|---|
| **Permission**: one capability, such as `analytics.read` or `content.portal.write` | Code: a fixed list of string codes, shared with clients through the contracts package | A release |
| **Role**: a named set of permissions, such as "Viewer" or "Content assistant" | Data: role and role-permission tables | An administrator, at runtime |

Endpoints check **permissions**, never role names. Adding a role, or changing what a role may
do, is then a data change that needs no deploy, and no endpoint needs to know which roles
exist. A small number of **system roles** (for example an owner with every permission and a
read-only viewer) are seeded by migration and cannot be edited or deleted.

```
permissions        code PK, description                      -- seeded from the code list
roles              id, name UNIQUE, description, is_system
role_permissions   role_id, permission_code                  -- PK both
members            user_id PK, role_id, is_active, granted_by, granted_at
```

One role per member is the simple default. When someone needs a combination, create a role
holding that combination. Move to a member-roles join table only when combinations multiply.

## Rules

```rule
id: PLAT-BE-AUTHZ-PERM-01
statement: Endpoints MUST authorize by permission code, never by role name; permission codes MUST be a fixed list defined in code (and shared with clients through the contracts package), and roles MUST be data mapping to those codes.
type: hard
scope: structure
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates PLAT-BE-AUTHZ-PERM-01 — Endpoints MUST authorize by permission code, never by role name; permission codes MUST be a fixed list defined in code (and shared with clients through the contracts package), and roles MUST be data mapping to those codes.
```

A check such as `hasRole('OWNER')` hard-codes today's org chart into every endpoint. The day a
new role needs that capability, every endpoint has to change.

```rule
id: PLAT-BE-AUTHZ-DENY-01
statement: The protected area MUST deny by default. A caller who is not an active member MUST be rejected for every path in it, every endpoint in it MUST declare its required permission, and a test MUST fail when an endpoint in the protected area declares none.
type: hard
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer, ci]
violation_message: Violates PLAT-BE-AUTHZ-DENY-01 — The protected area MUST deny by default. A caller who is not an active member MUST be rejected for every path in it, every endpoint in it MUST declare its required permission, and a test MUST fail when an endpoint in the protected area declares none.
```

Two layers: a path rule (`/v1/admin/**` requires an active member) catches anyone outside,
and a method-level check (`@PreAuthorize("hasAuthority('content.portal.write')")`) catches
members without the capability. The scanning test turns "someone forgot the annotation" from
a silent hole into a red build.

```kotlin
// ✅ Path-level membership + method-level permission
@GetMapping(StaffPaths.ROLES)
@PreAuthorize("hasAuthority('${StaffPermissions.STAFF_MANAGE}')")
fun listRoles(): StaffRolesResponse = roleService.list()

// ❌ Path rule only — every member can do everything
@GetMapping(StaffPaths.ROLES)
fun listRoles(): StaffRolesResponse = roleService.list()
```

```rule
id: PLAT-BE-AUTHZ-LOOKUP-01
statement: Permissions MUST be resolved on the server per request from the membership store (a short-TTL cache is allowed) and MUST NOT be embedded in long-lived tokens; every membership or role write MUST evict the affected cache entries.
type: hard
scope: behavior
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates PLAT-BE-AUTHZ-LOOKUP-01 — Permissions MUST be resolved on the server per request from the membership store (a short-TTL cache is allowed) and MUST NOT be embedded in long-lived tokens; every membership or role write MUST evict the affected cache entries.
```

Putting permissions in a token means revoking someone waits for the token to expire. It also
means every app user's token grows by a claim only a handful of staff need. Looking
permissions up per request, cached for about a minute, bounds revocation by the TTL. Eviction
on write makes the change immediate on the instance that made it.

```rule
id: PLAT-BE-AUTHZ-ERR-01
statement: An unauthenticated caller MUST receive 401 and an authenticated caller who is not a member or lacks the permission MUST receive 403, both in the project's standard error response shape with distinct error codes for "not a member" and "permission denied".
type: hard
scope: error-handling
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-BE-AUTHZ-ERR-01 — An unauthenticated caller MUST receive 401 and an authenticated caller who is not a member or lacks the permission MUST receive 403, both in the project's standard error response shape with distinct error codes for "not a member" and "permission denied".
```

```rule
id: PLAT-BE-AUTHZ-LOCKOUT-01
statement: A change that would leave no active member holding the permission to manage members (removing, deactivating or re-roling the last one) MUST be rejected, checked inside the same transaction under a row lock so concurrent requests cannot both pass.
type: hard
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-BE-AUTHZ-LOCKOUT-01 — A change that would leave no active member holding the permission to manage members (removing, deactivating or re-roling the last one) MUST be rejected, checked inside the same transaction under a row lock so concurrent requests cannot both pass.
```

Without this, one mistaken click locks everyone out, and the only way back in is hand-written
SQL against production.

```rule
id: PLAT-BE-AUTHZ-BOOTSTRAP-01
statement: The first owner MUST be created by a startup bootstrap driven by configuration (for example a list of email addresses in an environment variable) that acts only while no active owner exists and never fails startup; identities MUST NOT be committed to source control or migrations.
type: hard
scope: behavior
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates PLAT-BE-AUTHZ-BOOTSTRAP-01 — The first owner MUST be created by a startup bootstrap driven by configuration (for example a list of email addresses in an environment variable) that acts only while no active owner exists and never fails startup; identities MUST NOT be committed to source control or migrations.
```

Once an owner exists, the bootstrap does nothing, so leaving the variable set cannot re-grant
access to someone who was later removed. See `ARCH-BE-STARTUP-TASKS` for startup work.

```rule
id: PLAT-BE-AUTHZ-TEST-01
statement: Every protected endpoint MUST have security tests covering a member whose role holds the permission, a member whose role lacks it, an inactive member, an authenticated non-member, and an unauthenticated caller.
type: hard
scope: testing
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-BE-AUTHZ-TEST-01 — Every protected endpoint MUST have security tests covering a member whose role holds the permission, a member whose role lacks it, an inactive member, an authenticated non-member, and an unauthenticated caller.
```

Services still never read the security context (`PLAT-BE-SEC-SVC-01`). When a service needs
the caller, for example to record who granted a role, the controller passes the user id in.

## Violations

| Code smell | Rule |
|---|---|
| `hasRole('ADMIN')` or `if (user.role == "owner")` in an endpoint | `PLAT-BE-AUTHZ-PERM-01` |
| A `/admin` endpoint with no `@PreAuthorize` | `PLAT-BE-AUTHZ-DENY-01` |
| A `permissions` claim in the access token | `PLAT-BE-AUTHZ-LOOKUP-01` |
| 403 for a missing token, or 401 for a missing permission | `PLAT-BE-AUTHZ-ERR-01` |
| Deleting a member with no check for the last owner | `PLAT-BE-AUTHZ-LOCKOUT-01` |
| An `INSERT INTO members` with a real email in a migration | `PLAT-BE-AUTHZ-BOOTSTRAP-01` |
