# Session 2 — API call step: define and run

Status and priority are on the board in [BACKLOG.md](../../BACKLOG.md). This file holds the details.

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

Area: docs/delivery, integrations/domain
Depends-On: None
Related: APP-BE-021, APP-BE-022, APP-BE-043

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

Area: integrations/domain, application, data, presentation
Depends-On: APP-BE-042
Related: APP-BE-044, APP-BE-046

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

Area: step_types, processes/application, integrations/application
Depends-On: APP-BE-040, APP-BE-043, APP-BE-067
Related: APP-BE-045, APP-BE-050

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
