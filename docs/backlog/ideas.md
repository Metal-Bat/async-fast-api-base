# Ideas that need an owner answer

Status and priority are on the board in [BACKLOG.md](../../BACKLOG.md). This file holds the details.

## APP-BE-064 — Host several customers in one installation

Area: every business table, users, storage, scheduler
Depends-On: None
Related: APP-BE-032, APP-BE-057

### Goal

Decide whether one deployment serves one organization or several.

### Context

- There is no tenant concept in the code. Adding one later changes every business table,
  unique index and query.
- One deployment per customer needs no code and is the safer default.

### Acceptance Criteria

- The owner's answer is recorded before session 5 goes to real users.
- If several customers share an installation, a design covers data isolation, secrets,
  files, background work and per-customer limits before any implementation task is added.
