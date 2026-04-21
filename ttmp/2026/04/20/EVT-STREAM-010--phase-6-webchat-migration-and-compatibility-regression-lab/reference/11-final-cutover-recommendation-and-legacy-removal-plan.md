---
Title: Final cutover recommendation and remaining legacy removal plan
Ticket: EVT-STREAM-010
Status: active
Topics:
    - architecture
    - backend
    - implementation
    - migration
    - webchat
DocType: reference
Intent: long-term
Owners: []
RelatedFiles:
    - Path: ../../../../../../../pinocchio/cmd/web-chat/app/server.go
      Note: Canonical session/create/submit/websocket server path used for the acceptance recommendation
    - Path: ../../../../../../../pinocchio/cmd/web-chat/main.go
      Note: Live cmd/web-chat route wiring now serves only the canonical evtstream-backed app path
    - Path: ../../../../../../../pinocchio/cmd/web-chat/migration_comparison_test.go
      Note: Historical legacy-vs-canonical harness retained as a temporary regression aid
    - Path: ../../../../../../../pinocchio/cmd/web-chat/profile_policy.go
      Note: Remaining legacy compatibility shim still importing pkg/webchat/http in the main package build graph
    - Path: ../../../../../../../pinocchio/cmd/web-chat/thinkingmode/backend.go
      Note: Deferred tutorial-island artifact still referencing pkg/webchat
ExternalSources: []
Summary: Final recommendation for the Phase 6 cmd/web-chat cutover, including current readiness assessment, explicit acceptance call, and a concrete plan for removing or deferring remaining pkg/webchat-era artifacts.
LastUpdated: 0001-01-01T00:00:00Z
WhatFor: Give reviewers one final note that says whether the canonical evtstream cutover should be accepted, what evidence supports that call, and which remaining legacy files should be deleted, retained temporarily, or deferred.
WhenToUse: Use when deciding whether cmd/web-chat should remain on the canonical evtstream path, whether legacy route families should stay gone, and what cleanup remains for pkg/webchat-era artifacts.
---


# Final cutover recommendation and remaining legacy removal plan

This note is the final recommendation for Phase 6.

The short version is:

> **Accept the cutover. Keep the canonical `evtstream` path as the only live `cmd/web-chat` product path. Do not reintroduce the legacy `/chat`, `/ws?conv_id=...`, or `/api/timeline` route family.**

The migration has now crossed the threshold from “architecturally plausible” to “operationally acceptable.” The canonical path is live, browser-validated, provider-validated, transcript-backed, and inspected through the Systemlab Phase 6 console. The remaining work is no longer “finish the cutover.” The remaining work is cleanup: remove a few residual legacy compatibility/testing artifacts and decide how long to keep `pkg/webchat` around as a historical donor/reference package.

## Recommendation

### Acceptance call

**Recommendation:** accept the current canonical `evtstream` implementation as the product path for `cmd/web-chat`.

### Rationale

The current canonical path now satisfies the requirements that actually matter for Phase 6:

1. **The live app runs on the canonical evtstream-backed server path**
   - `cmd/web-chat/main.go` mounts:
     - `POST /api/chat/sessions`
     - `GET|POST /api/chat/sessions/:sessionId...`
     - `GET /api/chat/ws`
   - the legacy `/chat`, `/ws?conv_id=...`, and `/api/timeline` routes are not the live product path anymore.

2. **Real inference works through the canonical path**
   - the canonical app resolves runtime/profile settings at the app edge,
   - the canonical chat engine translates runtime events into canonical evtstream chat events,
   - real provider-backed browser validation succeeded with `gpt-5-nano-low`.

3. **The browser-visible product behavior survives the cutover**
   - users can create a session,
   - submit a prompt,
   - see their own message,
   - see the assistant response,
   - reload and recover state from the session snapshot.

4. **The intentional divergences are documented rather than accidental**
   - route family change,
   - session-based identity,
   - explicit websocket subscribe flow,
   - canonical snapshot contract replacing legacy timeline hydration.

5. **The cutover is evidenced, not just asserted**
   - deterministic legacy-vs-canonical comparison artifacts exist,
   - real provider-backed snapshot evidence exists,
   - the Systemlab Phase 6 console probes the public canonical routes and confirms the expected conditions.

## Evidence summary

The strongest acceptance evidence is already captured in the ticket workspace:

- `reference/04-live-route-cutover-checks.json`
  - confirms canonical routes succeed while legacy `/chat` and `/api/timeline` return `404` in the cutover build.
- `reference/07-legacy-vs-canonical-flow-comparison.md`
  - explains which differences are preserve / change / drop and why.
- `reference/09-real-provider-backed-session-snapshot.json`
  - shows a real provider-backed canonical session with user and assistant entities and a finished non-echo assistant response.
- `reference/10-systemlab-phase-6-run.json`
  - verifies canonical routes, legacy route removal, snapshot presence, and non-echo assistant output through the public Phase 6 inspection console.

Taken together, those artifacts are enough to support a final acceptance decision for the cutover itself.

## Product behavior judgment

### Preserved well enough to accept

These user-visible/product-level behaviors are preserved well enough that the cutover should be accepted:

- prompt submission still works,
- assistant responses still render in the browser,
- the user’s own message now appears authoritatively in the canonical timeline,
- session reload/reconnect behavior works through canonical snapshot hydration,
- profile selection remains available through app-owned profile APIs.

### Intentionally changed and should stay changed

These are not regressions. They are the whole point of the migration and should remain as-is:

- `conv_id` -> `sessionId`
- implicit websocket URL attachment -> explicit subscribe protocol
- legacy timeline hydration endpoint -> canonical session snapshot endpoint
- legacy SEM-ish transport details -> canonical transport frames
- removal of the live `/chat` route family

### Not worth preserving

These legacy details should **not** be restored merely for compatibility nostalgia:

- `/chat/default` as the submit route shape
- `/ws?conv_id=...` as the attach mechanism
- `/api/timeline` as the primary browser hydration path
- legacy SEM envelope assumptions in the normal frontend path

## Current legacy classification inside `cmd/web-chat`

The important question is no longer “is `pkg/webchat` still around somewhere in the repo?” The important question is “what is still left in the `cmd/web-chat` area, and does it affect the live cutover?”

As of the current state, the remaining `pkg/webchat`-era traces break down into four categories.

### Category A — live runtime path

**Recommendation:** treat as fully cut over.

The live `cmd/web-chat` product path no longer depends on `pkg/webchat` route ownership. The canonical app server under `cmd/web-chat/app` is the live backend. This is the key acceptance criterion, and it is satisfied.

### Category B — legacy compatibility shim still in the `cmd/web-chat` build graph

File:
- `pinocchio/cmd/web-chat/profile_policy.go`

Current status:
- no longer needed for the live canonical app path,
- still imports `pkg/webchat/http`,
- still exists mainly to support old-style request-resolution behavior and the migration comparison harness.

**Recommendation:** delete this next.

This is the cleanest remaining deletion target because it keeps a `pkg/webchat/http` dependency in the `cmd/web-chat` main package even though the live app no longer uses it.

### Category C — test-only historical regression harness

File:
- `pinocchio/cmd/web-chat/migration_comparison_test.go`

Current status:
- intentionally still uses legacy `pkg/webchat` and `pkg/webchat/http` to generate historical comparison artifacts,
- useful as long as we still want a direct old-vs-new harness inside the repo.

**Recommendation:** keep temporarily, but treat it as a time-boxed historical harness.

This is not a blocker to accepting the cutover. It is a review aid. However, once the team decides the historical comparison window is closed, this test can be archived or removed.

### Category D — dead or tutorial-island artifact

Files:
- `pinocchio/cmd/web-chat/thinkingmode/backend.go`
- `pinocchio/cmd/web-chat/thinkingmode/backend_test.go`
- related `cmd/web-chat/thinkingmode/pb/*`

Current status:
- not wired into the live main app,
- still imports `pkg/webchat`,
- effectively a tutorial/island artifact rather than an active part of the canonical product.

**Recommendation:** defer deletion only if someone still wants it as a self-contained example. Otherwise remove it in a follow-up cleanup.

This is not a Phase 6 cutover blocker. It is a repository hygiene decision.

## Removal plan

The recommended cleanup order is intentionally narrow and low-risk.

### Phase R1 — remove the legacy profile-policy shim from `cmd/web-chat`

Target:
- `cmd/web-chat/profile_policy.go`

Why first:
- it is in the `main` package,
- it keeps a `pkg/webchat/http` dependency in the `cmd/web-chat` build graph,
- the canonical app path already has the replacement in `cmd/web-chat/profiles`.

Suggested execution:
1. update `migration_comparison_test.go` so it no longer depends on `newProfileRequestResolver(...)` or the `webhttp.ResolvedConversationRequest` transport helper path from `profile_policy.go`,
2. delete `profile_policy.go`,
3. run focused `cmd/web-chat` tests.

### Phase R2 — decide whether the legacy migration comparison harness has served its purpose

Target:
- `cmd/web-chat/migration_comparison_test.go`

Decision options:
- **keep for one more stabilization window** if reviewers still want the direct old-vs-new harness in-tree,
- **archive/remove** once the canonical path is accepted as the long-term baseline and the saved artifacts are considered sufficient historical evidence.

My recommendation is to **keep it for one short stabilization window**, then delete it.

### Phase R3 — remove or archive `thinkingmode` if no owner emerges

Target:
- `cmd/web-chat/thinkingmode/*`

This is a low-priority cleanup because it is not part of the live cutover path. The decision here should be pragmatic:

- if it is still useful as an isolated tutorial/example, leave it alone and label it clearly as non-product code,
- if nobody is using it, remove it to reduce confusion and residual `pkg/webchat` references.

### Phase R4 — broader `pkg/webchat` retirement

Target:
- `pinocchio/pkg/webchat/*`

This should be a later cleanup, not part of the acceptance call for Phase 6.

Why later:
- `pkg/webchat` is still useful as a donor/reference/history package,
- some tests and tutorial artifacts still point at it,
- the repo now benefits more from stable canonical behavior than from rushing a giant delete.

My recommendation is to treat this as a **separate cleanup ticket or later extraction-era cleanup**, not as something that must happen before we declare the Phase 6 cutover successful.

## Risk assessment

### Risks low enough to accept now

- canonical route family is established,
- real provider-backed flow works,
- user and assistant messages hydrate correctly,
- explicit divergences are documented,
- live regression inspection exists in Systemlab.

### Risks that remain but do not block acceptance

- `profile_policy.go` still pollutes the `cmd/web-chat` build graph with a legacy transport dependency,
- the historical comparison harness still references legacy code,
- `thinkingmode` remains a confusing but inactive island,
- duplicate EVT-STREAM-010 ticket workspaces still make some `docmgr` ticket-scoped commands ambiguous.

These are all real cleanup items, but none of them justify reopening the route/runtime cutover decision.

## Final recommendation to reviewers

If the question is:

> “Should we keep `cmd/web-chat` on the canonical evtstream path and treat the old webchat route family as removed?”

then the answer is:

> **Yes.**

If the question is:

> “Do we need to restore legacy compatibility routes before calling the migration successful?”

then the answer is:

> **No.**

If the question is:

> “Is there still cleanup left?”

then the answer is:

> **Yes, but it is now legacy-deletion and repo-hygiene work, not cutover work.**

## Concrete next actions

Recommended next actions after accepting this cutover note:

1. delete `cmd/web-chat/profile_policy.go` after adjusting the migration comparison harness,
2. decide whether to keep or retire `cmd/web-chat/migration_comparison_test.go` after one stabilization window,
3. decide whether `cmd/web-chat/thinkingmode/*` is worth retaining as a tutorial island,
4. leave any full `pkg/webchat` package retirement to a separate cleanup step rather than bundling it into the already-successful cutover.
