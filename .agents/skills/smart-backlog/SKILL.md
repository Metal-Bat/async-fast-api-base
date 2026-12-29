---
name: smart-backlog
description: Maintain and execute this Python project's repository-aware engineering backlog. Use whenever adding, updating, prioritizing, selecting, starting, or completing work in BACKLOG.md, including requests such as "work on backlog", "next task", or "continue" when backlog work is active.
---

# Smart Backlog

Treat `BACKLOG.md` as the board and `docs/backlog/` as the task details. The board owns order,
status, priority and owner questions. Each session file owns goals, context and acceptance criteria. Treat the repository state as the source of truth.

## Mandatory preparation

Before adding, changing, selecting, starting, or completing a backlog task:

1. Read `BACKLOG.md`, then only the session file that holds the task. Open another session file only
   for a dependency or a suspected duplicate.
2. Follow the repository's `AGENTS.md`, including graphify discovery and update requirements.
3. Inspect the relevant Python packages, public interfaces, SQLModel entities, Alembic migrations, FastAPI routes and DTOs, tests, infrastructure, and `pyproject.toml` dependencies.
4. Search `BACKLOG.md` and `docs/backlog/` for duplicates or overlap.
5. Determine dependencies, conflicts, superseded work, and the current architecture direction.

Do not add a duplicate. Update the existing task when its intended outcome matches.

## Task contract

Add one row to the right session table in `BACKLOG.md`:

```text
| ID | Task | Priority (P0/P1/P2/P3/IDEA) | Status | Waits for |
```

Status is `READY`, `IN_PROGRESS`, `BLOCKED`, `OWNER` or `CONFLICT`. Add owner decisions to the
"Owner answers needed" table. Put the details in the session file with a stable ID and this structure:

```yaml
## TASK-ID — Title

Area:
Depends-On:
Related:

### Goal

### Context

### Acceptance Criteria
```

- Keep IDs stable after creation. Never reuse a removed or completed ID.
- Use `None` for an empty `Depends-On` or `Related` field.
- Never write status or priority in a session file. Two copies drift apart.
- Keep a session small enough to finish in one sitting, with one end-to-end result.
- In `Depends-On` and `Related`, reference task IDs and label non-dependency relationships as `BLOCKS`, `ENABLES`, `RELATED`, `CONFLICTS`, or `SUPERSEDES` in `Context`.
- Write acceptance criteria as observable outcomes. Include relevant tests, migrations, API behavior, compatibility, and operational checks; do not prescribe implementation details unless they are a required contract.
- Keep `Context` concise but preserve decisions, constraints, rejected incompatible directions, and evidence a future implementer would otherwise need to rediscover.

## Priority and execution order

Priority expresses impact or urgency; it is not queue position. Calculate execution order using:

1. Correctness, security, and data-loss risk.
2. Blocking dependencies.
3. Architecture foundations.
4. Database and API contracts.
5. Features that depend on those foundations.
6. Tests and integrations.
7. Cleanup and refactoring.

A lower-priority enabling task may execute before a higher-priority dependent task. Prefer READY work that unblocks the most valuable aligned work.

## Python project compatibility

- Respect the package layers already used under `src/apps`: `domain`, `application`, `data`, and `presentation`.
- Treat SQLModel entities, Alembic migrations, FastAPI/OpenAPI contracts, `BaseDTO` snake-case wire rules, Celery task semantics, cache invalidation, localization, and public error codes as cross-task compatibility surfaces.
- Use the project's SQLAlchemy/SQLModel expression patterns and repository abstractions. Do not plan parallel abstractions that duplicate an existing interface without recording a migration or replacement path.
- Inspect `pyproject.toml` and `uv.lock` before proposing new Python dependencies. Record why an existing dependency cannot satisfy the requirement.
- Use one migration lineage consistent with the repository's current migration policy. Detect schema conflicts before selecting database work.
- Prefer focused tests that prove behavior. Use the existing `uv` and pre-commit workflows for verification.

## Conflict handling

Mark a task `CONFLICT` when it cannot safely coexist with another task or the established architecture. Record:

- The conflicting task IDs or implemented contract.
- Why they conflict.
- The architectural or compatibility consequence.
- The decision required from the user.

Do not silently choose between incompatible directions. A task waiting only on an ordinary dependency is `BLOCKED`, not `CONFLICT`.

## Implementation workflow

When starting a task:

1. Revalidate it against the repository and all READY or IN_PROGRESS tasks.
2. Confirm its dependencies are closed or already satisfied by the implementation.
3. Set it to `IN_PROGRESS` before making substantive changes.
4. Keep discoveries separated:
   - Required for the current acceptance criteria: implement now.
   - Small related improvement that reduces current complexity: include when proportionate.
   - Independent improvement: record as a separate backlog task.
   - Speculative work: record as `IDEA` only when it is concrete enough to be useful.

Do not expand an active task merely because nearby improvements exist.

## Completion workflow

Before closing a task:

1. Verify every acceptance criterion against the repository state.
2. Run the focused tests and applicable project checks. For this repository, normally include Ruff, `ty`, and pre-commit when the affected scope warrants them.
3. Run integration tests when the behavior crosses PostgreSQL, Redis, S3, Celery, or other Compose services.
4. Apply and verify any required Alembic migration using the repository's migration workflow.
5. Use the mandatory `change-journal` skill to create `docs/changes/TASK-ID.md` from final repository evidence.
6. Put the implementation location, verification performed and any material limitation in that record.
7. Only then remove the task from the board and its session file. Delete a session file and its board
   section when its last task closes. Never reuse the ID.
8. Set tasks that waited for it to `READY`, update the **Next task** line, and correct obsolete or
   conflicting tasks.
9. Run the required graphify update after code changes.

Do not close a task because work was attempted, checks were skipped, or the implementation is only partially usable.

## Selecting work

For `work on backlog`, `next task`, or `continue` while backlog work is active:

1. Start with the **Next task** line and the current session. Look wider only if it cannot proceed.
2. Build the dependency order.
3. Exclude obsolete, conflicting, and unsatisfied tasks.
4. Prefer work that resolves correctness risk or unblocks aligned foundations.
5. Select one coherent task from the current session and explain the dependency reason briefly before implementation.

Never select the first task solely because of file order or priority label.

## Current delivery decisions and verification

Reconcile the current backend `docs/delivery/approved-decisions.json` and `docs/changes/DB-002.md` before schema or verification changes. DB-002 supersedes old migration-file policy; it does not authorize shared resets, blind stamping or repeated edits to applied revisions. D07 records two exact accepted SDK warnings; a result under that policy stays VERIFIED_WITH_EXCEPTION, never strict exception-free. New exceptions require approval. A local pass still does not prove paired/browser/demo/deployed/user acceptance.

For implementation completion, run the complete final `mise run check` and task-required
scenarios. Preserve exit codes and failure evidence. Accepted backend SDK exceptions do not
excuse frontend warnings, required skipped tests, hidden output or fixture-only integration.
Documentation package installation alone does not start or complete implementation tasks.
