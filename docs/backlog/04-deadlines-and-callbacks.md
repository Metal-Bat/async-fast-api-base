# Session 4 — Deadlines, callbacks and events

Status and priority are on the board in [BACKLOG.md](../../BACKLOG.md). This file holds the details.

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

Area: work_items, processes/application, scheduler
Depends-On: APP-BE-039
Related: APP-BE-049, APP-BE-055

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

Area: workflows/domain, workflows/application, processes/application
Depends-On: APP-BE-048
Related: APP-BE-062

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

Area: processes/application/waits.py
Depends-On: None
Related: APP-BE-050, APP-BE-053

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

Area: processes/application, integrations/presentation
Depends-On: APP-BE-044, APP-BE-048, APP-BE-051
Related: APP-BE-053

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
