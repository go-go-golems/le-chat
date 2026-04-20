# Tasks

## TODO

### Analysis and architecture
- [ ] Inventory the current `cmd/web-chat` public/runtime behavior that actually matters for migration.
- [ ] Write a preserve / change / drop matrix for routes, websocket behavior, hydration behavior, and debug surfaces.
- [ ] Define the target `evtstream`-backed `cmd/web-chat` package layout and app/runtime boundaries.
- [ ] Define the new canonical web contract and explicitly list which legacy runtime behaviors are intentionally dropped.

### Framework and app implementation
- [ ] Evolve the current chat example into an app-grade `evtstream` chat package suitable for `cmd/web-chat`.
- [ ] Add a parallel `evtstream`-backed path inside `cmd/web-chat` behind a safe cutover seam.
- [ ] Port at least one real end-to-end `cmd/web-chat` scenario onto `evtstream`.
- [ ] Replace websocket live delivery with the new transport path.
- [ ] Replace hydration / restart behavior with the new store and hub path.

### Regression playbook and validation
- [ ] Capture historical expectation transcripts for key `cmd/web-chat` flows.
- [ ] Capture new `evtstream`-backed transcripts for the same flows.
- [ ] Build Phase 6 Systemlab page as a migration/regression inspection console.
- [ ] Tag each difference as preserve / change / drop, intentional / bug / follow-up.
- [ ] Document the final cutover recommendation and the removal plan for `pkg/webchat` from the live runtime path.

## Exit Criteria

- [ ] `cmd/web-chat` runs on top of `evtstream` for at least one end-to-end real scenario.
- [ ] The new path preserves the required user-visible behaviors or documents intentional divergences explicitly.
- [ ] Systemlab Phase 6 demonstrates the migration with transcript-backed evidence.
- [ ] Automated tests and regression fixtures cover the main migration invariants.
- [ ] The resulting artifacts form a reusable migration playbook for later application ports.
