# Engineering Backlog

This page is the board: what to do, in what order, and what is waiting. Task details are in
`docs/backlog/`, one file per session. Read this page and one session file, not all of them.

**Next task: APP-BE-039**, in [Session 1](docs/backlog/01-branches-and-failures.md).

## Owner answers needed

Answer with "accept" to take the suggestion.

| # | Question | Suggestion | Unblocks |
| --- | --- | --- | --- |
| 1 | Who may define API operations? | Administrators only; designers choose from the list | 042 |
| 2 | May API calls reach private network addresses? | No, except hosts listed in deployment settings | 042 |
| 3 | Are API response bodies stored? | Yes: masked, size-limited and with an expiry date | 042 |
| 4 | Which identity do automated steps use? | Keep decision D04 with a dedicated publishing account | 061 |
| 5 | Will one installation host several customers? | No, use one installation per customer | 064 |

## Now: a usable product

Finish these in order. They give the most value and the rest depends on them.

### Session 1: Parallel branches and failures

Result: One branch can fail, be retried or be cancelled without losing the others. [Details](docs/backlog/01-branches-and-failures.md)

| ID | Task | Priority | Status | Waits for |
| --- | --- | --- | --- | --- |
| 039 | Address one exact branch when a wait times out or fails | P0 | READY | - |
| 040 | Hold a failed step as an incident instead of failing the whole case | P0 | BLOCKED | 039 |
| 041 | Cancel a case together with its running child workflows | P0 | BLOCKED | 040 |

### UX session: Clear screens for ordinary users

Result: Two people who are not developers complete a task and publish a workflow without help. [Details](docs/backlog/ux-clear-screens.md)

| ID | Task | Priority | Status | Waits for |
| --- | --- | --- | --- | --- |
| 065 | Give every task and request a meaningful name | P0 | READY | - |
| 066 | Put the form first on request and task pages | P0 | READY | - |
| 067 | Use plain language in the workflow designer | P0 | READY | - |
| 068 | Go live with Save and Publish only | P1 | BLOCKED | 067 |
| 069 | Simplify list pages | P1 | BLOCKED | 065 |
| 070 | Fix small display problems | P2 | READY | - |

### Session 2: API call step: define and run

Result: A workflow calls an approved API and uses the response in the next step. [Details](docs/backlog/02-api-call-step.md)

| ID | Task | Priority | Status | Waits for |
| --- | --- | --- | --- | --- |
| 042 | Record the decision and safety rules for user-configured API calls | P0 | OWNER | Owner answers 1 to 3 |
| 043 | Let administrators define versioned API operations | P0 | BLOCKED | 042 |
| 044 | Run an API call in the middle of a process | P0 | BLOCKED | 040, 043, 067 |

### Session 3: API call step: record, test and recover

Result: An operator sees why a call failed and continues the case. [Details](docs/backlog/03-api-call-operations.md)

| ID | Task | Priority | Status | Waits for |
| --- | --- | --- | --- | --- |
| 045 | Store every API attempt with secrets masked | P0 | BLOCKED | 044 |
| 046 | Test an API operation before publishing it | P1 | BLOCKED | 045 |
| 047 | Show API calls in the case and recover from failures | P1 | BLOCKED | 040, 045 |

### Session 4: Deadlines, callbacks and events

Result: Late tasks take their own route, and slow APIs can answer hours later. [Details](docs/backlog/04-deadlines-and-callbacks.md)

| ID | Task | Priority | Status | Waits for |
| --- | --- | --- | --- | --- |
| 048 | Act on step deadlines automatically | P0 | BLOCKED | 039 |
| 049 | Route a late step instead of failing the case | P0 | BLOCKED | 048 |
| 051 | Keep events that arrive before the case is waiting | P1 | READY | - |
| 050 | Continue when a slow API answers later | P1 | BLOCKED | 044, 048, 051 |

### Session 5: Production deployment

Result: A clean server runs the product and reports trouble. [Details](docs/backlog/05-production-deployment.md)

| ID | Task | Priority | Status | Waits for |
| --- | --- | --- | --- | --- |
| 057 | Provide a production image and Compose profile | P0 | READY | - |
| 058 | Report stuck work before users do | P1 | BLOCKED | 040 |

## Later: more for designers

### Session 6: Safe access for workflow designers

Result: A non-developer drafts and tests a workflow safely. [Details](docs/backlog/06-designer-access.md)

| ID | Task | Priority | Status | Waits for |
| --- | --- | --- | --- | --- |
| 061 | Decide which identity automated steps use | P1 | OWNER | Owner answer 4 |
| 059 | Separate designing, publishing and operating | P1 | READY | - |
| 060 | Test-run a draft workflow without side effects | P1 | BLOCKED | 044, 049 |

### Session 7: Ways to start a process

Result: A schedule or webhook starts a case. [Details](docs/backlog/07-process-starts.md)

| ID | Task | Priority | Status | Waits for |
| --- | --- | --- | --- | --- |
| 052 | Start a case on a schedule | P1 | READY | - |
| 053 | Start a case from a webhook or API client | P1 | BLOCKED | 050 |

### Session 8: More workflow steps

Result: Authors repeat work per item and wait for business dates. [Details](docs/backlog/08-more-steps.md)

| ID | Task | Priority | Status | Waits for |
| --- | --- | --- | --- | --- |
| 056 | Implement or withdraw the FUNCTION step | P1 | READY | - |
| 054 | Repeat work for each item in a list | P1 | BLOCKED | 040, 041 |
| 055 | Wait until a date or working day | P2 | BLOCKED | 048 |

### Session 9: BPMN

Result: A supported BPMN file imports and runs. [Details](docs/backlog/09-bpmn.md)

| ID | Task | Priority | Status | Waits for |
| --- | --- | --- | --- | --- |
| 062 | Import a supported BPMN subset | P2 | BLOCKED | 049, 054, 055 |
| 063 | Provide the BPMN editor contract | P2 | BLOCKED | 062 |

## Parked: waiting for something outside this list

### Session 10: Release proof

Result: Hosted, restored and accepted release. [Details](docs/backlog/10-release-proof.md)

| ID | Task | Priority | Status | Waits for |
| --- | --- | --- | --- | --- |
| 031 | Automate paired contracts, hosted checks and rebuilt image verification | P0 | BLOCKED | Needs a hosted run |
| 032 | Close backend demo acceptance, restore and support handoff | P0 | BLOCKED | 031; Needs owner acceptance |

### Session 11: Private assistant

Result: A private assistant creates and schedules real tasks. [Details](docs/backlog/11-private-assistant.md)

| ID | Task | Priority | Status | Waits for |
| --- | --- | --- | --- | --- |
| 033 | Define private conversation and proposal contracts with durable ownership | P1 | BLOCKED | Needs contract intake |
| 034 | Execute bounded assistant turns through governed AI and the existing workflow engine | P1 | BLOCKED | 033; Needs approved AI model |
| 035 | Confirm a proposal and create one real self task or eligible draft | P1 | BLOCKED | 033, 034 |
| 036 | Schedule, cancel and reschedule owned approved actions durably | P1 | BLOCKED | 033, 035 |
| 037 | Produce an authorized summary/report and record action outcomes | P1 | BLOCKED | 035, 036 |
| 038 | Seed and verify the private assistant plus connected showcase | P1 | BLOCKED | 031, 034, 035, 036, 037 |

### Ideas

[Details](docs/backlog/ideas.md)

| ID | Task | Priority | Status | Waits for |
| --- | --- | --- | --- | --- |
| 064 | Host several customers in one installation | IDEA | OWNER | Owner answer 5 |

## How to run a session

1. **Pick** the first `READY` task in the session. Set it to `IN_PROGRESS` here.
2. **Confirm** the gap in the code. Correct the task if it is wrong.
3. **Prove** it with a failing test. Use real PostgreSQL for locks and a local HTTP server for API calls.
4. **Decide** four things in one line each: allowed states, who may do it, what a repeat does,
   and what a crash does.
5. **Build** domain, service, migration, route, then worker. Never edit an applied migration.
6. **Check** that published versions and running cases behave as before.
7. **Verify** with focused tests, then `mise run check`. Record real results and skips.
8. **Close** with `docs/changes/TASK-ID.md`. Then remove the task from this board and its
   session file, set tasks that waited for it to `READY`, and update **Next task**.

Limits: one session at a time, one branch per task, and new findings become new tasks. A
session is done when one end-to-end test shows its result.

Prompt to start:

```text
Work on Session N in BACKLOG.md. Read its details file and AGENTS.md only.
Do the tasks in order, one branch per task, starting with a failing test.
Stop and ask me if a task needs an owner answer.
End with: what works now, the test that proves it, and the next task.
```

## Board rules

- Status: `READY`, `IN_PROGRESS`, `BLOCKED` (waits for a task or outside event), `OWNER` (waits
  for an answer above) or `CONFLICT`. Status and priority are kept only on this page.
- IDs on the board are short for `APP-BE-nnn`. Never reuse one. The next free ID is `APP-BE-071`.
- Tasks 065 to 070 come from the UX review of 2026-12-29. They change the frontend repository,
  `Metal-Bat/angular-base`, and partly this one.
- Only unfinished work belongs here. Finished work is in `docs/changes/` and Git history.
- Current behavior: [documentation home](docs/Home.md). Decisions:
  [approved decisions](docs/delivery/approved-decisions.json). Contract artifacts:
  `docs/delivery/consistency-2026-10-09/contracts/`.
- Tasks 039 to 064 come from the owner's request of 2026-12-29: a BPMS that is deployed once and
  lets users design workflows, with a full API call step. Their gaps were found by reading
  commit `d99d63a`, not by running it, so confirm each one first.
