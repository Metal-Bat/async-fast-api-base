# Session 6 — Safe access for workflow designers

Status and priority are on the board in [BACKLOG.md](../../BACKLOG.md). This file holds the details.

Logic: a designer can change drafts, a publisher can change what is live, and an operator can
change running cases. No role gets another's power by accident.

1. 061: get the owner's answer first, because it affects who should publish.
2. 059: split the permissions and migrate existing holders.
3. 060: add the test run with all outside effects replaced.

Start in `users/application/authorization.py`, `workflows/presentation/routes.py` and
`designer/`. Session proof: a designer tests a draft but cannot publish it.

## APP-BE-061 — Decide which identity automated steps use

Area: processes/application, users, integrations
Depends-On: None
Related: APP-BE-059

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

Area: users/application, workflows/presentation, processes/presentation
Depends-On: None
Related: APP-BE-060, APP-BE-061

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

Area: designer, processes/application
Depends-On: APP-BE-044, APP-BE-049
Related: APP-BE-046, APP-BE-059

### Goal

Authors can see where a case would go before publishing.

### Acceptance Criteria

- A test run uses the same graph and expression rules as real execution.
- API calls, notifications and AI steps return chosen example results. Nothing is sent.
- The author can choose each human outcome, trigger a timeout and simulate an API failure.
- Test runs are kept apart from real cases, reports and work lists, and expire.
