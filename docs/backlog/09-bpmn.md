# Session 9 — BPMN

Status and priority are on the board in [BACKLOG.md](../../BACKLOG.md). This file holds the details.

Logic: BPMN is another way to write the existing graph, not another engine.

1. 062: parse and reject first, then compile one element family at a time, each with a file
   that must pass and a file that must fail.
2. 063: add editor endpoints only after import is stable.

Start in `workflows/application/validation.py` and `workflows/domain/`. Session proof: an
imported diagram produces the same result as the same workflow built on the board.

## APP-BE-062 — Import a supported BPMN subset

Area: workflows/domain, workflows/application
Depends-On: APP-BE-049, APP-BE-054, APP-BE-055
Related: APP-BE-063

### Goal

BPMN diagrams compile into the existing graph, which stays the only format the engine runs.

### Context

- No second engine. `GraphSnapshot` and `GraphValidator` remain the publication gate.
- First subset: start, end, user task, service task, exclusive and parallel gateway, call
  activity, timer and message catch events, timer boundary event, and multi-instance call activity.

### Acceptance Criteria

- Unsupported elements are rejected by name and element ID. Nothing is dropped silently.
- The original XML and layout are stored with the version and can be exported.
- XML parsing blocks external entities and oversized files.
- Test files cover every supported element and at least one unsupported element per family.

## APP-BE-063 — Provide the BPMN editor contract

Area: designer, workflows/presentation
Depends-On: APP-BE-062
Related: None

### Goal

The frontend can offer a BPMN editor beside the existing workflow board.

### Context

- A version is authored on the board or in BPMN, not both. Two-way syncing loses detail.
- `bpmn-js` requires its bpmn.io watermark to stay visible. The owner must accept that
  before the frontend adopts it.

### Acceptance Criteria

- Save, validate, compare and publish work for BPMN drafts with the existing revision rules.
- Diagnostics name the BPMN element, so the editor can highlight it.
- Running cases can be shown on their stored diagram.
