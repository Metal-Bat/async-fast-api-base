# Session 1 — Parallel branches and failures

Status and priority are on the board in [BACKLOG.md](../../BACKLOG.md). This file holds the details.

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

Area: processes/application
Depends-On: None
Related: APP-BE-040, APP-BE-048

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

Area: processes/domain, processes/application, processes/presentation
Depends-On: APP-BE-039
Related: APP-BE-041, APP-BE-047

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

Area: processes/application
Depends-On: APP-BE-040
Related: APP-BE-054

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
