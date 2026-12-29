# Session 8 — More workflow steps

Status and priority are on the board in [BACKLOG.md](../../BACKLOG.md). This file holds the details.

Logic: a new step is a new versioned contract. It never changes how an existing version runs.

1. 056: smallest task, and it adds the test that protects the other two.
2. 054: build "in order" first, then "parallel", then early finish.
3. 055: build the date calculation as a pure function, then the timer version.

Start in `step_types/application/registry.py`, `processes/application/subprocess.py` and
`tests/integration/test_step_types.py`. Session proof: three reviewers from a list, two
approve and the case continues.

## APP-BE-056 — Implement or withdraw the FUNCTION step

Area: step_types, processes/application
Depends-On: None
Related: APP-BE-059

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

Area: workflows/domain, processes
Depends-On: APP-BE-040, APP-BE-041
Related: APP-BE-062

### Goal

Authors can model "ask every reviewer" or "call the API for each order line".

### Acceptance Criteria

- `FOR_EACH` runs one pinned child workflow per item, in order or in parallel, with a limit
  on items and on how many run at once.
- It can finish when all, a given number, or the first item succeeds. Remaining items are cancelled.
- Results keep the input order. One failed item opens its own incident.
- An empty list continues with an empty result.

## APP-BE-055 — Wait until a date or working day

Area: processes/application, calendar, step_types
Depends-On: APP-BE-048
Related: APP-BE-049, APP-BE-062

### Goal

Timers follow business dates, not only a number of seconds.

### Acceptance Criteria

- A new `TIMER` version accepts a delay, a date from case data, or a number of working days.
- Working days use a named calendar with a time zone and holidays. The calendar version is pinned.
- A date in the past follows an explicit rule. The current `TIMER` version is unchanged.
