---
id: PLAT-BE-SCHEDULED-JOBS
type: guide
layer: platforms
platform: [backend]
architecture: backend-service
requires: [ARCH-BE, ARCH-BE-SERVICE, PLAT-BE-SPRING]
related: [ARCH-BE-STARTUP-TASKS, ARCH-BE-READ-VIEWS, PLAT-BE-SECURITY, PLAT-BE-PUSH, CORE-TESTING]
tags: [scheduled, cron, batch, jobs, cloud-run, cloud-scheduler, retention, rollup, reminders, idempotency]
status: active
---

# Scheduled Jobs on a Request-Driven Backend

## When this applies

Work that must run on a clock rather than on a request: reminders ("due tomorrow"), refreshing
statistics, retention clean-up, roll-ups. It matters most when the backend runs on a platform that
scales instances with traffic (Cloud Run, App Engine, Kubernetes with autoscaling), where "a timer
inside the server" is not one timer.

## Why an in-process timer is wrong there

On Cloud Run with the default request-based CPU, an instance gets CPU only while it handles a
request: an in-process `@Scheduled` method may not run at all at 04:00. With several instances
(for example `--min-instances=1 --max-instances=10`) the same method runs once **per instance**,
so a reminder is sent up to ten times. Neither failure shows in local testing, where there is one
process with CPU all the time.

## Rules

```rule
id: PLAT-BE-JOB-TRIGGER-01
statement: On a platform that scales instances with traffic, a scheduled job MUST be triggered from outside the service (Cloud Scheduler calling an authenticated job endpoint, or a Cloud Run Job), never by an in-process timer such as Spring `@Scheduled`, unless the service is pinned to exactly one instance with always-allocated CPU and that is recorded as a decision.
type: hard
scope: behavior
evidence: unproven
enforced_by: [planner, reviewer]
violation_message: Violates PLAT-BE-JOB-TRIGGER-01 — Trigger the job from outside the service (Cloud Scheduler or a Cloud Run Job), not from an in-process timer.
```

```rule
id: PLAT-BE-JOB-AUTH-01
statement: A job endpoint MUST accept only the scheduler's identity (an OIDC token for a dedicated service account, checked for audience and caller), MUST NOT be reachable with a user token, and MUST NOT take parameters that widen what it touches beyond its fixed purpose.
type: hard
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-BE-JOB-AUTH-01 — Accept only the scheduler's service-account token on the job endpoint, and keep its scope fixed.
```

```rule
id: PLAT-BE-JOB-ONCE-01
statement: A job MUST be safe to run twice for the same period (schedulers retry, and an operator may rerun it): each unit of work MUST be recorded as done with a key such as (job, period, target), so a second run skips it; a job that sends something to a person MUST check that record before sending.
type: hard
scope: behavior
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-BE-JOB-ONCE-01 — Record each unit of work as done with a job/period/target key so a rerun skips it.
```

```rule
id: PLAT-BE-JOB-BOUND-01
statement: A job MUST work in bounded batches inside the request timeout of its trigger (or run as a Cloud Run Job with its own timeout), commit per batch, and resume from its done-records after a cut-off, never hold one transaction over the whole run.
type: hard
scope: performance
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-BE-JOB-BOUND-01 — Work in committed batches within the trigger's timeout and resume from done-records.
```

```rule
id: PLAT-BE-JOB-OBS-01
statement: Every job run MUST log one summary line (job, period, items done, skipped, failed, duration) and fail loudly (non-2xx to the scheduler, an error report) when any item fails, so a silent stop is visible.
type: hard
scope: error-handling
evidence: unproven
enforced_by: [executor, reviewer]
violation_message: Violates PLAT-BE-JOB-OBS-01 — Log a run summary and return a failure the scheduler and error reporting can see.
```

```rule
id: PLAT-BE-JOB-TEST-01
statement: A job MUST have tests for a normal run, a second run of the same period (nothing repeated), a run cut off half-way and resumed, a caller without the scheduler identity (refused), and an empty period.
type: hard
scope: testing
evidence: unproven
enforced_by: [executor, ci]
violation_message: Violates PLAT-BE-JOB-TEST-01 — Test a normal run, a repeated run, a resumed run, an unauthorised caller and an empty period.
```

## Start-up task or scheduled job

`ARCH-BE-STARTUP-TASKS` covers work that runs when the service starts. Work that must happen at a
time of day, or regularly while the service keeps running, is a scheduled job.

## Violations

| Code smell | Rule |
|---|---|
| `@Scheduled(cron = …)` in a Cloud Run service with more than one instance | `PLAT-BE-JOB-TRIGGER-01` |
| `/jobs/reminders` open to any authenticated user | `PLAT-BE-JOB-AUTH-01` |
| A reminder job that sends again when the scheduler retries | `PLAT-BE-JOB-ONCE-01` |
| `@Transactional` around a loop over every assignment | `PLAT-BE-JOB-BOUND-01` |
| A job that catches every exception and returns 200 | `PLAT-BE-JOB-OBS-01` |
