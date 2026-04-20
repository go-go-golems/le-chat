# Tasks

## TODO

### Slice A — Analysis freeze and contract inventory
- [x] Inventory the current `cmd/web-chat` public/runtime behavior that actually matters for migration.
- [x] Write a preserve / change / drop matrix for routes, websocket behavior, hydration behavior, and debug surfaces.
- [x] Define the target `evtstream`-backed `cmd/web-chat` package layout and app/runtime boundaries in enough detail to implement directly.
- [x] Define the new canonical web contract for submit, snapshot, websocket subscribe/live flow, and profile APIs.
- [x] Start a detailed investigation diary for the ticket.
- [ ] Relate the new inventory/matrix docs back to the specific code files they describe.

### Slice B — App-grade evtstream chat package
- [x] Evolve the current chat example into an app-grade `evtstream` chat package suitable for `cmd/web-chat`.
- [x] Decide whether `examples/chat` is replaced by `apps/chat`, wrapped by it, or kept only as a thin transitional shim during the slice.
- [x] Add focused tests for the app-grade package surface.
- [x] Switch Systemlab Phase 4 to consume the app-grade package if that is the cleanest proof of the new package shape.

### Slice C — Canonical backend handlers inside cmd/web-chat
- [x] Introduce app-owned evtstream-backed chat services/handlers inside `cmd/web-chat`.
- [x] Wire canonical submit, snapshot, and websocket handler paths to the new evtstream-backed services.
- [x] Keep the migration seam narrow enough that one end-to-end path can be exercised without a big-bang rewrite.
- [x] Add focused Go tests for the new handler/service layer.

### Slice D — Frontend client-layer cutover
- [x] Update the frontend client layer to the new canonical backend contract.
- [x] Port `ChatWidget.tsx` bootstrap/send flow to the new contract.
- [x] Port `wsManager.ts` to the new websocket subscribe/live model.
- [x] Port snapshot hydration/timeline normalization to the new contract.
- [x] Preserve profile selection and visible status/error behavior through the cutover.
- [x] Run browser validation for real UI flows as slices land, using the `gpt-5-nano-low` inference profile when real inference is required.

### Slice E — Hydration, reconnect, and correctness
- [x] Replace websocket live delivery with the new transport path in the real app flow.
- [x] Replace hydration / restart behavior with the new store and hub path.
- [x] Prove one reload/reconnect scenario end to end against the new stack.
- [x] Capture transcript and/or artifact evidence for the migrated flow.

### Slice F — Sever pkg/webchat from the live path and finalize the playbook
- [x] Remove `pkg/webchat` from the live runtime path for the migrated scenario.
- [x] Capture historical expectation transcripts for the key `cmd/web-chat` flows being replaced.
- [x] Capture new `evtstream`-backed transcripts for the same flows.
- [ ] Build Phase 6 Systemlab page as a migration/regression inspection console.
- [x] Tag each difference as preserve / change / drop, intentional / bug / follow-up.
- [ ] Document the final cutover recommendation and the removal plan for remaining `pkg/webchat` runtime dependencies.

## Exit Criteria

- [x] `cmd/web-chat` runs on top of `evtstream` for at least one end-to-end real scenario.
- [ ] The new path preserves the required user-visible behaviors or documents intentional divergences explicitly.
- [ ] Systemlab Phase 6 demonstrates the migration with transcript-backed evidence.
- [ ] Automated tests and regression fixtures cover the main migration invariants.
- [ ] The resulting artifacts form a reusable migration playbook for later application ports.
