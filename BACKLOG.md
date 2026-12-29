# Engineering Backlog

Only unfinished work belongs here. Completed plans and duplicate delivery backlogs were
removed on 2026-10-11 at the owner's request. Consult Git history for committed records.
Do not reuse previously assigned IDs or add completed work back as open tasks. Existing implementation satisfies completed
prerequisites referenced below.

Current behavior is documented in [the documentation home](docs/Home.md),
demo seed guide (`docs/guides/demo-seed.md`), operational handoff (`docs/delivery/DEMO-OPERATIONS-HANDOFF.md`)
and [approved decisions](docs/delivery/approved-decisions.json). Current contract artifacts
remain in `docs/delivery/consistency-2026-10-09/contracts/`.

The tasks below retain their recorded dependencies and external acceptance requirements;
this cleanup does not mark them complete. Assistant C15–C17/A27–A46 contracts are in
the workflow and assistant specification (`docs/delivery/follow-up-2026-10-09/WORKFLOW-SCENARIOS-AND-CONTRACTS.md`).



## Delivery path: one section per working session

Owner request, 2026-12-29: grow this project into a BPMS that is deployed once and lets
users design their own workflows, with a full API call step usable in the middle of a
process, and group the work by feature so one session can finish one section.

Work the sessions in this order. Inside a session, work the tasks top to bottom.

| Session | Feature | Tasks | Needs first | Finished when |
| --- | --- | --- | --- | --- |
| 1 | Parallel branches and failures | APP-BE-039, 040, 041 | Nothing | One branch can fail, be retried or be cancelled without losing the others |
| 2 | API call step: define and run | APP-BE-042, 043, 044 | Session 1 | A published workflow calls an approved API and uses its response in the next step |
| 3 | API call step: record, test and recover | APP-BE-045, 046, 047 | Session 2 | An operator can see why a call failed and safely continue the case |
| 4 | Deadlines, callbacks and events | APP-BE-048, 049, 051, 050 | Session 1; 050 also needs session 2 | A late task takes its own route and a slow API can answer hours later |
| 5 | Ways to start a process | APP-BE-052, 053 | 053 needs APP-BE-050 | A schedule or webhook starts a case |
| 6 | More workflow steps | APP-BE-056, 054, 055 | Session 1; 055 also needs 048 | Authors can repeat work for each item and wait for a business date |
| 7 | Production deployment | APP-BE-057, 058 | 058 needs session 1; finish before real users | A clean server runs the stack and reports trouble |
| 8 | Safe access for workflow designers | APP-BE-061, 059, 060 | Sessions 1 to 4 | A non-developer drafts, tests and hands over a workflow |
| 9 | BPMN | APP-BE-062, 063 | Sessions 4 and 6 | A supported BPMN file imports and runs |
| 10 | Release proof (existing) | APP-BE-031, 032 | Hosted run and owner acceptance | See the tasks |
| 11 | Private assistant (existing) | APP-BE-033 to 038 | See the tasks | See the tasks |

APP-BE-057 is independent, so session 7 can start earlier; APP-BE-058 needs session 1. APP-BE-064 is an idea that needs an owner
answer before session 7, because it changes the schema of every business table.

Gap evidence in sessions 1 to 6 comes from reading commit `d99d63a`, not from running it.
Start each fix with a failing test.

## How to work a session

Dependency path. An arrow means "finish the left side first".

```text
Session 1 ──> Session 2 ──> Session 3
    │             │
    ├─────────────┴──> Session 4 ──> Session 5 (webhook start)
    ├──> Session 6 (business dates also need 048) ──┐
    │                      Session 4 ──────────────┴──> Session 9
    └──> Session 8 (test runs also need 044 and 049)

Independent: Session 7 (057), and tasks 051, 052, 056, 059
```

Follow the same loop for every task:

1. **Select.** Take the first task in the session whose `Depends-On` tasks are done. Set it
   to `IN_PROGRESS`. If it needs an owner answer, ask before writing code.
2. **Confirm.** Read the code named in the task. If the gap is already fixed or described
   wrongly, correct the task first.
3. **Prove.** Write the smallest failing test. Use real PostgreSQL for locks, races and
   transactions, and a real local HTTP server for API calls.
4. **Decide the rule.** Write one line for each: allowed states, who may do it, what happens
   on a repeat, and what happens after a crash. These four lines are the design.
5. **Build inward to outward.** Domain rule, then application service, database migration,
   route and OpenAPI, then worker. Add a new forward migration; never edit an applied one.
6. **Check old work.** Published workflow versions and running cases must behave as before.
7. **Verify.** Run the focused tests, then `mise run check`. Record real results, including skips.
8. **Close.** Write `docs/changes/TASK-ID.md`, link it, set the task to `DONE`, and unblock
   the tasks that waited for it.

Rules that keep a session finishable:

- One branch per task. Merge it before starting the next task.
- Record new findings as separate tasks. Do not grow the current one.
- If a session runs out of time, stop after a closed task, never between two.
- A session is finished when its "Finished when" sentence is shown by one end-to-end test.

To start a session, use this prompt:

```text
Work on Session N in BACKLOG.md. Follow "How to work a session" and AGENTS.md.
Do the tasks in order, one branch per task, starting with a failing test.
Stop and ask me if a task needs an owner decision.
```

# Session 1 — Parallel branches and failures

Logic: a failure belongs to one step. The case status is worked out from its branches.

1. 039: load the exact execution and its token by ID, lock the process first, then stop using
   `current()` in the timeout and failed-wait paths.
2. 040: separate "this branch has an incident" from "this case failed". Then change `retry`
   to target an execution.
3. 041: collect all descendants, lock them parent first, then reuse `_cancel_all` for each.

Start in `processes/application/service.py`, `processes/domain/state.py` and
`tests/integration/test_processes.py`. Session proof: two branches, one fails, the other
completes, the failed one is retried and the case finishes.

## APP-BE-039 — Address one exact branch when a wait times out or fails

Priority: P0
Status: READY
Area: processes/application
Depends-On: None
Related: APP-BE-040, APP-BE-048
Change-Record: None

### Goal

A timeout or failed wait acts on its own step, even while other branches are open.

### Context

- `ProcessService.timeout_execution` and `fail_wait_execution` receive an execution ID but
  call `current()`, which rejects a process with more than one open position.
- `resume_execution` already addresses one exact execution. Reuse that approach.
- ENABLES APP-BE-040 and APP-BE-048.

### Acceptance Criteria

- With two parallel human tasks open, timing out one acts on that task only.
- A failed event or timer wait in one branch is recorded while the other branch is open.
- A stale or repeated callback for a finished step changes nothing.
- Real PostgreSQL tests cover both orders of two simultaneous callbacks.

## APP-BE-040 — Hold a failed step as an incident instead of failing the whole case

Priority: P0
Status: BLOCKED by APP-BE-039
Area: processes/domain, processes/application, processes/presentation
Depends-On: APP-BE-039
Related: APP-BE-041, APP-BE-047
Change-Record: None

### Goal

A failure stops one branch, stays visible, and can be retried or resolved by an operator.

### Context

- `ProcessService._fail` sets the token, the process and the business request to `FAILED`.
- The `retry` command then uses `current()`, so it is refused while other branches are open.
- Subprocess calls with an explicit failure route must keep their current behavior.
- Published versions are immutable. Decide whether the new behavior applies to new versions
  only, and record it in the change record.

### Acceptance Criteria

- When one of two branches fails, the other can still be completed and waits at the join.
- An incident records the step, error code, attempts and time, with no payload or secret.
- An authorized operator can retry that exact step or cancel the case. Both are idempotent.
- The case continues through the join after a successful retry.
- Search can list cases with open incidents. Existing failed cases remain readable.

## APP-BE-041 — Cancel a case together with its running child workflows

Priority: P0
Status: BLOCKED by APP-BE-040
Area: processes/application
Depends-On: APP-BE-040
Related: APP-BE-054
Change-Record: None

### Goal

A parent case can always be cancelled.

### Context

- `ProcessService.command` rejects every command while a `SUBPROCESS` step is waiting, and
  rejects direct commands on a child.
- `_cancel_all` already cancels all branches of one process.
- Pause and compensation across children stay out of scope.

### Acceptance Criteria

- Cancelling a parent cancels its descendants, open work items, timers and event waits in
  one transaction.
- A child that finishes during cancellation cannot reopen the parent.
- An API call already sent is reported as sent or unknown. It is never shown as undone.
- Tests cover two nesting levels and a parallel branch beside the child.

# Session 2 — API call step: define and run

Logic: the administrator defines what may be called, the author chooses it and maps data, and
the worker executes it. No layer can widen the one before it.

1. 042: settle the three owner questions. Do not write the client before this.
2. 043: build the operation model and its validation without any network code.
3. 044: build the HTTP client alone against a local test server. Then connect it to the
   attempt and outbox path, and last add outcomes and routes.

Order inside one call: load the pinned version, build and check the request, wait for the
rate limit, send, classify the answer, then either retry or finish the step.

Start in `integrations/`, `step_types/application/`, `processes/application/automation.py`
and `tests/apps/integrations/`. Session proof: form, API call, decision on the response,
human task.

## APP-BE-042 — Record the decision and safety rules for user-configured API calls

Priority: P0
Status: READY
Area: docs/delivery, integrations/domain
Depends-On: None
Related: APP-BE-021, APP-BE-022, APP-BE-043
Change-Record: None

### Goal

Replace "only code-owned operations" with a reviewed rule that allows real API calls safely.

### Context

- The owner asked on 2026-12-29 for "a full feature api call tool there as a step".
- Today `step_types/application/automation.py` allows three operations: one status check
  and two for the sandbox order. Its contract says "no arbitrary HTTP scripting".
- `AGENTS.md` forbids a "generic action executor". Proposed reconciliation: administrators
  publish versioned API operations and workflow authors only choose from them. Authors
  never type a host, a credential or code.
- The `purchase-human-approval/1` policy and sandbox order operations stay unchanged.
- Owner answers needed, with the proposed default first:
  1. Who may publish an API operation? Proposed: a new `integrations.operations.manage` permission.
  2. May calls reach private network addresses? Proposed: no, except hosts listed in deployment settings.
  3. Are response bodies stored? Proposed: masked, size-limited, with a retention period per operation.

### Acceptance Criteria

- The exact owner answers are in `docs/delivery/approved-decisions.json`.
- The rules cover HTTPS, allowed hosts, redirects, private and metadata addresses, DNS
  changes between check and use, size limits, secrets and calls that change data.
- `AGENTS.md` and the step extension guide no longer contradict the decision.

## APP-BE-043 — Let administrators define versioned API operations

Priority: P0
Status: BLOCKED by APP-BE-042
Area: integrations/domain, application, data, presentation
Depends-On: APP-BE-042
Related: APP-BE-044, APP-BE-046
Change-Record: None

### Goal

An administrator describes an API once, and every workflow can reuse it.

### Context

- Extend the existing connection, grant, secret and pinning model. Do not add a second one.
- `EncryptedFileSecrets` holds one token per version, so new sign-in types need a new
  secret shape that still reads existing files.
- Endpoints currently come from `INTEGRATION_HTTP_ENDPOINTS`, so adding a host needs a
  deployment. Keep the allowed host list there unless APP-BE-042 decides otherwise.

### Acceptance Criteria

- An operation defines: method (GET, POST, PUT, PATCH, DELETE), path with typed parameters,
  query, headers, and a JSON, form or empty body.
- Sign-in supports none, bearer token, API key in a header or query, basic, and OAuth 2.0
  client credentials with token renewal.
- It defines input and output JSON Schemas, success statuses, and named outcomes for
  expected answers such as `404 -> not_found`.
- It defines the time limit, attempts, delay, retryable statuses, longest accepted
  `Retry-After`, calls per interval, response size and storage limits.
- It states whether the call only reads or changes data, and how repeats are made safe:
  an idempotency header, a lookup operation, or no automatic retry.
- Draft, publish and retire follow the existing version rules. Running cases keep their version.
- API responses never return a secret. Path values cannot change the host or escape the path.

## APP-BE-044 — Run an API call in the middle of a process

Priority: P0
Status: BLOCKED by APP-BE-040 and APP-BE-043
Area: step_types, processes/application, integrations/application
Depends-On: APP-BE-040, APP-BE-043
Related: APP-BE-045, APP-BE-050
Change-Record: None

### Goal

Authors place an `API_CALL` step anywhere, map case data into it, and route on its result.

### Context

- Reuse the attempt, outbox, Celery and connection pinning path in
  `processes/application/automation.py`. The HTTP request must run outside a database transaction.
- `bpms.execute_background` retries only `ServiceUnavailableException` and soft time limits,
  with a fixed limit of 5. The operation's own policy must control this step.
- A shared limit per connection must hold across all workers.

### Acceptance Criteria

- Inputs accept request, context, constant and earlier step values. Outputs expose the
  status, selected headers and a typed body to later steps.
- Outcomes include success, each named business outcome, `rejected`, `timeout`,
  `unavailable` and `invalid_response`. An outcome without a route opens an incident.
- Retries wait with a random, growing delay and respect `Retry-After`.
- A call that changes data is never repeated blindly after a lost response. It uses its
  idempotency key or lookup, or opens an incident marked `outcome_unknown`.
- Worker restart, duplicate delivery and cancellation do not cause a second effect that the
  operation declares unsafe.
- Publication fails when required inputs, outcome routes or connection access are missing.
- Tests use a real local HTTP server for slow, broken, oversized and redirecting answers.
- Two parallel API calls in one case join correctly.

# Session 3 — API call step: record, test and recover

Logic: write before sending and finish after, so there is always evidence. Everything an
operator does reads from that record.

1. 045: masking first, with its own tests. Then storage, then cleanup.
2. 046: reuse the step's client. A separate test client would hide real problems.
3. 047: search and timeline first, then the recovery actions, then alerts.

Start in `integrations/data/`, `processes/application/timeline.py` and
`processes/application/recovery.py`. Session proof: an API fails, an operator finds the
call, fixes the cause and retries, and the case finishes.

## APP-BE-045 — Store every API attempt with secrets masked

Priority: P0
Status: BLOCKED by APP-BE-044
Area: integrations/data, integrations/application, processes
Depends-On: APP-BE-044
Related: APP-BE-046, APP-BE-047, APP-BE-058
Change-Record: None

### Goal

Successes and failures can both be explained later.

### Context

- `AdapterResult` keeps only a status code, so today a failed call cannot be diagnosed.
- Record the attempt before sending and finish it afterwards, so a crash leaves a visible
  unfinished row.

### Acceptance Criteria

- Each attempt stores the case, step, operation version, attempt number, method, masked URL,
  masked headers and bodies, status, outcome, error code, timing and trace ID.
- Attempts of one logical call share a call ID.
- Credential names are masked, and configured secret values are masked wherever they appear,
  including when the remote API echoes them back.
- Bodies follow the size limit and retention from the operation. A cleanup job removes them.
- Logs and traces carry the operation name only, never URLs or bodies.

## APP-BE-046 — Test an API operation before publishing it

Priority: P1
Status: BLOCKED by APP-BE-045
Area: integrations/application, integrations/presentation
Depends-On: APP-BE-045
Related: APP-BE-060
Change-Record: None

### Goal

An administrator sees the prepared request and the parsed response while defining it.

### Acceptance Criteria

- Preview shows the final masked request without sending it.
- A test call uses the same code path, limits and recording as a real step, and is labeled
  as a test.
- Testing an operation that changes data requires explicit confirmation.
- A stored response can propose an output schema. The administrator must accept it.
- An OpenAPI document can fill in draft operations. Import never publishes and never
  fetches a remote reference.

## APP-BE-047 — Show API calls in the case and recover from failures

Priority: P1
Status: BLOCKED by APP-BE-045
Area: integrations/presentation, processes/presentation, notifications
Depends-On: APP-BE-040, APP-BE-045
Related: APP-BE-058
Change-Record: None

### Goal

An operator can go from a stuck case to the failed call and continue safely.

### Acceptance Criteria

- Calls can be searched by operation, outcome, status, case and time with the existing
  search contract. The case timeline links to its calls.
- Case access does not grant access to bodies. That needs a separate permission.
- An incident offers retry with the same inputs, lookup of the earlier result, or a
  manually entered result with a reason. Each action is audited.
- An operation can be switched off. New calls then wait as incidents.
- Administrators get one repeated-failure alert per operation and interval, not one per call.

# Session 4 — Deadlines, callbacks and events

Logic: every wait ends in exactly one way: answered, late or cancelled. The first one to lock
the execution wins, and the others change nothing.

1. 048: store the deadline with the task, and let the existing timer loop deliver it.
2. 049: turn the timeout into an outcome that follows a transition.
3. 051: keep early events. Callbacks need this.
4. 050: add callback and polling on top of the three pieces above.

Start in `processes/application/waits.py`, `work_items/application/service.py` and
`tests/apps/processes/test_waits.py`. Session proof: a slow API never answers and the case
takes its late route.

## APP-BE-048 — Act on step deadlines automatically

Priority: P0
Status: BLOCKED by APP-BE-039
Area: work_items, processes/application, scheduler
Depends-On: APP-BE-039
Related: APP-BE-049, APP-BE-055
Change-Record: None

### Goal

A step with a time limit times out without a person asking for it.

### Context

- `create_for_wait` sets `due_at` from `timeout_seconds`. The only code that acts on it is
  `administrative_close`, reached through an API call.
- `ScheduledActionEntity` and its claim loop already deliver timers. Reuse them.

### Acceptance Criteria

- Creating a timed step stores its deadline action in the same transaction.
- Completion and timeout racing each other produce exactly one result.
- A deadline that passed while the scheduler was down fires once after it returns.
- Existing open items with a due date are not mass-expired on upgrade. The change record
  states how they are handled.

## APP-BE-049 — Route a late step instead of failing the case

Priority: P0
Status: BLOCKED by APP-BE-048
Area: workflows/domain, workflows/application, processes/application
Depends-On: APP-BE-048
Related: APP-BE-062
Change-Record: None

### Goal

Authors can model "if nobody answers in two days, go to the manager".

### Context

- `_timeout_locked` always calls `_fail`.

### Acceptance Criteria

- A step may declare a `timeout` outcome with its own transition. Without one, the timeout
  opens an incident.
- An optional reminder can fire before the deadline without ending the step.
- Validation reports a timeout route on a step without a time limit.
- Published versions keep their existing behavior and checksum.

## APP-BE-051 — Keep events that arrive before the case is waiting

Priority: P1
Status: READY
Area: processes/application/waits.py
Depends-On: None
Related: APP-BE-050, APP-BE-053
Change-Record: None

### Goal

An event is not lost because it arrived a moment too early.

### Context

- `deliver_event` returns `not_found` when no wait matches the correlation key.

### Acceptance Criteria

- The sender can give an event a bounded lifetime. A matching wait consumes it once.
- Without a lifetime, behavior stays as it is today.
- Raw correlation keys are still never stored. Expired events are removed.
- Arrival and wait registration at the same moment never lose or duplicate the event.

## APP-BE-050 — Continue when a slow API answers later

Priority: P1
Status: BLOCKED by APP-BE-044, APP-BE-048 and APP-BE-051
Area: processes/application, integrations/presentation
Depends-On: APP-BE-044, APP-BE-048, APP-BE-051
Related: APP-BE-053
Change-Record: None

### Goal

Support APIs that accept work now and return the result by callback or status check.

### Acceptance Criteria

- `API_CALL` can wait for a callback, or poll a second read operation until a condition is
  true, a limit is reached or the deadline passes.
- Each callback address belongs to one step, expires, and cannot be guessed or reused.
- Callbacks verify a configured signature with a replay window. Bodies are size-limited and
  checked against the output schema before the case continues.
- A callback that arrives before the first response is saved is not lost.
- Duplicate, late and forged callbacks have tests and leave safe evidence.

# Session 5 — Ways to start a process

Logic: every trigger creates a normal business request and then submits it. There is one way
into the engine, so permissions, forms and history keep working.

1. 052: schedule first, because it has no outside input.
2. 053: webhook second, reusing the callback checks from 050.

Start in `requests/application/service.py` and `tests/integration/test_requests.py`. Session
proof: the same webhook sent twice creates one case.

## APP-BE-052 — Start a case on a schedule

Priority: P1
Status: READY
Area: requests/application, tasks, workflows
Depends-On: None
Related: APP-BE-036, APP-BE-053
Change-Record: None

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

Priority: P1
Status: BLOCKED by APP-BE-050
Area: requests/presentation, integrations, users
Depends-On: APP-BE-050
Related: APP-BE-051, APP-BE-052
Change-Record: None

### Goal

Another system can start a workflow without a person filling in a form.

### Acceptance Criteria

- Each trigger is tied to one request type and maps the incoming JSON to its form schema.
- It uses the signature, replay and size checks from APP-BE-050.
- The same delivery key returns the same case. A changed body with that key is rejected.
- Rate limits apply per trigger. A trigger can be disabled and its secret rotated.

# Session 6 — More workflow steps

Logic: a new step is a new versioned contract. It never changes how an existing version runs.

1. 056: smallest task, and it adds the test that protects the other two.
2. 054: build "in order" first, then "parallel", then early finish.
3. 055: build the date calculation as a pure function, then the timer version.

Start in `step_types/application/registry.py`, `processes/application/subprocess.py` and
`tests/integration/test_step_types.py`. Session proof: three reviewers from a list, two
approve and the case continues.

## APP-BE-056 — Implement or withdraw the FUNCTION step

Priority: P1
Status: READY
Area: step_types, processes/application
Depends-On: None
Related: APP-BE-059
Change-Record: None

### Goal

Every step offered to an author can run.

### Context

- `FUNCTION` is in the built-in registry and required seed data, but `_invoke` has no branch
  for it and raises "has no runtime adapter".
- Trusted Python step extensions already cover custom code, so withdrawal is the simpler choice.

### Acceptance Criteria

- `FUNCTION` either runs registered functions by key, or cannot be selected or published.
- A test checks that every selectable step type has a runtime implementation.
- Existing published versions that contain it remain readable.

## APP-BE-054 — Repeat work for each item in a list

Priority: P1
Status: BLOCKED by APP-BE-040 and APP-BE-041
Area: workflows/domain, processes
Depends-On: APP-BE-040, APP-BE-041
Related: APP-BE-062
Change-Record: None

### Goal

Authors can model "ask every reviewer" or "call the API for each order line".

### Acceptance Criteria

- `FOR_EACH` runs one pinned child workflow per item, in order or in parallel, with a limit
  on items and on how many run at once.
- It can finish when all, a given number, or the first item succeeds. Remaining items are cancelled.
- Results keep the input order. One failed item opens its own incident.
- An empty list continues with an empty result.

## APP-BE-055 — Wait until a date or working day

Priority: P2
Status: BLOCKED by APP-BE-048
Area: processes/application, calendar, step_types
Depends-On: APP-BE-048
Related: APP-BE-049, APP-BE-062
Change-Record: None

### Goal

Timers follow business dates, not only a number of seconds.

### Acceptance Criteria

- A new `TIMER` version accepts a delay, a date from case data, or a number of working days.
- Working days use a named calendar with a time zone and holidays. The calendar version is pinned.
- A date in the past follows an explicit rule. The current `TIMER` version is unchanged.

# Session 7 — Production deployment

Logic: prove recovery before proving speed. An installation that cannot be restored is not ready.

1. 057: production command and image, then the Compose profile, then backup and restore.
2. 058: metrics first, then alert rules, then stop each service on purpose.

Start in `compose/`, `docker-compose.yml` and `tests/integration/test_runtime_image.py`.
Session proof: restore on a clean server and finish a waiting case.

## APP-BE-057 — Provide a production image and Compose profile

Priority: P0
Status: READY
Area: compose, deployment documentation
Depends-On: None
Related: APP-BE-031, APP-BE-032, APP-BE-058
Change-Record: None

### Goal

A clean server can run the product without development settings.

### Context

- `compose/backend/start` runs `fastapi dev`, also when debugging is off.
- Coordinate with the runtime image check in APP-BE-031. Do not build a second image pipeline.

### Acceptance Criteria

- The production profile uses a production server command, several API workers, health
  checks, restart rules and graceful shutdown.
- It has no source mounts or debug port. Databases, brokers, pgAdmin and Flower are not public.
- Migrations run once, before new application containers start.
- Startup fails on missing or example secrets. Encryption keys are backed up separately.
- A rehearsal restores PostgreSQL and object storage, then finishes a case that was waiting
  when the backup was made.

## APP-BE-058 — Report stuck work before users do

Priority: P1
Status: BLOCKED by APP-BE-040
Area: core/observability, processes, operations documentation
Depends-On: APP-BE-040
Related: APP-BE-047, APP-BE-057
Change-Record: None

### Goal

Operators learn about stuck cases and stopped workers from an alert.

### Acceptance Criteria

- Metrics cover open incidents, late deadlines, oldest outbox message, queue length, API
  failure rate and scheduler activity.
- Example alert rules exist, each with a runbook step.
- Stopping a worker and stopping the scheduler each raise an alert in a rehearsal.
- Metric labels contain no user, case or URL values.

# Session 8 — Safe access for workflow designers

Logic: a designer can change drafts, a publisher can change what is live, and an operator can
change running cases. No role gets another's power by accident.

1. 061: get the owner's answer first, because it affects who should publish.
2. 059: split the permissions and migrate existing holders.
3. 060: add the test run with all outside effects replaced.

Start in `users/application/authorization.py`, `workflows/presentation/routes.py` and
`designer/`. Session proof: a designer tests a draft but cannot publish it.

## APP-BE-061 — Decide which identity automated steps use

Priority: P1
Status: CONFLICT
Area: processes/application, users, integrations
Depends-On: None
Related: APP-BE-059
Change-Record: None

### Goal

Workflows keep running when the person who published them leaves.

### Context

- Automated steps run as `published_by_user_id`. If that user is removed, background
  extension steps stop with "no execution principal".
- CONFLICTS with decision D04 (2026-10-10), which keeps publisher-bound authority and
  allows "no new service principal". That is safe for one dedicated demo publisher. It
  becomes an outage risk once many people publish.
- Decision required from the owner:
  1. Keep D04, and require a dedicated publishing account in production; or
  2. Replace D04 for new workflow versions with a limited service identity per workflow.

### Acceptance Criteria

- The owner's exact answer is recorded in `docs/delivery/approved-decisions.json`.
- Removing a user first lists the live workflows and waiting cases that depend on them.
- No option silently substitutes another user's authority.

## APP-BE-059 — Separate designing, publishing and operating

Priority: P1
Status: READY
Area: users/application, workflows/presentation, processes/presentation
Depends-On: None
Related: APP-BE-060, APP-BE-061
Change-Record: None

### Goal

A designer can work freely without changing what is live.

### Context

- `workflows.manage` currently covers editing and publishing.

### Acceptance Criteria

- Drafting, publishing and operating cases are separate permissions.
- Upgrading does not take access from current holders of `workflows.manage`.
- A designer sees only forms, groups and API operations shared with them.
- Publishing shows what changed since the live version and records who approved it.

## APP-BE-060 — Test-run a draft workflow without side effects

Priority: P1
Status: BLOCKED by APP-BE-044 and APP-BE-049
Area: designer, processes/application
Depends-On: APP-BE-044, APP-BE-049
Related: APP-BE-046, APP-BE-059
Change-Record: None

### Goal

Authors can see where a case would go before publishing.

### Acceptance Criteria

- A test run uses the same graph and expression rules as real execution.
- API calls, notifications and AI steps return chosen example results. Nothing is sent.
- The author can choose each human outcome, trigger a timeout and simulate an API failure.
- Test runs are kept apart from real cases, reports and work lists, and expire.

# Session 9 — BPMN

Logic: BPMN is another way to write the existing graph, not another engine.

1. 062: parse and reject first, then compile one element family at a time, each with a file
   that must pass and a file that must fail.
2. 063: add editor endpoints only after import is stable.

Start in `workflows/application/validation.py` and `workflows/domain/`. Session proof: an
imported diagram produces the same result as the same workflow built on the board.

## APP-BE-062 — Import a supported BPMN subset

Priority: P2
Status: BLOCKED by APP-BE-049, APP-BE-054 and APP-BE-055
Area: workflows/domain, workflows/application
Depends-On: APP-BE-049, APP-BE-054, APP-BE-055
Related: APP-BE-063
Change-Record: None

### Goal

BPMN diagrams compile into the existing graph, which stays the only format the engine runs.

### Context

- No second engine. `GraphSnapshot` and `GraphValidator` remain the publication gate.
- First subset: start, end, user task, service task, exclusive and parallel gateway, call
  activity, timer and message catch events, timer boundary event, and multi-instance call activity.

### Acceptance Criteria

- Unsupported elements are rejected by name and element ID. Nothing is dropped silently.
- The original XML and layout are stored with the version and can be exported.
- XML parsing blocks external entities and oversized files.
- Test files cover every supported element and at least one unsupported element per family.

## APP-BE-063 — Provide the BPMN editor contract

Priority: P2
Status: BLOCKED by APP-BE-062
Area: designer, workflows/presentation
Depends-On: APP-BE-062
Related: None
Change-Record: None

### Goal

The frontend can offer a BPMN editor beside the existing workflow board.

### Context

- A version is authored on the board or in BPMN, not both. Two-way syncing loses detail.
- `bpmn-js` requires its bpmn.io watermark to stay visible. The owner must accept that
  before the frontend adopts it.

### Acceptance Criteria

- Save, validate, compare and publish work for BPMN drafts with the existing revision rules.
- Diagnostics name the BPMN element, so the editor can highlight it.
- Running cases can be shown on their stored diagram.

# Ideas that need an owner answer

## APP-BE-064 — Host several customers in one installation

Priority: IDEA
Status: BLOCKED by an owner decision
Area: every business table, users, storage, scheduler
Depends-On: None
Related: APP-BE-032, APP-BE-057
Change-Record: None

### Goal

Decide whether one deployment serves one organization or several.

### Context

- There is no tenant concept in the code. Adding one later changes every business table,
  unique index and query.
- One deployment per customer needs no code and is the safer default.

### Acceptance Criteria

- The owner's answer is recorded before session 7 goes to real users.
- If several customers share an installation, a design covers data isolation, secrets,
  files, background work and per-customer limits before any implementation task is added.

# Session 10 — Release proof

## APP-BE-031 — Automate paired contracts, hosted checks and rebuilt image verification


Priority: P0
Status: BLOCKED
Verification: IMPLEMENTED
Area: backend / M5
Depends-On: APP-BE-002, APP-BE-028
Related: REPO-004; frontend ARC-04/API-01/QA-07
Decisions: None
Owner: Codex
Estimate: 2–4 person-days; confidence low-to-medium before intake
Change-Record: docs/changes/APP-BE-031.md

### Goal

Certify a concrete backend/frontend pair and actual application image instead of trusting stale checked-in API snapshots or local dependency fixes.

### Context

The local implementations, complete backend/frontend gates and real-service/browser
verification have passed. APP-BE-031 remains blocked on an actual hosted run and
reviewed immutable pair publication. APP-BE-032 retains hosted, deployed, named-provider,
live-AI and product-owner acceptance boundaries. Local checks do not establish those
outcomes. Existing D07 exceptions remain unchanged.

### Implementation sequence

1. Implement/extend backend hosted checks using pinned toolchain and disposable services. Run the same mise run check, upload sanitized diagnostics and prove warning/failure negative gates.
2. Build the runtime image from locked dependencies with the existing production install policy. Run startup/lifespan/health and a real instrumented query against the image; do not substitute the developer venv.
3. Coordinate peer SHA selection and generate actual OpenAPI from the candidate backend. Diff relevant paths, schemas, security, errors, nullable/required/defaults and binary headers; regenerate frontend contracts reproducibly.
4. Publish release-pair manifest with SHAs, hashes, dialects, migrations, seeded defaults and client release. Keep credentials and environment-specific refs out of artifacts.
5. Run the connected scenario with the candidate pair and document rolling/forward-repair constraints; a workflow file without a hosted run is implemented but not hosted-verified.

### Acceptance criteria

- A deliberately incompatible backend DTO change fails the paired check even if operation IDs are unchanged.
- The built image actually runs the tested dependency correction and API contract; clean startup has no unexpected warnings.
- Hosted logs/artifacts identify exact pair and scope; pending/unavailable hosted runs remain unverified.

### Verification and required evidence

Actual hosted backend and paired jobs, image startup and A24 negative probes; A18/A19 on the pair. mise run check locally and in CI. APP-FE-037 owns browser-specific assertions, avoiding duplicate harness development.

### Data, compatibility, rollout and peer handoff

C14 → APP-FE-001/005/037/038. Hosted permissions and infrastructure may block evidence; record rather than claiming a pass.

## APP-BE-032 — Close backend demo acceptance, restore and support handoff

Priority: P0
Status: BLOCKED
Verification: IMPLEMENTED
Area: backend / M5
Depends-On: APP-BE-029, APP-BE-030, APP-BE-031
Related: Existing QA-03–07 cross-project release scope; safeguards/restore
Decisions: None
Owner: Codex
Estimate: 3–5 person-days; confidence low-to-medium before intake
Change-Record: docs/changes/APP-BE-032.md

### Goal

Publish a truthful backend capability ledger and demonstrate the operational behavior needed for the requested application, without confusing demo readiness with production certification.

### Context

The local implementations, complete backend/frontend gates and real-service/browser
verification have passed. APP-BE-031 remains blocked on an actual hosted run and
reviewed immutable pair publication. APP-BE-032 retains hosted, deployed, named-provider,
live-AI and product-owner acceptance boundaries. Local checks do not establish those
outcomes. Existing D07 exceptions remain unchanged.

### Implementation sequence

1. Verify all APP-BE task criteria and C/A contract rows, current permission seeds, deletion policy, templates, maps and help metadata. Resolve untested critical branches before declaring scope complete.
2. Run final mise run check from the candidate tree with zero warnings and no skipped required acceptance. Run actual broker/worker/storage/scheduler, migrations and backup/restore in isolated resources; include new tables and template references.
3. Exercise service outage and safe recovery, credential/config restoration, failure logging fallback and reconciliation of external effects. Do not resume dispatch after restore until the sandbox/provider effect state is reconciled.
4. Create operator/startup/reset/runbook and support handoff with known limits, seed/default versions, exact pair, role accounts provisioned privately and named owner roles TBD until assigned.
5. Record DEMO_READY only after paired frontend evidence is attached. Live-vendor/live-AI and user acceptance remain separately signed gates; do not upgrade them from a local simulated pass.

### Acceptance criteria

- All mandatory scenario IDs have actual evidence or the capability is explicitly not accepted; no paper-only closure.
- A restored isolated environment preserves pins/private objects and new personal/notification/calendar/support records under current access rules.
- The final report states what is implemented, verified, demo-ready, deployed and user-accepted separately.

### Verification and required evidence

Full check, real-service suite, disposable restore and paired demonstration. A01–A26. APP-FE-038 supplies browser/user acceptance evidence but is not a precondition to backend-only checks (avoid circular task dependency).

### Data, compatibility, rollout and peer handoff

Product owner signoff is required for USER_ACCEPTED. No RPO/RTO, tenancy, compliance or production throughput guarantee is inferred.

# Session 11 — Private assistant

## APP-BE-033 — Define private conversation and proposal contracts with durable ownership

Priority: P1
Status: BLOCKED until current-pair intake and conversation schema upgrade mechanism are recorded
Area: conversations/domain, application, data, presentation
Depends-On: APP-BE-001, APP-BE-003, APP-BE-008
Related: APP-BE-007/010/015, APP-FE-039/040, C15
Change-Record: None
Owner: Backend role — TBD
Provisional effort: 4–7 person-days; low-to-medium confidence, not agent runtime.

### Goal and scope

Private starter+assistant room, bounded ordered user/assistant messages, durable turns, typed action proposals and safe read APIs. No multiparty membership, general workflow editing through chat, arbitrary tool calls or silent job execution.

### Implementation steps

1. Record the exact actor, client, agent/workflow pins, privacy/retention and archive semantics; confirm which existing resource resolver kinds need extension.
2. Implement constrained BaseDTO request/response models, canonical enums and typed content/proposal unions. Separate raw persisted protected text from safe event/correlation projections.
3. Add unique keys for conversation+client message and proposal confirmation identity. Lock or atomically sequence room turns; choose bounded ordered queuing or conflict-on-concurrent-turn and document it.
4. Implement user-only message ingestion and read/search with live/ownership criteria before count/paging; the browser cannot choose another owner or system/assistant role.
5. Stage a turn reference through existing task infrastructure in the same transaction; do not call the model in the route transaction.
6. Export en/fa OpenAPI and documented examples/errors; add current contracts to the paired manifest and permission catalog without auto-granting privileges.

### Acceptance and verification

A31–A33: foreign user enumeration/read/mutation fails; identical message replay has one turn; altered replay conflicts; concurrent tabs cannot corrupt ordering; archived rows disappear from ordinary lists; payload/log bounds and actor cleanup demonstrated. Tests include real PostgreSQL transaction races and HTTP authorization. `mise run check` plus new required non-skipping conversation profile; preserve exact current warning label. Record migration/restore support and rollback/forward repair.

### Frontend handoff

Exact C15 schema/hash, current permission keys, sample ordinary actor fixtures, state/available-action matrix, pagination behavior, safe error codes and immutable version information. Never hand off proposed examples as live test captures.

## APP-BE-034 — Execute bounded assistant turns through governed AI and the existing workflow engine

Priority: P1
Status: BLOCKED by APP-BE-033 and approved model/data configuration
Area: conversations/application, ai/application, step_types, processes
Depends-On: APP-BE-033
Related: APP-BE-019/021/022, APP-FE-039/042, C15
Change-Record: None
Owner: Backend/AI role — TBD
Provisional effort: 5–9 person-days; low confidence.

### Goal and scope

For one persisted turn, produce a validated answer, clarification or action proposal using only permitted context. Reuse AI budget/reservation/provider owners and bounded workflow execution; do not turn the existing AI_DECISION handler into an incompatible freeform chat contract.

### Implementation steps

1. Register a new versioned assistant-turn handler/profile only after checking the locked SDK's actual typed-output/history APIs. Retain old published handler behavior.
2. Build a bounded context projection from explicitly approved help and currently readable resources. Pin source identities/hashes and record minimal metadata; no implicit publisher/superuser access.
3. Reserve one logical model budget before dispatch, bind message/turn identity and typed output schema; duplicates cannot authorize a second model request.
4. Validate result type and source references. Invalid or unsafe output cannot reach an action dispatcher. Clarifications persist no business object.
5. Persist protected response/history and safe failure state separately from generic process logs. Cancellation/late callbacks cannot resurrect a cancelled turn or update a different actor/turn.
6. Add explicit manual/no-provider fallback and synthetic test mode labeling. Live provider tests are opt-in and budgeted; no secret resolution from workstation auth state.

### Policy dependency

Use the existing approved AI runtime and the evaluation/reservation rules owned by APP-BE-025. Completing an answer-only or self-task intent profile does not require a procurement operation. A live model/data/price policy is still a real prerequisite; synthetic construction tests cannot replace it.

### Acceptance and verification

A32–A34/A43: bounded history, adversarial retrieved text, timeout, unknown usage, duplicate delivery, revocation and cancellation. Approved answers use real accessible sources; proposals have no side effects. Pure fake-adapter evaluation is labeled deterministic; one approved live evaluation is separate from application contract correctness. Required worker/DB profile and full gate; no paid retry on uncertainty.

### Handoff

Result union, structured citations, turn states, polling/cancellation behavior, feature readiness and meaningful local fixtures. Do not return hidden chain-of-thought or unrestricted tool history.

## APP-BE-035 — Confirm a proposal and create one real self task or eligible draft

Priority: P1
Status: BLOCKED by C15 plus approved action/principal policy
Area: conversations/application, requests/application, work_items
Depends-On: APP-BE-033, APP-BE-034
Related: APP-BE-005/028, APP-FE-040, C15
Change-Record: None
Owner: Backend role — TBD
Provisional effort: 3–6 person-days; low-to-medium confidence.

### Goal and scope

A confirmed typed proposal creates exactly one permitted business request/self HUMAN_TASK or an eligible draft, with a durable receipt. It cannot assign arbitrary people, bypass required review, publish a workflow or execute generic code.

### Implementation steps

1. Implement an allowlisted application action registry mapping semantic operation/version to typed payload, current permissions, validator, executor and result projector. No browser/model Celery task names or handler imports.
2. Bind proposal expiry, revision, canonical payload hash and version pins. Use server-derived actor/client and exact source resources.
3. Implement confirmation with atomic lock/unique receipt and operation-specific idempotency; identical committed replay resolves the same result with fresh refs and rechecks authority.
4. Use RequestService and the normal process/HUMAN_TASK path for self tasks. For starter-specific assignments, use supported interface binding or add a tested explicit starter policy; never seed all users' tasks to the one fixed demo requester.
5. Preserve differences between create-now/due-later, draft creation and submission. Changed proposal fields require a new reviewed revision.
6. Emit the mapped notification and safe audit evidence transactionally. UI result is a real created resource, not a prose claim that creation succeeded.

### Policy dependency

Freeze the narrow self-task/draft authority as part of C15 using the same operation-policy owner as APP-BE-022. Do not require the unrelated procurement sandbox to exist before a safe self-task can be developed. Any protected procurement effect additionally requires completed APP-BE-021/022 and its exact approval evidence.

### Acceptance and verification

A35–A37: confirm/dismiss, double click, lost response, stale proposal, revoked resources, tampered actor/assignee, required independent approval and hidden fields. Inspect resulting request/process/work item and receipt in real PostgreSQL/HTTP tests. Run full gate plus the new required profile. No detached work-item rows, admin grant or duplicate effect.

### Handoff

Purpose-built form fields, preview summary, available actions, exact confirm body/errors and created-resource locator contract. A generic JSON textarea is not an acceptable frontend completion.

## APP-BE-036 — Schedule, cancel and reschedule owned approved actions durably

Priority: P1
Status: BLOCKED by confirmed action contract and schema/time policy
Area: tasks/application, conversations/application, calendar integration
Depends-On: APP-BE-033, APP-BE-035, APP-BE-017
Related: APP-BE-024/027, APP-FE-041, C16
Change-Record: None
Owner: Backend role — TBD
Provisional effort: 5–9 person-days; low confidence.

### Goal and scope

An ordinary user schedules only an allowed operation on their permitted data, at an exact reviewed instant, without task-admin permission. Persistent clocked schedules/outbox handle delay; no long-lived sleep/ETA queue.

### Implementation steps

1. Create an owned scheduled-action aggregate/receipt with operation/version, exact payload/resource pins, aware UTC instant, original IANA timezone/local intent, late policy, generation and execution links.
2. Validate ambiguity, past times, DST gaps/folds, horizon/expiry and operation-specific grace. State the accepted late policy rather than promise exact-clock execution.
3. Stage through existing PeriodicTaskEntity/database scheduler and fixed registered task mapping. Extract application orchestration from current admin routes only as needed; admin HTTP routes remain unchanged in authority.
4. Implement current-ref/command-key cancel and reschedule before irreversible start. Disable old occurrence and increment/fence generation in the same transaction. Do not invent clocked_at in the old update DTO.
5. At worker dispatch recheck owner/access/operation/connection pins and generation; duplicate deliveries resolve one business intent; retry/unknown-effect treatment is inherited from the operation.
6. Expose owner-only search/detail and current status/actual timings/result. Project safe events into calendar/inbox without duplicating scheduling or silently altering work-item due dates.

### Acceptance and verification

A38–A42: DST/time conversion, cancellation races, task queued before cancellation, reschedule with stale revision, stopped worker/scheduler, actual configured broker outage, delayed dispatch, duplicate delivery and revocation. Use deterministic time tests plus an owned actual clocked worker run. Require no skips in this service profile; full gate and receipt evidence. Human task due-date checks remain separate.

### Handoff

Exact C16 DTOs/current refs/statuses, time-display examples, late-policy labels, allowed cancel/reschedule states, scheduling permission keys and retry-safe operation matrix.

## APP-BE-037 — Produce an authorized summary/report and record action outcomes

Priority: P1
Status: BLOCKED by owned action dispatch
Area: reporting/application, tasks, conversations, notifications/support
Depends-On: APP-BE-035, APP-BE-036, APP-BE-014, APP-BE-015, APP-BE-027
Related: APP-FE-040/041, C15/C16
Change-Record: None
Owner: Backend role — TBD
Provisional effort: 4–7 person-days; low confidence.

### Goal and scope

A concrete immediate/scheduled allowed operation generates a private bounded report or summary and returns an actual receipt/link. This supplies a useful background action rather than only system.ping.

### Implementation steps

1. Choose an existing code-owned report definition and permitted data projection; pin it into the proposed summary operation. Do not introduce arbitrary SQL, columns, external URLs or raw templates.
2. Run through the existing reporting queue/output owner with limits and cancellation. Check resource visibility at execution and download, not only at schedule creation.
3. Commit final result/receipt and mapped event atomically where possible; object-storage effects use existing cleanup/reconciliation semantics.
4. Append conversation/schedule notification mappings with stable identities, current recipient authority and no private report contents in external messages.
5. Record failed/unknown operation through existing support episode rules, avoiding recursive reporting when the sink/delivery fails.
6. Provide explicit difference between queued, running, ready, denied, failed, missed and unknown through the actual new DTOs.

### Acceptance and verification

A39–A43: real private artifact/structured summary, duplicate dispatch, expired/revoked report source, bounded size, failed storage, late acknowledgment and truthful persistence receipt. Scheduler/worker success must link to the actual result, not only a count. Full gate and required real reporting/storage profile; no paid summarization implied unless explicitly configured.

## APP-BE-038 — Seed and verify the private assistant plus connected showcase

Priority: P1
Status: BLOCKED until new conversation/action implementations exist
Area: requests/demo, delivery/testing, operations documentation
Depends-On: APP-BE-005, APP-BE-028, APP-BE-029, APP-BE-031, APP-BE-034, APP-BE-035, APP-BE-036, APP-BE-037
Related: APP-FE-037/043, C17
Change-Record: None
Owner: Backend/QA roles — TBD
Provisional effort: 4–7 person-days; low confidence; excludes earlier existing-task closure.

### Goal and scope

The rich profile installs the actual private assistant workflow and sample task/scheduled-summary paths; an owned paired rehearsal proves them. No chat-looking placeholder, direct fake execution rows or paid call during seeding.

### Implementation steps

1. Register assistant.workspace/1 and scheduled-summary scenarios with complete schemas, labels, graph/layout/version pins, personas and prerequisite checks.
2. Seed deterministic definition/sample context only; use real user commands for acceptance. Synthetic AI and real approved AI must be visibly distinct modes.
3. Execute A27–A46 with committed pair, ordinary actors and real scheduler/worker/storage/sandbox. Test both expected and denied/fault paths.
4. Extend owned reset inventory to conversations/actions/schedules/receipts and preserve non-demo resources. Archive does not imply job cancellation.
5. Restore isolated data/object/credential/configuration backup and demonstrate original pins/current access before dispatch resumes.
6. Capture safe scenario output, gate labels/exceptions, source/contract hashes, manual browser limitations and owner acceptance separately.

### Acceptance and verification

A44–A46 and all prerequisite scenarios. A new person follows the documented mise plan/seed/verify sequence, builds an editable workflow, starts a private conversation, confirms a self task, schedules a summary, observes a real receipt, and repeats the owned demo safely. Full backend/frontend gates and actual browser evidence are mandatory. No DEMO_READY until the whole requested profile succeeds.
