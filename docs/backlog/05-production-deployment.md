# Session 5 — Production deployment

Status and priority are on the board in [BACKLOG.md](../../BACKLOG.md). This file holds the details.

Logic: prove recovery before proving speed. An installation that cannot be restored is not ready.

1. 057: production command and image, then the Compose profile, then backup and restore.
2. 058: metrics first, then alert rules, then stop each service on purpose.

Start in `compose/`, `docker-compose.yml` and `tests/integration/test_runtime_image.py`.
Session proof: restore on a clean server and finish a waiting case.

## APP-BE-057 — Provide a production image and Compose profile

Area: compose, deployment documentation
Depends-On: None
Related: APP-BE-031, APP-BE-032, APP-BE-058

### Goal

A clean server can run the product without development settings.

### Context

- `compose/backend/start` runs `fastapi dev`, also when debugging is off.
- Coordinate with the runtime image check in APP-BE-031. Do not build a second image pipeline.

### Acceptance Criteria

- The production profile uses a production server command, several API workers, health
  checks, restart rules and graceful shutdown.
- It has no source mounts or debug port. Databases, brokers, pgAdmin and Flower are not public.
- Migrations run once, before new application containers start.
- Startup fails on missing or example secrets. Encryption keys are backed up separately.
- A rehearsal restores PostgreSQL and object storage, then finishes a case that was waiting
  when the backup was made.

## APP-BE-058 — Report stuck work before users do

Area: core/observability, processes, operations documentation
Depends-On: APP-BE-040
Related: APP-BE-047, APP-BE-057

### Goal

Operators learn about stuck cases and stopped workers from an alert.

### Acceptance Criteria

- Metrics cover open incidents, late deadlines, oldest outbox message, queue length, API
  failure rate and scheduler activity.
- Example alert rules exist, each with a runbook step.
- Stopping a worker and stopping the scheduler each raise an alert in a rehearsal.
- Metric labels contain no user, case or URL values.
