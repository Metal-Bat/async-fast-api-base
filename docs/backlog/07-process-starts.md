# Session 7 — Ways to start a process

Status and priority are on the board in [BACKLOG.md](../../BACKLOG.md). This file holds the details.

Logic: every trigger creates a normal business request and then submits it. There is one way
into the engine, so permissions, forms and history keep working.

1. 052: schedule first, because it has no outside input.
2. 053: webhook second, reusing the callback checks from 050.

Start in `requests/application/service.py` and `tests/integration/test_requests.py`. Session
proof: the same webhook sent twice creates one case.

## APP-BE-052 — Start a case on a schedule

Area: requests/application, tasks, workflows
Depends-On: None
Related: APP-BE-036, APP-BE-053

### Goal

A published workflow can start daily, weekly or at a chosen time.

### Context

- `ProcessService.start_request` has one caller: request submission. Keep the business
  request as the root record, so the trigger creates and submits one.
- RELATED to APP-BE-036, which schedules a user's own actions. Share its time rules.

### Acceptance Criteria

- A schedule stores its time zone, input values, owner and a policy for missed runs.
- One occurrence creates one case, even with duplicate delivery or two schedulers.
- Daylight saving changes have tests.
- Pausing the schedule does not affect cases that already started.

## APP-BE-053 — Start a case from a webhook or API client

Area: requests/presentation, integrations, users
Depends-On: APP-BE-050
Related: APP-BE-051, APP-BE-052

### Goal

Another system can start a workflow without a person filling in a form.

### Acceptance Criteria

- Each trigger is tied to one request type and maps the incoming JSON to its form schema.
- It uses the signature, replay and size checks from APP-BE-050.
- The same delivery key returns the same case. A changed body with that key is rejected.
- Rate limits apply per trigger. A trigger can be disabled and its secret rotated.
