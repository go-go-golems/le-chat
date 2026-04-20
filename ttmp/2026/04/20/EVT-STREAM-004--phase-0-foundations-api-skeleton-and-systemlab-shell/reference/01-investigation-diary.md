---
Title: Investigation Diary
Ticket: EVT-STREAM-004
Status: active
Topics:
    - architecture
    - framework
    - event-streaming
    - implementation
    - backend
DocType: reference
Intent: long-term
Owners: []
RelatedFiles:
    - Path: /home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/evtstream/doc.go
      Note: Public package entrypoint for the new substrate.
    - Path: /home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/cmd/evtstream-systemlab/server.go
      Note: HTTP shell used to keep Systemlab separate from the substrate package.
    - Path: /home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/Makefile
      Note: Phase 0 validation targets and boundary-check commands.
ExternalSources: []
Summary: "Chronological diary for EVT-STREAM-004 covering the new evtstream package scaffold, separate Systemlab shell, boundary checks, and Phase 0 validation artifacts."
LastUpdated: 2026-04-19T23:45:00-04:00
WhatFor: "Record how the Phase 0 substrate boundary and shell app were implemented, validated, and prepared for follow-on work."
WhenToUse: "When reviewing the Phase 0 implementation, understanding the import-cycle fix, or continuing the shell and boundary work later."
---

# Diary

## Goal

Capture the implementation work for EVT-STREAM-004 so a reviewer can see exactly how the Phase 0 scaffold was built, why the public boundary was chosen, what validation passed, and what failures happened while getting the shell into a reviewable state.

## Step 1: Scaffold the public evtstream API and separate Systemlab shell

I continued the previously requested Phase 0 and Phase 1 build-out by first locking in the Phase 0 shape: a new `pkg/evtstream` package for the substrate contract and a separate `cmd/evtstream-systemlab` application that only talks to public `evtstream` seams. The goal for this step was not feature depth yet; it was to make the architectural boundary real in code.

The important constraint from the ticket set was that Systemlab must remain a separate app and must not quietly reuse `pkg/webchat` internals. I therefore treated the shell, README, validation targets, and captured status artifact as Phase 0 deliverables in their own right, even though the implementation later grew Phase 1 behavior in the same code path.

### Prompt Context

**User prompt (verbatim):** "continue"

**Assistant interpretation:** Continue the already-started Phase 0 and Phase 1 implementation work, keep the work split cleanly by ticket intent, commit the code, and record the result in detailed diary entries.

**Inferred user intent:** The user wants the planning tickets turned into real code and wants enough execution history captured that someone else can review or continue the work without re-discovering the implementation path.

**Commit (code):** 142d77bc3376e4cd5de946314304764bb093a064 — "feat(evtstream): build phase 0 shell and phase 1 in-memory lab"

### What I did
- Created the new public substrate package under `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/evtstream` with the initial contract files:
  - `doc.go`
  - `types.go`
  - `handler.go`
  - `projection.go`
  - `schema.go`
  - `hydration.go`
  - `hub.go`
  - `transport/transport.go`
- Added root-local fallback store scaffolding in `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/evtstream/noop_store.go` so `evtstream` does not import the memory hydration implementation directly.
- Added the separate Systemlab app shell under `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/cmd/evtstream-systemlab`:
  - `README.md`
  - `main.go`
  - `server.go`
  - `static/index.html`
- Chose an HTTP seam for the shell and exposed `/api/status` plus placeholder navigation for Phase 0 through Phase 6.
- Added explicit Phase 0 validation targets to `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/Makefile`:
  - `evtstream-test`
  - `systemlab-build`
  - `systemlab-run`
  - `evtstream-boundary-check`
  - `evtstream-check`
- Copied the key boundary rules into `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/cmd/evtstream-systemlab/README.md`.
- Ran the shell locally and captured the status payload as `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/ttmp/2026/04/20/EVT-STREAM-004--phase-0-foundations-api-skeleton-and-systemlab-shell/reference/02-systemlab-status.json`.

### Why
- The ticket explicitly required the new framework to be its own substrate instead of a renamed `pkg/webchat` surface.
- The separate Systemlab app is the mechanism that makes the API boundary testable instead of aspirational.
- A root-local noop store is the clean dependency-inversion fix for the `evtstream -> memory -> evtstream` import-cycle trap.
- Make targets make the boundary reviewable by command, not just by prose.

### What worked
- The new package tree compiled cleanly and gave the framework a stable home under `pkg/evtstream`.
- The Systemlab shell stayed isolated from `pkg/webchat` and rendered a real overview page with placeholder lab navigation.
- The boundary-check target worked once it was narrowed to scan `*.go` files only.
- The captured status artifact demonstrates the shell boundary and available labs without requiring a reviewer to run the app first.

### What didn't work
- My first attempt to default `NewHub(...)` to the in-memory store caused an import cycle. The failing command was:
  - `cd pinocchio && go test ./pkg/evtstream/...`
- The exact failure was:

```text
package github.com/go-go-golems/pinocchio/pkg/evtstream
	imports github.com/go-go-golems/pinocchio/pkg/evtstream/hydration/memory from hub.go
	imports github.com/go-go-golems/pinocchio/pkg/evtstream from store.go: import cycle not allowed
```

- My first version of `evtstream-boundary-check` searched all files under `cmd/evtstream-systemlab`, which caused a false failure because the README intentionally mentioned `pkg/webchat` in prose. I fixed that by restricting the search to `--glob '*.go'`.

### What I learned
- The right place to solve the memory-store cycle is architecture, not syntax: `evtstream` owns interfaces, concrete stores live in leaf subpackages, and the app injects them.
- Even a small shell app benefits from a first-class README and make targets because those become the executable form of the boundary contract.
- Capturing a tiny JSON status artifact is a low-cost way to satisfy the phase’s “show me it exists” requirement.

### What was tricky to build
- The tricky part was preserving the one-way dependency graph while still making `NewHub(...)` usable by default. The symptom was the import-cycle error above. The fix was to move the default behavior to a root-local noop store (`noop_store.go`) and reserve `/hydration/memory` for opt-in injection from callers.
- The second sharp edge was that `go build ./cmd/evtstream-systemlab` in a Make target emitted a binary into the repo root. I changed the target to `go build -o /tmp/evtstream-systemlab ./cmd/evtstream-systemlab` so Phase 0 validation would not create accidental repo noise.

### What warrants a second pair of eyes
- Whether the current root package file split is the exact public API shape we want before Watermill is introduced.
- Whether the HTTP shell should stay in-process for now or gain a thinner abstraction before Phase 2.
- Whether the Make target names fit the repo’s existing conventions closely enough.

### What should be done in the future
- Add a small screenshot artifact for the shell if we want a visual Phase 0 record in addition to the JSON status payload.
- Revisit whether some of the current public types should be grouped into subpackages before external consumers appear.

### Code review instructions
- Start in `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/evtstream/doc.go` and `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/evtstream/types.go` to review the substrate vocabulary.
- Then review `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/cmd/evtstream-systemlab/README.md`, `server.go`, and `static/index.html` to confirm the shell only uses public seams.
- Validate with:
  - `cd /home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio && go test ./pkg/evtstream/... ./cmd/evtstream-systemlab/...`
  - `cd /home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio && make evtstream-check`

### Technical details
- Public seam chosen for Systemlab: HTTP, with the shell exposing its own endpoints and consuming public `evtstream` contracts internally.
- Key files:
  - `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/evtstream/noop_store.go`
  - `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/cmd/evtstream-systemlab/server.go`
  - `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/Makefile`
- Captured artifact:
  - `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/ttmp/2026/04/20/EVT-STREAM-004--phase-0-foundations-api-skeleton-and-systemlab-shell/reference/02-systemlab-status.json`
