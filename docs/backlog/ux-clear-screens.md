# UX session — Clear screens for ordinary users

Status and priority are on the board in [BACKLOG.md](../../BACKLOG.md). This file holds the details.

Logic: show people what they need to do, not how the system works.

1. 065: add the missing names in the backend, then show them in the frontend.
2. 066: reorder the request and task pages so the form comes first.
3. 067: rename and regroup the step settings. Session 2 adds its API step to this panel.
4. 068: reduce going live to Save and Publish.
5. 069 and 070: simplify lists, then fix the small display problems.

Most of this work is in the frontend repository, `Metal-Bat/angular-base`. Follow that
repository's own rules and checks there. Keep English, Persian and Arabic text, right-to-left
layout, keyboard use and phone size working in every task.

Evidence: frontend commit `03a6228`, built and viewed on 2026-12-29 with the repository's sample
data at 1440x900 and 390x844. Dark mode, real data and real users were not checked.

Session proof: two people who are not developers each complete a task and publish a simple
approval workflow without help. Record where they got stuck, and turn each point into a task.

## APP-BE-065 — Give every task and request a meaningful name

Area: work_items, requests; frontend operations lists
Depends-On: None
Related: APP-BE-066, APP-BE-069

### Goal

People can tell their tasks apart without opening them.

### Context

- The inbox shows "Task · OPEN · Oct 15, 2026, 12:30 PM". The title is built in `case-list.ts`
  from the kind, status and creation date.
- `WorkItemDTO` and `BusinessRequestDTO` have no display name, step name or requester name, so
  the frontend cannot show a better one.

### Acceptance Criteria

- Each row shows what to do, what it is about and who asked, such as "Approve purchase: Laptop,
  from Sara". It also shows the due date.
- A workflow author can choose which form fields appear in the name. Without a choice, the name
  uses the step and request type.
- Names follow the reader's language and never reveal a field that the reader may not see.
- Search finds tasks by name. Loading a page of the list does not add one query per row.
- The same name appears in the task page, notifications and calendar.

## APP-BE-066 — Put the form first on request and task pages

Area: frontend operations pages
Depends-On: None
Related: APP-BE-065

### Goal

People see what to fill in or decide as soon as the page opens.

### Context

- On the request page the first field starts about 907 px down, below a 900 px high window.
- Dates, "Pinned definitions", "Form version" and "Technical details" come before it.

### Acceptance Criteria

- At 1440x900 the first field is visible without scrolling. On a phone it comes directly after
  the title and status.
- The page title is the name of the request or task, not "Request detail".
- Dates and activity come after the form or beside it. Version and technical details are closed
  by default and shown only to people who can use them.
- The main action stays reachable while scrolling a long form.
- A read-only page shows the submitted answers first.

## APP-BE-067 — Use plain language in the workflow designer

Area: frontend studio; step_types metadata and translations
Depends-On: None
Related: APP-BE-044, APP-BE-068

### Goal

A person who is not a developer can set up a step.

### Context

- The panel shows "Conversion Key", "Apply typed configuration", "Typed connections",
  "Branch and loop policy" and "Registered step details". Steps show "Control in",
  "Control out", "INPUT" and "OUTPUT".
- Some labels come from backend step metadata, so both repositories need changes.
- ENABLES APP-BE-044. Finish this first, or the API call step inherits the same confusing panel.

### Acceptance Criteria

- Every step setting has a plain name, a one-line explanation and an example. Known values are
  chosen from a list, not typed.
- The panel shows the common settings first. Everything else is under one "Advanced" section.
- Changes in the panel apply directly and can be undone. There is no separate Apply button.
- Data connections are hidden on the canvas until the author asks for them. Each connection
  reads as a sentence, such as "Amount comes from the request form".
- Problems name the step, say what is wrong and how to fix it.
- Stored graphs, checksums and published versions do not change.

## APP-BE-068 — Go live with Save and Publish only

Area: frontend studio; workflows/application/workspace.py, workflows/presentation
Depends-On: APP-BE-067
Related: APP-BE-059

### Goal

Authors do not need to know about workspaces or promotion.

### Context

- Today an author applies the settings, saves the workspace, validates, promotes and publishes.
- Keep the internal steps and their safety checks. Only the author's steps are reduced.
- When APP-BE-059 separates the roles, Publish becomes "Send for approval" for designers.

### Acceptance Criteria

- Publish saves, checks and promotes the draft, shows what will change, and asks once for
  confirmation.
- If a check fails, nothing goes live and the author sees the problems on the canvas.
- Drafts save automatically, and incomplete drafts can be saved. A conflict with another editor
  never overwrites work silently.
- A lost response or a second click cannot publish twice.
- The words "workspace" and "promote" no longer appear in the normal flow.

## APP-BE-069 — Simplify list pages

Area: frontend shared list controls
Depends-On: APP-BE-065
Related: None

### Goal

The list is the main thing on a list page.

### Context

- The inbox puts views, saved views, Apply, Columns, View actions and Filters above the rows.

### Acceptance Criteria

- The normal view shows search, one filter button and the main action. Columns, saved views and
  reports are in one menu.
- The inbox has clear tabs, such as "To do", "Mine" and "Done".
- Active filters are visible and can be removed one at a time.
- All list pages use the same layout and paging. Existing saved views keep working.
- An empty list says why it is empty and what to do next.

## APP-BE-070 — Fix small display problems

Area: frontend dashboard, workflow designer
Depends-On: None
Related: APP-BE-066

### Goal

Details do not make the product look unfinished.

### Acceptance Criteria

- The dashboard shows "5 requests" instead of "5 count", and durations in readable units, such
  as "1 min 12 s" instead of "72 seconds".
- "As of", "Unknown values" and the date range appear once, not on every card.
- The Redo button in the designer has a visible icon at phone size.
- Status values such as OPEN and UNVERIFIED are shown as normal translated words.
- Dark mode is reviewed on the same screens, and problems found there are listed as new tasks.
