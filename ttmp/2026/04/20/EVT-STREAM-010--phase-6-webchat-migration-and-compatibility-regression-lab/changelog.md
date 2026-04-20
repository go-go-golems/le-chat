# Changelog

## 2026-04-20

- Created ticket EVT-STREAM-010 for the old Phase 6 migration/regression concept.
- Reframed Phase 6 into a concrete `cmd/web-chat` port and migration-playbook phase whose goal is to sever `pkg/webchat` from the live runtime path rather than maintain an indefinite compatibility layer.
- Rewrote `design-doc/01-phase-6-implementation-plan.md` as a detailed intern-facing analysis, design, and implementation guide for porting `cmd/web-chat` onto `evtstream`.
- Updated the ticket index and task list to match the new cutover-oriented scope.
- Prepared the main Phase 6 design guide for reMarkable upload.
- Added `design-doc/02-web-frontend-migration-and-design-guide.md` as a separate detailed frontend migration/design document covering the current web architecture, UX continuity requirements, integration rewrite strategy, and intern-facing execution guidance.
- Updated `design-doc/01-phase-6-implementation-plan.md` with a dedicated condensed frontend migration strategy section, explicit frontend work checklist, and a pointer to the detailed companion guide.
- Revised the Phase 6 docs to remove the proposed runtime compatibility layer, define a clean-cut canonical web contract strategy instead, and align the frontend guide/tasks with a lockstep frontend+backend migration.
