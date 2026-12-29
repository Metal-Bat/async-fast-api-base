# Session 3 — API call step: record, test and recover

Status and priority are on the board in [BACKLOG.md](../../BACKLOG.md). This file holds the details.

Logic: write before sending and finish after, so there is always evidence. Everything an
operator does reads from that record.

1. 045: masking first, with its own tests. Then storage, then cleanup.
2. 046: reuse the step's client. A separate test client would hide real problems.
3. 047: search and timeline first, then the recovery actions, then alerts.

Start in `integrations/data/`, `processes/application/timeline.py` and
`processes/application/recovery.py`. Session proof: an API fails, an operator finds the
call, fixes the cause and retries, and the case finishes.

## APP-BE-045 — Store every API attempt with secrets masked

Area: integrations/data, integrations/application, processes
Depends-On: APP-BE-044
Related: APP-BE-046, APP-BE-047, APP-BE-058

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

Area: integrations/application, integrations/presentation
Depends-On: APP-BE-045
Related: APP-BE-060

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

Area: integrations/presentation, processes/presentation, notifications
Depends-On: APP-BE-040, APP-BE-045
Related: APP-BE-058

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
