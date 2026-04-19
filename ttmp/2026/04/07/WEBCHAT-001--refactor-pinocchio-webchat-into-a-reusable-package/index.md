---
Title: Refactor pinocchio webchat into a reusable package
Ticket: WEBCHAT-001
Status: active
Topics:
    - chat
    - architecture
    - backend
    - websocket
DocType: index
Intent: long-term
Owners: []
RelatedFiles:
    - Path: review-docs/pinocchio_webchat_full_cleanup_plan.md
      Note: Prior cleanup plan imported into this ticket
    - Path: review-docs/pinocchio_webchat_public_api_design.md
      Note: Prior public API proposal imported into this ticket
    - Path: review-docs/webchatapp_standalone_changes.zip
      Note: Separate package spike that strongly shaped the recommendation
ExternalSources:
    - local:01-review-docs-pinocchio-webchat-public-api-design.md
    - local:02-review-docs-pinocchio-webchat-full-cleanup-plan.md
    - local:03-review-docs-webchatapp-standalone-changes.zip
Summary: Investigates the current pinocchio/pkg/webchat subsystem, imports prior cleanup notes, compares production and scratch references, and now captures both the pkg/webchatapp split recommendation and a newer le-chat clean-room redesign strategy.
LastUpdated: 2026-04-07T12:55:00-04:00
WhatFor: Central navigation page for the webchat simplification analysis, including both the initial wrapper-first recommendation and the later le-chat clean-room design.
WhenToUse: Use when onboarding to WEBCHAT-001 or when locating the design docs, diary, imported references, and implementation checklist.
---





# Refactor pinocchio webchat into a reusable package

## Overview

This ticket analyzes how to simplify `pinocchio/pkg/webchat` without throwing away the runtime, timeline, and streaming capabilities it already provides. It now contains two related design directions:

- an initial recommendation to add a new separate package, `pkg/webchatapp`, as the small public integration surface and migrate real applications to that package before deeper internal cleanup,
- a later recommendation to build a smaller clean-room webchat subsystem directly inside `le-chat/`, preserving only the functionality that `gec-rag` actually uses.

The ticket combines four evidence sources:

- the current Pinocchio `pkg/webchat` implementation,
- the imported `review-docs/` cleanup and public API notes,
- the production `gec-rag` embedding,
- the `2026-04-07--llm-chat-api` scratch reference implementation.

## Key Links

- **Related Files**: See frontmatter RelatedFiles field
- **External Sources**: See frontmatter ExternalSources field
- **Primary design doc**: `design-doc/01-pinocchio-webchat-split-analysis-and-implementation-guide.md`
- **Clean-room design doc**: `design-doc/02-le-chat-clean-webchat-design-and-implementation-guide.md`
- **Diary**: `reference/01-diary.md`

## Status

Current status: **active**

## Topics

- chat
- architecture
- backend
- websocket

## Tasks

See [tasks.md](./tasks.md) for the current task list.

## Changelog

See [changelog.md](./changelog.md) for recent changes and decisions.

## Structure

- design/ - Architecture and design documents
- reference/ - Prompt packs, API contracts, context summaries
- playbooks/ - Command sequences and test procedures
- scripts/ - Temporary code and tooling
- various/ - Working notes and research
- archive/ - Deprecated or reference-only artifacts
