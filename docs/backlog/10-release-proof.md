# Session 10 — Release proof

Status and priority are on the board in [BACKLOG.md](../../BACKLOG.md). This file holds the details.

## APP-BE-031 — Automate paired contracts, hosted checks and rebuilt image verification


Blocker: see Context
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

Blocker: see Context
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
