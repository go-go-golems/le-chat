---
Title: Diary
Ticket: WEBCHAT-001
Status: active
Topics:
    - chat
    - architecture
    - backend
    - websocket
DocType: reference
Intent: long-term
Owners: []
RelatedFiles: []
ExternalSources: []
Summary: Chronological diary of the investigation that first produced the package-split recommendation and later added a clean-room le-chat redesign.
LastUpdated: 2026-04-07T12:55:00-04:00
WhatFor: Preserve the exact investigation path, commands, sources, and reasoning behind both the initial split recommendation and the later le-chat redesign.
WhenToUse: Use when continuing the ticket, reviewing how conclusions were reached, or reconstructing the analysis steps and design pivots.
---

# Diary

## Goal

Capture the investigation that analyzed `pinocchio/pkg/webchat`, compared it to the production `gec-rag` embedding and the `llm-chat-api` scratch implementation, first produced the recommendation to add a new `pkg/webchatapp` package, and then added a second clean-room design aimed directly at `le-chat`.

## Step 1: Create The Ticket And Produce The Initial Architecture Guide

This step was about turning a set of scattered code and design references into one coherent ticket. The immediate goal was not to code the refactor yet. The goal was to understand what `pkg/webchat` actually is today, what applications are forced to know about it, and what the smallest high-value split would be.

The strongest conclusion from this step is that the first deliverable should be a new separate app-facing package, not a full rewrite of the existing core. That conclusion came from reading the current Pinocchio package, checking how CoinVault embeds it in production, reviewing the prior cleanup notes, and comparing everything against the much smaller `llm-chat-api` reference implementation.

### Prompt Context

**User prompt (verbatim):** "ANalyze and do your own analysis and assessment and review, taking all these informations into account, and then create a detailed analysis / design / implementation guide that is very detailed for a new intern, explaining all the parts of the system needed to understand what it is, with prose paragraphs and bullet point sand pseudocode and diagrams and api references and file
  references.
  It should be very clear and detailed. Store in the ticket and the nupload to remarkable.

The document / design should be about creating a separate package to refactor pinocchio/webchat. You can look at an example of how webchat isused in productino in 2026-03-16--gec-rag , but ideally it should just make it super easy to drop a streaming event timeline / chat stuff into an application."

**Assistant interpretation:** Create a new docmgr ticket, gather evidence from the current code and related design documents, decide what the correct package split should be, write a detailed intern-oriented design/implementation guide, and then validate and upload the ticket bundle.

**Inferred user intent:** Establish a high-quality architectural handoff for a future implementation so an intern can continue the refactor without rediscovering the current system or repeating earlier half-finished design work.

**Commit (code):** N/A

### What I did

- Created ticket `WEBCHAT-001` with the title `Refactor pinocchio webchat into a reusable package`.
- Added the primary design doc and the diary doc to the ticket workspace.
- Imported the following existing review artifacts into the ticket workspace:
  - `review-docs/pinocchio_webchat_public_api_design.md`
  - `review-docs/pinocchio_webchat_full_cleanup_plan.md`
  - `review-docs/webchatapp_standalone_changes.zip`
- Inspected the current Pinocchio package structure and key entrypoints, especially:
  - `pinocchio/pkg/webchat/doc.go`
  - `pinocchio/pkg/webchat/router.go`
  - `pinocchio/pkg/webchat/server.go`
  - `pinocchio/pkg/webchat/conversation.go`
  - `pinocchio/pkg/webchat/conversation_service.go`
  - `pinocchio/pkg/webchat/chat_service.go`
  - `pinocchio/pkg/webchat/stream_hub.go`
  - `pinocchio/pkg/webchat/http/api.go`
  - `pinocchio/pkg/webchat/sem_translator.go`
  - `pinocchio/pkg/webchat/timeline_projector.go`
  - `pinocchio/pkg/webchat/timeline_js_runtime.go`
- Inspected the production embedding in `2026-03-16--gec-rag/internal/webchat`, especially:
  - `server_bootstrap.go`
  - `custom_chat_handler.go`
  - `resolver.go`
  - `conversation_authorization.go`
- Inspected the smaller `2026-04-07--llm-chat-api` scratch implementation, especially:
  - `README.md`
  - `backend/internal/chat/types.go`
  - `backend/internal/chat/store.go`
  - `backend/internal/chat/reducer.go`
  - `backend/internal/chat/service.go`
  - `backend/internal/chat/http.go`
- Read the `webchatapp` spike directly from the imported zip with `unzip -p` to understand the prior separate-package attempt.
- Replaced the placeholder design doc with a detailed architecture and implementation guide.

### Why

- The ticket needed to be evidence-based, not just a rewrite of the existing `review-docs/`.
- The production `gec-rag` embedding is the most important proof of what application authors actually need from the package.
- The `llm-chat-api` scratch app is valuable because it shows what a small public contract feels like, even if its internals are intentionally simpler.
- The separate-package spike in the zip is the strongest practical bridge between the current Pinocchio code and the desired simplified API.

### What worked

- `docmgr` was already configured in this workspace and created a clean ticket under `le-chat/ttmp`.
- Importing local reference files into the ticket worked cleanly and updated the index automatically.
- The code evidence strongly converged on one recommendation: first add `pkg/webchatapp`, then migrate real applications to it, then continue shrinking `pkg/webchat`.
- The current design guide now has enough structure for onboarding:
  - executive summary,
  - glossary,
  - current-state analysis,
  - production comparison,
  - target architecture,
  - API sketches,
  - pseudocode,
  - phased plan,
  - risks and references.

### What didn't work

- In the earlier restricted run, shell output and the JavaScript REPL were unreliable, which blocked normal local inspection. That forced a temporary workaround using the GitHub connector and later a rerun once full access was available.
- Exact commands that failed during that earlier attempt included:
  - `pwd`
  - `rg --files review-docs . ..`
  - `sed -n '1,220p' /home/manuel/.codex/skills/ticket-research-docmgr-remarkable/SKILL.md`
  - `1+1` in `js_repl`
- Symptom: commands launched but returned no usable output, and `js_repl` timed out even on trivial input.
- Resolution: continue only after full-access mode was granted, then rerun the investigation normally with `exec_command`.

### What I learned

- The main complexity problem is not just “too many files.” The real problem is that the current package exposes too many partial public surfaces for one subsystem.
- `gec-rag` is the best evidence for public API design because it shows the real burden on an embedding application.
- The `webchatapp` spike is worth preserving. It already expresses the right packaging instinct, even if it still needs refinement.
- The `llm-chat-api` reference implementation is best used as a model for contract shape and explanatory clarity, not as a full replacement for Pinocchio internals.

### What was tricky to build

- The main tricky part was not writing the guide. The tricky part was separating “fundamental chat complexity” from “accidental packaging complexity.”
- The system has several overlapping identifiers and stores:
  - `conv_id`
  - session ID
  - run / inference ID
  - turn store
  - timeline store
- It is easy to make a bad recommendation if those are treated as the same layer.
- Another tricky point was not overreacting to the scratch `llm-chat-api` implementation. It is cleaner, but it is also intentionally smaller and less featureful. The guide had to preserve Pinocchio’s strengths while still recommending a smaller public surface.

### What warrants a second pair of eyes

- Whether `pkg/webchatapp` is the final package name, or whether another name such as `pkg/chatapp` would fit the wider Pinocchio vocabulary better.
- Whether the first HTTP adapter should expose websocket-only streaming or ship SSE support immediately.
- Whether debug and UI adapters should be moved in the same first change or in a later cleanup phase.

### What should be done in the future

- Implement phase 1 from the design doc by creating `pkg/webchatapp`.
- Add focused tests for the new app-facing API before migrating `gec-rag`.
- Migrate one real embedding application, ideally `gec-rag`, before attempting deeper core cleanup.

### Code review instructions

- Start with the design doc in:
  - `le-chat/ttmp/2026/04/07/WEBCHAT-001--refactor-pinocchio-webchat-into-a-reusable-package/design-doc/01-pinocchio-webchat-split-analysis-and-implementation-guide.md`
- Then inspect the current Pinocchio code in this order:
  - `pinocchio/pkg/webchat/conversation.go`
  - `pinocchio/pkg/webchat/conversation_service.go`
  - `pinocchio/pkg/webchat/chat_service.go`
  - `pinocchio/pkg/webchat/stream_hub.go`
  - `pinocchio/pkg/webchat/router.go`
  - `pinocchio/pkg/webchat/http/api.go`
- Then read the production embedding:
  - `2026-03-16--gec-rag/internal/webchat/server_bootstrap.go`
  - `2026-03-16--gec-rag/internal/webchat/resolver.go`
  - `2026-03-16--gec-rag/internal/webchat/custom_chat_handler.go`
- Finally compare against:
  - `2026-04-07--llm-chat-api/backend/internal/chat/http.go`
  - `review-docs/webchatapp_standalone_changes.zip`

### Technical details

Commands run during this step:

```bash
docmgr status --summary-only
docmgr ticket create-ticket --ticket WEBCHAT-001 --title "Refactor pinocchio webchat into a reusable package" --topics chat,architecture,backend,websocket
docmgr doc add --ticket WEBCHAT-001 --doc-type design-doc --title "Pinocchio webchat split analysis and implementation guide"
docmgr doc add --ticket WEBCHAT-001 --doc-type reference --title "Diary"
docmgr import file --ticket WEBCHAT-001 --file /home/manuel/workspaces/2026-04-07/extract-webchat/review-docs/pinocchio_webchat_public_api_design.md --name "review-docs pinocchio webchat public API design"
docmgr import file --ticket WEBCHAT-001 --file /home/manuel/workspaces/2026-04-07/extract-webchat/review-docs/pinocchio_webchat_full_cleanup_plan.md --name "review-docs pinocchio webchat full cleanup plan"
docmgr import file --ticket WEBCHAT-001 --file /home/manuel/workspaces/2026-04-07/extract-webchat/review-docs/webchatapp_standalone_changes.zip --name "review-docs webchatapp standalone changes zip"
find pinocchio/pkg/webchat -maxdepth 2 -type f | sort
rg -n "webchat|timeline|stream" pinocchio/pkg pinocchio/cmd -S
unzip -l review-docs/webchatapp_standalone_changes.zip
unzip -p review-docs/webchatapp_standalone_changes.zip pkg/webchatapp/app.go | sed -n '1,260p'
unzip -p review-docs/webchatapp_standalone_changes.zip pkg/webchatapp/types.go | sed -n '1,260p'
unzip -p review-docs/webchatapp_standalone_changes.zip pkg/webchatapp/httpapi/api.go | sed -n '1,260p'
```

## Step 2: Add A Clean-Room `le-chat` Design That Keeps Only What `gec-rag` Uses

This step happened after the user clarified that the real goal was not primarily a nicer package boundary. The real goal was to split webchat complexity into smaller self-contained parts and remove complexity that `gec-rag` does not actually need.

That clarification changed the design center of gravity.

The strongest conclusion from this step is that a clean-room implementation directly in `le-chat/` is simpler and more honest than trying to preserve Pinocchio’s current package shape. The first design doc is still useful as a record of the wrapper-first option, but the newer recommendation is to build a smaller system around explicit subsystems:

- source lifecycle
- runtime composition and execution
- request control and cancellation
- normalized event streaming
- websocket fanout
- timeline projection and hydration
- durable turn and timeline persistence
- application-owned auth and projection hooks

### Prompt Context

**User prompt (verbatim):** "Ok, let's create a new design document on creating a clean webchat in le-chat/ that would allow us to keep all the functionality actually used by gec-rag, while removing the complexity and deprecated code from pinocchio. We can always move functionality back over when needed.

Create a new detailed design document for this new design approach.

Create a detailed analysis / design / implementation guide that is very detailed for a new intern, explaining all the parts of the system needed to understand what it is, with prose paragraphs and bullet point sand pseudocode and diagrams and api references and file
  references.
  It should be very clear and detailed. Store in the ticket and the nupload to remarkable."

**Assistant interpretation:** Keep the same ticket, add a second design document that changes the recommendation from a Pinocchio wrapper-first refactor to a smaller clean-room implementation in `le-chat`, preserve only the behaviors required by `gec-rag`, and republish the updated bundle.

**Inferred user intent:** Use the ticket as a decision record, not just a one-shot document dump. Preserve the earlier analysis, but make the newer cleaner direction the main practical implementation guide.

**Commit (code):** N/A

### What I did

- Re-read the previously gathered evidence through the new lens of “what can be deleted rather than merely wrapped.”
- Used the `gec-rag` embedding as the primary evidence for required behavior, focusing on:
  - `2026-03-16--gec-rag/internal/webchat/server_bootstrap.go`
  - `2026-03-16--gec-rag/internal/webchat/runtime.go`
  - `2026-03-16--gec-rag/internal/webchat/configurable_loop_runner.go`
  - `2026-03-16--gec-rag/internal/webchat/run_registry.go`
  - `2026-03-16--gec-rag/internal/webchat/cancel_chat_handler.go`
  - `2026-03-16--gec-rag/internal/webchat/conversation_authorization.go`
  - `2026-03-16--gec-rag/internal/projectionsem/runtime.go`
- Rechecked Pinocchio internals specifically for complexity that can be removed from V1:
  - `pinocchio/pkg/webchat/router.go`
  - `pinocchio/pkg/webchat/server.go`
  - `pinocchio/pkg/webchat/chat_service.go`
  - `pinocchio/pkg/webchat/router_debug_routes.go`
  - `pinocchio/pkg/webchat/router_timeline_api.go`
  - `pinocchio/pkg/webchat/http/api.go`
  - `pinocchio/pkg/webchat/timeline_js_runtime.go`
- Wrote a second design document:
  - `design-doc/02-le-chat-clean-webchat-design-and-implementation-guide.md`
- Updated the ticket overview so both design directions are visible in one place.

### What didn't work

- The original ticket title and first design document naturally point toward “refactor Pinocchio into a reusable package,” which is not exactly the same as “build a smaller clean-room subsystem in le-chat.” Rather than erase the earlier work, I kept both and made the second document explicit about the design pivot.
- There is still some ambiguity in how much of the CoinVault-specific projection behavior should be generalized in V1. The document resolves this by keeping explicit app hooks and rejecting a large built-in framework.

### What I learned

- The best simplification move is not “make `pkg/webchat` easier to call.” It is “stop forcing the app to carry features it replaces immediately.”
- `gec-rag` provides a very clear keep/remove boundary:
  - keep runtime building, cancellation, auth seams, event streaming, timeline hydration, and projection hooks,
  - remove built-in UI, built-in debug/admin APIs, built-in profile/schema APIs, duplicate HTTP layers, and JS-based projection machinery in V1.
- The old package has both necessary complexity and accumulated framework complexity. The new design is substantially clearer when those are separated.

### What was tricky to build

- The hardest part was preserving the right capabilities without preserving the old shape.
- It was easy to accidentally drift into one of two bad designs:
  - a wrapper around the old god object,
  - an oversimplified toy API that cannot support cancellation, projection hooks, or timeline hydration.
- The clean-room guide had to stay concrete enough for an intern to implement, while still leaving room for later extraction or upstreaming.

### What warrants a second pair of eyes

- Whether the clean-room package layout should live under `pkg/webchat/...` or under a more explicit namespace such as `pkg/chat/...`.
- Whether websocket-only live delivery is enough for V1, or whether SSE should be added immediately as a second transport.
- Whether the conversation record and turn snapshot persistence should be separate storage interfaces from day one or implemented together first and split later.

### What should be done in the future

- Treat `design-doc/02-le-chat-clean-webchat-design-and-implementation-guide.md` as the practical implementation guide for `le-chat`.
- Use the older `design-doc/01-pinocchio-webchat-split-analysis-and-implementation-guide.md` mainly as supporting analysis and migration context.
- Implement the clean-room system in phases:
  - core types and interfaces,
  - event bus and projection,
  - runtime execution and cancellation,
  - websocket and HTTP delivery,
  - app-specific projection extensions.

### Code review instructions

- Read the new design first:
  - `le-chat/ttmp/2026/04/07/WEBCHAT-001--refactor-pinocchio-webchat-into-a-reusable-package/design-doc/02-le-chat-clean-webchat-design-and-implementation-guide.md`
- Then verify the “keep” side in `gec-rag`:
  - `2026-03-16--gec-rag/internal/webchat/server_bootstrap.go`
  - `2026-03-16--gec-rag/internal/webchat/runtime.go`
  - `2026-03-16--gec-rag/internal/webchat/configurable_loop_runner.go`
  - `2026-03-16--gec-rag/internal/webchat/run_registry.go`
  - `2026-03-16--gec-rag/internal/webchat/cancel_chat_handler.go`
  - `2026-03-16--gec-rag/internal/webchat/conversation_authorization.go`
  - `2026-03-16--gec-rag/internal/projectionsem/runtime.go`
- Then verify the “remove from V1” side in Pinocchio:
  - `pinocchio/pkg/webchat/router.go`
  - `pinocchio/pkg/webchat/server.go`
  - `pinocchio/pkg/webchat/chat_service.go`
  - `pinocchio/pkg/webchat/router_debug_routes.go`
  - `pinocchio/pkg/webchat/router_timeline_api.go`
  - `pinocchio/pkg/webchat/http/api.go`
  - `pinocchio/pkg/webchat/timeline_js_runtime.go`

### Technical details

Commands run during this step:

```bash
sed -n '1,220p' le-chat/ttmp/2026/04/07/WEBCHAT-001--refactor-pinocchio-webchat-into-a-reusable-package/design-doc/02-le-chat-clean-webchat-design-and-implementation-guide.md
sed -n '1,220p' le-chat/ttmp/2026/04/07/WEBCHAT-001--refactor-pinocchio-webchat-into-a-reusable-package/reference/01-diary.md
sed -n '1,220p' le-chat/ttmp/2026/04/07/WEBCHAT-001--refactor-pinocchio-webchat-into-a-reusable-package/index.md
sed -n '1,220p' 2026-03-16--gec-rag/internal/webchat/server_bootstrap.go
sed -n '1,220p' 2026-03-16--gec-rag/internal/webchat/runtime.go
sed -n '1,220p' 2026-03-16--gec-rag/internal/webchat/configurable_loop_runner.go
sed -n '1,220p' 2026-03-16--gec-rag/internal/webchat/run_registry.go
sed -n '1,220p' 2026-03-16--gec-rag/internal/webchat/cancel_chat_handler.go
sed -n '1,220p' 2026-03-16--gec-rag/internal/webchat/conversation_authorization.go
sed -n '1,220p' 2026-03-16--gec-rag/internal/projectionsem/runtime.go
sed -n '1,220p' pinocchio/pkg/webchat/router.go
sed -n '1,220p' pinocchio/pkg/webchat/server.go
sed -n '1,220p' pinocchio/pkg/webchat/chat_service.go
sed -n '1,220p' pinocchio/pkg/webchat/router_debug_routes.go
sed -n '1,220p' pinocchio/pkg/webchat/router_timeline_api.go
sed -n '1,220p' pinocchio/pkg/webchat/http/api.go
sed -n '1,220p' pinocchio/pkg/webchat/timeline_js_runtime.go
```
