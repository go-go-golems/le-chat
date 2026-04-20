---
Title: Diary
Ticket: EVT-STREAM-010
Status: active
Topics:
    - architecture
    - backend
    - implementation
    - migration
    - onboarding
    - webchat
DocType: reference
Intent: long-term
Owners: []
RelatedFiles:
    - Path: le-chat/ttmp/2026/04/20/EVT-STREAM-010--phase-6-webchat-migration-and-compatibility-regression-lab/design-doc/01-phase-6-implementation-plan.md
      Note: Main Phase 6 implementation guide and slice order.
    - Path: le-chat/ttmp/2026/04/20/EVT-STREAM-010--phase-6-webchat-migration-and-compatibility-regression-lab/design-doc/03-current-cmd-web-chat-behavior-inventory.md
      Note: Current behavior inventory used to ground the first execution slice.
    - Path: le-chat/ttmp/2026/04/20/EVT-STREAM-010--phase-6-webchat-migration-and-compatibility-regression-lab/design-doc/04-preserve-change-drop-matrix.md
      Note: Preserve/change/drop decisions for the cutover.
    - Path: le-chat/ttmp/2026/04/20/EVT-STREAM-010--phase-6-webchat-migration-and-compatibility-regression-lab/tasks.md
      Note: Concrete execution checklist for the ticket.
ExternalSources: []
Summary: "Detailed implementation diary for the Phase 6 cmd/web-chat port onto evtstream, including doc updates, code changes, failures, tests, browser validation, and commit checkpoints."
LastUpdated: 2026-04-20T11:40:00-04:00
WhatFor: "Record the implementation journey for the Phase 6 cutover in enough detail that another contributor can review, continue, and validate the work."
WhenToUse: "When implementing or reviewing Phase 6 work and needing an exact step-by-step narrative with commands, failures, and follow-ups."
---

# Diary

## Goal

This diary captures the actual execution of Phase 6: turning the `cmd/web-chat` migration plan into concrete slices, updating the ticket as work becomes real, and recording the code/doc/testing trail needed to continue the port safely.

## Step 1: Turn the Phase 6 ticket into an executable work plan

The ticket already had strong architectural docs, but it still needed to become something we could actually execute slice by slice. I used this step to turn the ticket from a high-level migration plan into a concrete working guide, then immediately grounded it with the current app behavior inventory and an explicit preserve/change/drop matrix.

This step does not yet change the runtime code. It changes the quality of the implementation loop. That matters because the main risk in Phase 6 is no longer “missing ideas.” The main risk is doing a lot of work without a tight enough execution order or without recording what was actually preserved, replaced, or dropped.

### Prompt Context

**User prompt (verbatim):** "ok, concrete implementation guide in 010 and update the tasks as well. then work on it task by task, committing at appropriate intervals as you go, and keeping a detailed diary. We might want to test things in the browser for real as we go. use the gpt-5-nano-low inference profile"

**Assistant interpretation:** Update EVT-STREAM-010 so it contains a truly executable implementation plan, rewrite the task list to match that plan, start doing the work in order, and maintain a detailed diary plus focused commits along the way.

**Inferred user intent:** Make Phase 6 real work rather than an abstract design artifact, and enforce disciplined progress with documentation, browser validation, and regular commit boundaries.

**Commit (code):** pending — docs-only planning step before the first focused commit

### What I did
- Added a concrete slice-by-slice implementation guide to `design-doc/01-phase-6-implementation-plan.md`.
- Created `design-doc/03-current-cmd-web-chat-behavior-inventory.md` to inventory the current frontend-visible and runtime-visible behavior that matters for the cutover.
- Created `design-doc/04-preserve-change-drop-matrix.md` to classify what should survive as product behavior and what should be replaced or dropped.
- Started this diary under `reference/01-investigation-diary.md`.
- Planned to update `tasks.md`, `index.md`, and `changelog.md` in the same docs slice before the first commit.
- Used source reads from:
  - `pinocchio/cmd/web-chat/README.md`
  - `pinocchio/cmd/web-chat/main.go`
  - `pinocchio/pkg/webchat/http/api.go`
  - current ticket docs under EVT-STREAM-010

### Why
- The old task list was too coarse to support the “work task by task with commits” workflow the user asked for.
- The port needs a current-state inventory before implementation starts; otherwise the team will argue from memory about what the app actually does.
- The preserve/change/drop matrix is the fastest way to keep the frontend and backend from drifting into accidental, undocumented behavior changes.

### What worked
- The existing Phase 6 docs were strong enough that they could be turned into an execution plan without rethinking the whole architecture.
- `cmd/web-chat/README.md` and `main.go` were enough to build a grounded first-pass inventory of routes and runtime flow.
- The frontend guide already pointed in the correct direction, so the new concrete guide could align with it rather than contradict it.

### What didn't work
- `docmgr doc add --ticket EVT-STREAM-010 --doc-type reference --title "Diary"` failed because there are two EVT-STREAM-010 workspaces in `le-chat` and ticket resolution is ambiguous.

Exact command:

```bash
cd le-chat && docmgr doc add --ticket EVT-STREAM-010 --doc-type reference --title "Diary"
```

Exact error:

```text
Error: failed to find ticket directory: ambiguous ticket index doc for EVT-STREAM-010 (got 2)
```

- Because of that ambiguity, I switched to writing the diary file directly inside the intended Phase 6 ticket workspace.

### What I learned
- The duplicate EVT-STREAM-010 workspace is not just a `doctor` annoyance; it also breaks ticket-scoped `docmgr` creation commands.
- The migration ticket is mature enough that the next biggest value comes from operationalizing it: exact slice order, exact validation points, exact commit cadence.

### What was tricky to build
- The tricky part was not technical complexity inside the codebase yet. The tricky part was architectural precision: turning “do this in slices” into a slice order that is concrete enough to execute but still honest about what remains undecided.
- The inventory/matrix docs had to walk a line between preserving product behavior and refusing to preserve legacy wire/runtime details. That distinction is easy to say and surprisingly easy to muddy if the docs are not explicit.

### What warrants a second pair of eyes
- The new slice ordering in `design-doc/01-phase-6-implementation-plan.md` should be reviewed to make sure it matches the team’s tolerance for temporary parallel seams during migration.
- The preserve/change/drop matrix should be reviewed before too much code is written, because it defines what counts as success versus intentional divergence.

### What should be done in the future
- Finish the ticket/task/changelog updates for this docs slice.
- Commit the docs slice.
- Start the next task by implementing the first real code slice: evolve the current `evtstream` chat example into an app-grade package suitable for `cmd/web-chat`.

### Code review instructions
- Start with `design-doc/01-phase-6-implementation-plan.md`, especially the new concrete slice order.
- Then read `design-doc/03-current-cmd-web-chat-behavior-inventory.md` and `design-doc/04-preserve-change-drop-matrix.md` together.
- Validate that the updated `tasks.md` matches the execution order in the main guide.

### Technical details
- Key source reads for this step:
  - `pinocchio/cmd/web-chat/README.md`
  - `pinocchio/cmd/web-chat/main.go`
  - `pinocchio/pkg/webchat/http/api.go`
- Relevant failed docmgr command:

```bash
cd le-chat && docmgr doc add --ticket EVT-STREAM-010 --doc-type reference --title "Diary"
```
