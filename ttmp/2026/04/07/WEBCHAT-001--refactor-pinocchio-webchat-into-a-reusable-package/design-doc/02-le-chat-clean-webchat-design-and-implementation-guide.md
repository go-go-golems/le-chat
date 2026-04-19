---
Title: Le Chat clean webchat design and implementation guide
Ticket: WEBCHAT-001
Status: active
Topics:
    - chat
    - architecture
    - backend
    - websocket
DocType: design-doc
Intent: long-term
Owners: []
RelatedFiles:
    - Path: 2026-03-16--gec-rag/internal/projectionsem/runtime.go
      Note: Projection hooks that justify explicit app extension points
    - Path: 2026-03-16--gec-rag/internal/webchat/cancel_chat_handler.go
      Note: Control-plane cancellation endpoint used in production
    - Path: 2026-03-16--gec-rag/internal/webchat/configurable_loop_runner.go
      Note: Runner customization seam that should remain explicit in the clean design
    - Path: 2026-03-16--gec-rag/internal/webchat/conversation_authorization.go
      Note: Authorization seam that should stay app-owned
    - Path: 2026-03-16--gec-rag/internal/webchat/run_registry.go
      Note: Simple run tracking and cancellation registry to preserve
    - Path: 2026-03-16--gec-rag/internal/webchat/runtime.go
      Note: Application-owned runtime composition that the new design must preserve
    - Path: 2026-03-16--gec-rag/internal/webchat/server_bootstrap.go
      Note: Primary evidence for which webchat behaviors a real app actually uses
    - Path: 2026-04-07--llm-chat-api/backend/internal/chat/http.go
      Note: Small reference for contract shape and route clarity
    - Path: le-chat/README.md
      Note: Shows le-chat is still a blank scaffold and can adopt a clean-room design
    - Path: le-chat/cmd/le-chat/main.go
      Note: Empty entrypoint confirming no legacy webchat wiring must be preserved
    - Path: le-chat/pkg/doc.go
      Note: Minimal package root confirming the subsystem can be introduced cleanly
    - Path: pinocchio/pkg/webchat/chat_service.go
      Note: Wrapper-style public surface that demonstrates avoidable layering
    - Path: pinocchio/pkg/webchat/http/api.go
      Note: Existing HTTP handler package used as a contrast for a smaller HTTP facade
    - Path: pinocchio/pkg/webchat/router.go
      Note: Current mixed transport
    - Path: pinocchio/pkg/webchat/router_debug_routes.go
      Note: Optional debug/admin routes intentionally excluded from the new core
    - Path: pinocchio/pkg/webchat/router_timeline_api.go
      Note: Duplicate timeline HTTP surface that should not be carried into the new design
    - Path: pinocchio/pkg/webchat/server.go
      Note: Extra public layering that can be removed in le-chat
    - Path: pinocchio/pkg/webchat/timeline_js_runtime.go
      Note: Advanced JS projection runtime that should remain out of the V1 clean-room scope
ExternalSources: []
Summary: Detailed design for building a clean webchat subsystem directly in le-chat that preserves the functionality gec-rag actually relies on while omitting deprecated, optional, or over-generalized Pinocchio surfaces, now including a concrete examples and demo plan.
LastUpdated: 2026-04-07T13:05:00-04:00
WhatFor: Provide a concrete redesign for a smaller, cleaner webchat stack in le-chat and explain exactly which responsibilities to keep, split, or drop.
WhenToUse: Use when implementing the le-chat webchat subsystem or onboarding an engineer to the clean-room replacement strategy.
---


# Le Chat clean webchat design and implementation guide

## Executive Summary

This document proposes a different strategy from “clean up `pinocchio/pkg/webchat` in place.” Instead, it proposes building a new, smaller webchat subsystem directly in `le-chat/`, then only moving useful capabilities back into Pinocchio later if they prove reusable.

This is a good fit because `le-chat/` is currently almost empty:

- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/README.md` is still template text
- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/cmd/le-chat/main.go:1-5` is empty
- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/pkg/doc.go:1-5` is empty

That means `le-chat` can adopt a clean design without preserving Pinocchio’s historic layering, compatibility wrappers, or optional surfaces.

The recommended design principle is:

1. copy only the functionality that `gec-rag` demonstrably uses,
2. split it into a small set of self-contained subsystems,
3. omit generic UI serving, debug APIs, profile/schema APIs, JS timeline runtimes, and other optional framework features,
4. keep boundaries explicit so each part can later be extracted, replaced, or moved upstream.

The subsystem should preserve the runtime behavior that matters:

- conversation creation and reconnection,
- runtime composition,
- LLM/tool-loop execution,
- idempotent prompt submission,
- one-active-run control with cancellation,
- event streaming,
- timeline projection and hydration,
- optional application-specific projection hooks.

It should not preserve the current Pinocchio package shape.

## Problem Statement

The user’s new goal is more specific than the original ticket. The goal is no longer only “make a smaller public API.” The goal is:

Create a clean webchat implementation in `le-chat/` that keeps what a real application like `gec-rag` actually uses, while removing deprecated, optional, or framework-shaped complexity from Pinocchio.

That changes the design target substantially.

The right question is no longer:

“How do we wrap `pkg/webchat` more nicely?”

The right question is:

“What are the minimal subsystems required to support the real `gec-rag` use case, and how do we design them so they remain understandable to a new engineer?”

## Scope

This design covers:

1. what functionality to preserve from Pinocchio and `gec-rag`,
2. what functionality to omit from the first `le-chat` implementation,
3. how to decompose the system into smaller components,
4. what package layout to use in `le-chat`,
5. how HTTP, runtime, eventing, projection, and persistence should interact,
6. how an intern should implement the system step by step.

This design does not attempt to preserve full compatibility with Pinocchio’s current public API.

That is intentional. `le-chat` is the place to simplify.

## The Core Insight

The old Pinocchio design mixes two very different kinds of complexity:

1. necessary complexity from running a streaming chat system,
2. accidental complexity from trying to be a generic framework with too many built-in surfaces.

The new `le-chat` design should keep the first and discard the second.

## What `gec-rag` Actually Uses

The best way to simplify is to keep only what the real production embedding depends on.

### `gec-rag` Composition Root

The CoinVault bootstrap in `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/server_bootstrap.go:275-399` shows the concrete features the app actually needs:

- runtime composition,
- step controller,
- event sink wrapping for projection blocks,
- chat route handling,
- websocket route handling,
- timeline hydration route,
- cancellation route,
- authorization around conversation IDs,
- UI replacement by the app.

### Runtime Composition

CoinVault owns its own runtime composition in `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/runtime.go:120-195`.

What that means:

- the chat system must allow application-owned runtime composition,
- the runtime layer must accept profile/runtime metadata,
- the system prompt can be app-specific,
- tool availability can be app-specific.

### Runner Customization

CoinVault does not just use the stock Pinocchio runner. It owns a configurable runner in `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/configurable_loop_runner.go:23-85`.

That tells us the new design must preserve:

- a runner interface,
- a clean `Start` request,
- application-owned run lifecycle hooks,
- the ability to attach app-specific execution policy.

### Conversation Authorization

CoinVault protects conversation access via `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/conversation_authorization.go:210-331`.

That means the new system must expose a clean authorization seam, but it should not own auth policy itself.

### Run Cancellation

CoinVault has an explicit control-plane cancel endpoint in `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/cancel_chat_handler.go:10-72`, backed by a simple run registry in `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/run_registry.go:18-156`.

That is a strong signal that the new design should treat run tracking and cancellation as first-class, but simple.

### Projection Hooks

CoinVault uses projection hooks in two places:

1. it wraps the event sink to extract hidden projection blocks from assistant output in `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/projectionsem/runtime.go:37-55`
2. it installs a custom timeline runtime to convert projection request events into timeline widget entities in `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/projectionsem/runtime.go:58-203`

This means the clean design must preserve:

- one hook for turning runtime events or output into app-specific domain events,
- one hook for turning domain events into timeline entities.

It does not mean we need Pinocchio’s whole global JS timeline runtime.

## What The Clean `le-chat` Design Should Keep

The first implementation should keep the following capabilities.

### Required

- conversation/source lifecycle
- runtime composition
- prompt submission with idempotency
- one-active-run queueing policy per conversation
- run cancellation
- normalized event streaming
- websocket fanout
- timeline projection
- timeline hydration
- turn snapshot persistence
- application-owned auth hook
- application-owned projection hooks

### Optional But Worth Preserving Via Explicit Extension Points

- durable event transport backend abstraction
- durable timeline store abstraction
- durable turn store abstraction

### Explicitly Not Required In V1

- built-in UI/static asset serving
- built-in debug/admin APIs
- built-in profile/schema APIs
- generic `Server` plus `Router` dual abstractions
- global SEM translator singleton
- global timeline handler registration
- JS-based timeline runtime
- stock Pinocchio compatibility wrappers

## Keep / Split / Remove Matrix

### Keep

- runtime builder pattern from `gec-rag`
- run registry and cancellation pattern from `gec-rag`
- timeline snapshot model from Pinocchio
- projection write path concept from Pinocchio
- conversation authorization seam from `gec-rag`

### Split

- conversation/source lifecycle
- runtime/runner
- request queue/idempotency
- event bus
- websocket stream delivery
- projection engine
- hydration reads
- HTTP transport

### Remove

- UI serving from core
- debug/admin routes from core
- profile APIs from core
- duplicate timeline HTTP adapters
- `Server`/`Router`/`ChatService`/`StreamHub` public layering
- JS runtime for timeline projection in V1

## Proposed Package Layout In `le-chat`

The clean design should use a small number of packages with explicit responsibilities.

```text
le-chat/
  cmd/le-chat/
    main.go

  pkg/webchat/
    doc.go
    app.go
    types.go

  pkg/webchat/httpapi/
    api.go
    types.go

  pkg/webchat/source/
    manager.go
    source.go

  pkg/webchat/runtime/
    factory.go
    session.go
    runner.go

  pkg/webchat/control/
    queue.go
    idempotency.go
    runs.go

  pkg/webchat/events/
    bus.go
    envelope.go
    publisher.go
    subscriber.go

  pkg/webchat/stream/
    hub.go
    connections.go

  pkg/webchat/projection/
    projector.go
    hooks.go
    entities.go
    hydrate.go

  pkg/webchat/persistence/
    timeline.go
    turns.go
```

This is intentionally smaller than a fully generic framework, but more structured than a single package.

## Package Responsibilities

## 1. `pkg/webchat`

This is the small facade package. It is the only package most application code should import directly.

Responsibilities:

- hold the top-level `App`,
- define the small public API,
- coordinate the lower-level packages.

Example API:

```go
type App struct {
    // unexported internals
}

func New(cfg Config) (*App, error)
func (a *App) Close() error
func (a *App) OpenConversation(ctx context.Context, in OpenConversationInput) (ConversationRef, error)
func (a *App) SendMessage(ctx context.Context, in SendMessageInput) (SendMessageResult, error)
func (a *App) Snapshot(ctx context.Context, convID string, opts SnapshotOptions) (*TimelineSnapshot, error)
func (a *App) AttachWebSocket(ctx context.Context, convID string, conn *websocket.Conn, opts StreamOptions) error
func (a *App) CancelRun(ctx context.Context, convID string, runID string) error
```

This facade should not expose lower-level implementation details like `ConvManager`, `StreamHub`, or `Router`.

## 2. `pkg/webchat/source`

This package owns conversation-like source lifecycle.

The name `source` is better than `conversation` here because what the system actually manages is:

- a stable logical chat identity,
- an event-emitting runtime attachment,
- reconnection/rebuild rules.

Responsibilities:

- create or reopen a source by conversation ID,
- store session ID and runtime fingerprint,
- maintain the active event-emitting runtime attachment,
- rebuild the source when runtime fingerprint changes,
- hold references to the subscriber/publisher lease,
- never directly own websocket clients or HTTP handlers.

Important rule:

This package should not know about:

- HTTP
- debug APIs
- UI
- profile forms

Pseudocode:

```go
type Source struct {
    ConversationID string
    SessionID      string
    RuntimeKey     string
    Fingerprint    string
    Publisher      EventPublisher
    Subscriber     EventSubscriber
    Runtime        RuntimeSession
}

type Manager interface {
    Ensure(ctx context.Context, req EnsureRequest) (*Source, error)
    Get(convID string) (*Source, bool)
    CloseConversation(convID string) error
}
```

## 3. `pkg/webchat/runtime`

This package owns runtime creation and run execution.

Responsibilities:

- define `RuntimeFactory`,
- define `RuntimeSession`,
- start LLM/tool-loop runs,
- attach turn persistence hooks,
- publish normalized events.

This package should receive:

- a source,
- a prompt,
- optional run metadata,
- optional app-specific runner config.

It should not own:

- websocket clients,
- queueing state,
- hydration reads.

## 4. `pkg/webchat/control`

This package owns prompt submission state machines.

Responsibilities:

- idempotency,
- one-active-run-per-conversation policy,
- queueing,
- run registry,
- cancellation resolution.

This is one of the most important simplifications. In current Pinocchio, these concerns are spread across `Conversation`, `ChatService`, and queue helpers. In `le-chat`, they should be explicit and isolated.

Suggested parts:

- `RequestRegistry`
- `ConversationQueue`
- `RunRegistry`

Pseudocode:

```go
type SubmitOutcome struct {
    Status     string // started, queued, duplicate, completed, error
    RunID      string
    QueueDepth int
}

type Controller interface {
    Submit(convID, idemKey string, payload PromptPayload) (SubmitOutcome, error)
    Complete(convID, idemKey string, result RunResult)
    Cancel(convID, runID string) error
}
```

## 5. `pkg/webchat/events`

This package owns normalized events and the event bus abstraction.

Responsibilities:

- define the canonical outbound event envelope,
- publish and subscribe to events,
- hide whether the backend is in-memory or Redis-backed,
- provide typed event creation helpers.

This is where the clean design should diverge from Pinocchio’s current JSON-first internal model.

Instead of immediately serializing to SEM JSON and then re-parsing it, use an internal typed model first:

```go
type EventEnvelope struct {
    ConversationID string
    RunID          string
    Sequence       uint64
    Type           string
    Payload        any
    Timestamp      time.Time
}
```

Then have adapters:

- websocket serialization adapter,
- projection adapter,
- persistence adapter.

That keeps the wire format separate from the internal model.

## 6. `pkg/webchat/stream`

This package owns live websocket delivery.

Responsibilities:

- websocket connection pool,
- connection attach/detach,
- idle timeouts,
- fanout,
- ping/pong behavior,
- optional hello/bootstrap frame.

It should consume normalized events from `pkg/webchat/events`.

It should not know:

- how prompts queue,
- how runtime composition works,
- how widgets are projected,
- how auth is decided.

## 7. `pkg/webchat/projection`

This package owns timeline projection and hydration.

Responsibilities:

- convert normalized events into timeline entities,
- persist timeline entities,
- expose hydration reads,
- expose a narrow custom hook interface for app-specific projection.

This package should preserve the idea behind Pinocchio’s projector, but in a cleaner shape:

- builtin projectors for core message/run/tool entities,
- application hook for domain widgets.

### Important Design Choice

Do not use JS reducers in V1.

Instead, define a Go hook interface:

```go
type Hook interface {
    Project(ctx context.Context, ev EventEnvelope, now time.Time) (consume bool, entities []TimelineEntity, err error)
}
```

That preserves the extensibility `gec-rag` needs, but avoids the complexity of [timeline_js_runtime.go](/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/timeline_js_runtime.go).

## 8. `pkg/webchat/persistence`

This package owns stores, but only as interfaces and constructors.

Responsibilities:

- timeline store abstraction,
- turn store abstraction,
- optional event log store if needed later.

Do not mix persistence with HTTP or UI logic.

## System Diagram

```text
HTTP API
  -> webchat.App
    -> control.Controller
    -> source.Manager
      -> runtime.Factory
      -> runtime.Runner
      -> events.Bus
      -> persistence.TurnStore

events.Bus
  -> stream.Hub
  -> projection.Projector
       -> persistence.TimelineStore
       -> projection.Hook (app-specific)
```

## Detailed Request Flow

## Flow 1: Open Or Reconnect A Conversation

```text
client
  -> POST /conversations or GET /conversations/{id}
    -> auth hook resolves actor
    -> source.Manager.Ensure(...)
      -> runtime.Factory.BuildRuntime(...)
      -> compare runtime fingerprint
      -> create or rebuild source if needed
    -> return conversation ref
```

## Flow 2: Send A Prompt

```text
client
  -> POST /conversations/{id}/messages
    -> auth hook verifies conv_id
    -> control.Submit(...)
      -> duplicate? queued? start now?
    -> if start:
         runtime.Runner.Start(...)
           -> emit user accepted event
           -> emit run started event
           -> stream assistant events
           -> persist turn snapshots
           -> emit run completed/failed/cancelled
    -> return started/queued/duplicate
```

## Flow 3: Hydrate Timeline

```text
client refresh
  -> GET /conversations/{id}/timeline?since_version=N
    -> projection.Hydrate(...)
    -> return snapshot
```

## Flow 4: Live Streaming

```text
client websocket connect
  -> GET /conversations/{id}/stream
    -> auth hook verifies conv_id
    -> stream.Hub.Attach(...)
    -> bus subscriber forwards normalized events
    -> stream serializer writes frames
```

## Flow 5: Custom Widget Projection

```text
assistant output or tool result
  -> app-specific event extractor emits domain event
  -> events.Bus publishes domain event
  -> projection.Projector sees domain event
  -> app Hook consumes it
  -> app Hook returns widget timeline entity
  -> projector persists entity
  -> stream hub fans out projection update
```

## What To Copy From Pinocchio And What Not To Copy

## Copy The Concepts, Not The Public Layering

Copy:

- the idea of a durable timeline store,
- the idea of a turn store,
- the idea of event-driven projection,
- the idea of runtime rebuilding when fingerprints change,
- the idea of per-conversation websocket delivery,
- the idea of app-owned runtime composition.

Do not copy:

- `Router`
- `Server`
- `ChatService`
- `StreamHub`
- root package UI mounting
- root package debug routes
- global timeline runtime installation

## How This Differs From The Earlier `pkg/webchatapp` Wrapper Proposal

The earlier ticket doc recommended a wrapper-first `pkg/webchatapp` strategy over existing Pinocchio internals.

That was a safe migration plan.

This new `le-chat` design is different:

- it is allowed to be cleaner because it does not need Pinocchio compatibility,
- it should not inherit the old layering,
- it should use smaller subsystems from the start,
- it should preserve app-facing functionality, not package history.

So for `le-chat`, the right answer is not “wrap the old design.” The right answer is “rebuild the smaller design directly.”

## HTTP API Design

The clean system should use one resource-oriented HTTP surface.

Suggested routes:

```text
POST /api/chat/conversations
GET  /api/chat/conversations/{id}
POST /api/chat/conversations/{id}/messages
POST /api/chat/conversations/{id}/cancel
GET  /api/chat/conversations/{id}/timeline
GET  /api/chat/conversations/{id}/stream
```

Optional later:

```text
GET /api/chat/conversations
```

### Why This Is Better

- groups all chat behavior under one root,
- keeps conversation identity central,
- avoids split mental models between `/chat`, `/ws`, and `/api/timeline`,
- matches the control-plane shape that `gec-rag` already needs.

## Public Types

The public types should stay small and application-facing.

```go
type Actor struct {
    ID          string
    DisplayName string
    Roles       []string
}

type ConversationRef struct {
    ID                 string
    SessionID          string
    RuntimeKey         string
    RuntimeFingerprint string
    Metadata           map[string]any
}

type SendMessageInput struct {
    ConversationID  string
    Text            string
    IdempotencyKey  string
    ClientMessageID string
    Metadata        map[string]any
}

type SendMessageResult struct {
    Conversation ConversationRef
    Status       string
    RunID        string
    QueueDepth   int
}
```

## Application Hooks

The clean design should explicitly preserve only two app hooks.

### Hook 1: Authorization

```go
type Authorizer interface {
    ClaimOrVerify(ctx context.Context, convID string, actor Actor) error
    Verify(ctx context.Context, convID string, actor Actor) error
}
```

This directly matches the real CoinVault behavior without forcing auth into the core.

### Hook 2: Projection

```go
type ProjectionHook interface {
    Project(ctx context.Context, ev EventEnvelope, now time.Time) (bool, []TimelineEntity, error)
}
```

This replaces the overly broad global JS timeline runtime with a typed Go hook.

## Implementation Phases

## Phase 1: Scaffold The Clean Core In `le-chat`

Create:

- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/pkg/webchat/app.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/pkg/webchat/types.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/pkg/webchat/source/manager.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/pkg/webchat/runtime/factory.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/pkg/webchat/control/runs.go`

Goal:

- define the clean boundaries first,
- use interfaces at the package seams,
- do not add HTTP yet.

## Phase 2: Implement The Event Bus And Projection Path

Create:

- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/pkg/webchat/events/envelope.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/pkg/webchat/events/bus.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/pkg/webchat/projection/projector.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/pkg/webchat/projection/hydrate.go`

Goal:

- make the internal typed event model explicit,
- make builtin projection independent from websocket serialization.

## Phase 3: Implement Runtime Execution And Cancellation

Create:

- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/pkg/webchat/runtime/runner.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/pkg/webchat/control/queue.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/pkg/webchat/control/idempotency.go`

Goal:

- start one real run,
- track one active run,
- cancel it cleanly,
- emit events into the bus.

## Phase 4: Implement Websocket Streaming And HTTP

Create:

- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/pkg/webchat/stream/hub.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/pkg/webchat/httpapi/api.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/cmd/le-chat/main.go`

Goal:

- serve the resource API,
- stream live events,
- allow hydration after refresh.

## Phase 5: Add CoinVault-Equivalent Projection Hooks

Goal:

- add app-specific extraction and projection for widget requests,
- do it via explicit Go hooks,
- keep it app-local.

This is where `inventory_cards`, `inventory_table`, `sql_table`, `stats_row`, and `stock_alert` equivalents would live if `le-chat` needs them.

## Examples Plan For `le-chat/examples/`

The examples should be treated as part of the product design, not as afterthoughts.

They serve four purposes:

- teach a new engineer how the subsystems fit together,
- prove that the runtime is truly pluggable,
- provide deterministic demos that do not require API keys or external model providers,
- double as integration tests and manual debugging fixtures.

The important design rule is:

The default examples should not depend on a real LLM.

Instead, they should depend on fake or scripted runners that emit normalized events in realistic sequences. A real LLM integration can be added later as one optional example, but it should not be required to understand or validate the architecture.

### Why Fake Runners Are Better For Examples

Fake runners are better for the first example suite because they are:

- deterministic,
- cheap to run,
- easy to test in CI,
- easy to reason about when a projection or stream bug appears,
- able to produce edge cases on demand such as partial output, duplicate events, slow runs, or cancellations.

That matters because the examples are supposed to demonstrate:

- source lifecycle,
- event flow,
- queueing,
- cancellation,
- projection,
- hydration,
- websocket fanout,
- persistence boundaries.

Those are webchat concerns, not model-quality concerns.

### Example Support Package

To avoid copy-pasting scaffolding across examples, create a small internal demo support package:

- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/examples/internal/demorunner/`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/examples/internal/demoserver/`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/examples/internal/demodata/`

Suggested contents:

- `demorunner`:
  - `EchoRunner`
  - `ScriptedRunner`
  - `SlowRunner`
  - `ToolLoopRunner`
- `demoserver`:
  - helper for wiring `pkg/webchat` into a tiny HTTP server
  - helper for installing in-memory stores
  - helper for mounting a tiny HTML page for browser demos
- `demodata`:
  - JSON or YAML event scripts
  - sample conversations
  - fake tool payloads

### Shared Runner Interface

All examples should use the same core runner contract so they validate the real architecture.

Example interface:

```go
type Runner interface {
    Start(ctx context.Context, req StartRequest) (RunHandle, error)
}

type RunHandle interface {
    ID() string
    Cancel(cause error)
}
```

Example `StartRequest` fields:

- `ConversationID`
- `RunID`
- `Message`
- `Metadata`
- `EventSink`
- `ProjectionHook`

This keeps the example runners very small while still exercising the same seams the production runner will use.

### Suggested Script Format

The `ScriptedRunner` should read a simple JSON or YAML script so examples can produce realistic event sequences without custom Go code every time.

Example:

```yaml
conversation_id: demo-1
events:
  - type: run.started
  - type: user.message.accepted
  - type: assistant.delta
    text: "Hello"
    delay_ms: 100
  - type: assistant.delta
    text: ", world"
    delay_ms: 100
  - type: tool.started
    tool_name: search_docs
  - type: tool.completed
    tool_name: search_docs
    result:
      hits: 3
  - type: assistant.completed
    text: "Hello, world. I found 3 docs."
  - type: run.completed
```

That script is enough to exercise:

- the event bus,
- websocket streaming,
- timeline projection,
- hydration after persistence,
- custom per-event projection hooks.

### Concrete Example Set

The examples should be added incrementally in numbered folders so they also express implementation order.

### `examples/01-minimal-echo`

Purpose:

- prove the smallest possible end-to-end app,
- demonstrate that no real LLM is required,
- show the baseline HTTP plus timeline plus stream shape.

What it should include:

- in-memory source store
- in-memory turn store
- in-memory timeline store
- `EchoRunner`
- minimal HTML client or CLI output

What it should demonstrate:

- create conversation
- send message
- receive a few assistant deltas
- fetch hydrated timeline

Subsystems covered:

- source lifecycle
- runtime seam
- event normalization
- timeline projection
- hydration

### `examples/02-scripted-stream`

Purpose:

- become the canonical streaming demo,
- make the event model easy to inspect and debug.

What it should include:

- `ScriptedRunner`
- one or more event script files in `examples/internal/demodata/`
- a browser page that renders raw events and projected timeline items side by side

What it should demonstrate:

- run started
- assistant token deltas
- tool call start and finish
- assistant completion
- run completion

Subsystems covered:

- normalized events
- event bus ordering
- stream delivery
- projection updates during a run

### `examples/03-reconnect-and-hydrate`

Purpose:

- explain the difference between live stream delivery and durable timeline state.

What it should include:

- `ScriptedRunner`
- intentionally delayed event emission
- a demo page with reconnect and refresh buttons

What it should demonstrate:

- receive some live events,
- disconnect,
- reconnect,
- fetch timeline snapshot,
- continue receiving live events after reconnect.

Subsystems covered:

- source lifecycle
- replay and hydration semantics
- websocket reconnection behavior

### `examples/04-cancel-run`

Purpose:

- make cancellation behavior explicit and testable.

What it should include:

- `SlowRunner`
- cancel button or CLI command
- visible run state in the demo page

What it should demonstrate:

- long-running stream,
- cancel request,
- terminal cancellation event,
- timeline reflects interrupted run state.

Subsystems covered:

- run registry
- cancellation control plane
- terminal event handling

### `examples/05-idempotent-submit`

Purpose:

- prove that request control is separate from transport.

What it should include:

- duplicate submits with the same idempotency key
- a visible log of accepted, deduplicated, and queued requests

What it should demonstrate:

- first request starts a run,
- second identical request is deduplicated or attached to existing work,
- different request queues behind the active run.

Subsystems covered:

- idempotency
- per-conversation queueing
- control-plane behavior

### `examples/06-projection-hooks`

Purpose:

- show how app-specific domain events become timeline entities without rebuilding the core.

What it should include:

- `ScriptedRunner` or `ToolLoopRunner`
- one custom hook that turns a domain event into a widget-like timeline item
- one custom hook that extracts a domain event from runner output

What it should demonstrate:

- raw runtime event
- app hook extracts domain event
- projection hook produces custom timeline entity
- hydration returns the custom entity later

Subsystems covered:

- app extension hooks
- projection customization
- persistence of custom timeline entities

### `examples/07-websocket-fanout`

Purpose:

- prove one conversation can have multiple listeners.

What it should include:

- one scripted run
- two subscribers, ideally two browser tabs or one browser and one CLI consumer

What it should demonstrate:

- both clients receive the same live events,
- one disconnecting does not kill the source,
- idle behavior remains isolated to the connection, not the conversation.

Subsystems covered:

- websocket hub
- connection lifecycle
- fanout behavior

### `examples/08-inmemory-vs-persistent-store`

Purpose:

- demonstrate the storage seam clearly.

What it should include:

- same app with two modes:
  - in-memory
  - persistent, preferably SQLite or file-backed

What it should demonstrate:

- identical HTTP surface in both modes,
- restart behavior differs only because persistence is enabled,
- timeline hydration survives process restart in persistent mode.

Subsystems covered:

- turn persistence
- timeline persistence
- storage abstraction

### `examples/09-fake-tools-runner`

Purpose:

- demonstrate the tool-loop shape without a real model.

What it should include:

- `ToolLoopRunner`
- fake tools such as:
  - `search_docs`
  - `lookup_customer`
  - `render_chart`

What it should demonstrate:

- assistant requests a tool,
- tool starts,
- tool completes,
- assistant incorporates tool result,
- projected timeline may show a tool card or a result entity.

Subsystems covered:

- runtime composition
- event normalization for tool calls
- projection of non-message events

### `examples/10-gec-rag-shape`

Purpose:

- provide the production-shaped reference demo without full `gec-rag` complexity.

What it should include:

- auth hook
- runtime builder
- cancel endpoint
- timeline endpoint
- websocket endpoint
- projection hook

What it should demonstrate:

- the exact app seams the architecture was designed around,
- how to embed the clean `le-chat` webchat system into a real application.

Subsystems covered:

- full integration path
- app-owned policy seams

### CLI-Only Utilities

Two non-browser examples are worth adding because they make debugging easier:

### `examples/cli-scripted-run`

Purpose:

- run one scripted conversation and print normalized events to stdout.

Why it is useful:

- easy to use in tests,
- easy to diff expected versus actual event flow,
- no browser required.

### `examples/cli-replay`

Purpose:

- replay a stored event log through the projector and print hydrated timeline entities.

Why it is useful:

- isolates projection bugs from runtime bugs,
- helps verify backwards-compatible timeline interpretation if event schemas evolve.

## Recommended Build Order For The Examples

The examples should not all be built at once.

Build them in this order:

1. `01-minimal-echo`
2. `02-scripted-stream`
3. `04-cancel-run`
4. `03-reconnect-and-hydrate`
5. `05-idempotent-submit`
6. `06-projection-hooks`
7. `07-websocket-fanout`
8. `08-inmemory-vs-persistent-store`
9. `09-fake-tools-runner`
10. `10-gec-rag-shape`

That order mirrors the architecture rollout:

- first basic end-to-end flow,
- then streaming,
- then control-plane behavior,
- then durability,
- then app customization,
- then production-shaped embedding.

## What Each Example Should Teach The Intern

By the time a new intern has read and run the examples, they should understand:

- `01-minimal-echo`: what the smallest successful system looks like
- `02-scripted-stream`: what normalized events look like during a run
- `03-reconnect-and-hydrate`: why hydration is not the same as live delivery
- `04-cancel-run`: how control-plane cancellation interacts with run state
- `05-idempotent-submit`: why idempotency and queueing are distinct concerns
- `06-projection-hooks`: where app-specific customization belongs
- `07-websocket-fanout`: why connections and conversations are different lifecycles
- `08-inmemory-vs-persistent-store`: which behavior belongs to persistence rather than runtime
- `09-fake-tools-runner`: how tool execution appears in the event model
- `10-gec-rag-shape`: how a real application embeds the system cleanly

## Suggested Pseudocode For The `App`

```go
func (a *App) SendMessage(ctx context.Context, in SendMessageInput) (SendMessageResult, error) {
    actor := a.actorFromContext(ctx)
    if err := a.authorizer.ClaimOrVerify(ctx, in.ConversationID, actor); err != nil {
        return SendMessageResult{}, err
    }

    src, err := a.sources.Ensure(ctx, EnsureRequest{
        ConversationID: in.ConversationID,
        Actor:          actor,
        Trigger:        TriggerSendMessage,
    })
    if err != nil {
        return SendMessageResult{}, err
    }

    outcome, err := a.control.Submit(src.ConversationID, in.IdempotencyKey, PromptPayload{
        Text:            in.Text,
        ClientMessageID: in.ClientMessageID,
        Metadata:        in.Metadata,
    })
    if err != nil {
        return SendMessageResult{}, err
    }

    if outcome.Status == "started" {
        go a.runtime.StartRun(ctx, src, outcome.RunID, in)
    }

    return SendMessageResult{
        Conversation: toConversationRef(src),
        Status:       outcome.Status,
        RunID:        outcome.RunID,
        QueueDepth:   outcome.QueueDepth,
    }, nil
}
```

## Testing Strategy

The system should be tested subsystem by subsystem.

### Source Tests

- create source
- rebuild when fingerprint changes
- preserve source when fingerprint is unchanged

### Control Tests

- duplicate idempotency key
- queue second prompt behind first
- cancel current run
- reject stale cancel for wrong run ID

### Event Tests

- publish ordered events
- subscribe and receive replay/live events

### Projection Tests

- project user message event
- project assistant streaming updates
- project app-specific widget event
- hydrate snapshot by version

### Stream Tests

- attach websocket
- receive live events
- drop idle connection

### HTTP Tests

- open conversation
- send message
- cancel message
- fetch timeline
- attach stream

## Risks And Tradeoffs

### Risk: Under-Generalizing Too Early

If `le-chat` copies too little, it may later need features that Pinocchio already had.

Mitigation:

- keep the architecture open at the seams,
- use interfaces for transport, projection, and persistence,
- add functionality back only when it becomes necessary.

### Risk: Rebuilding Too Much

A greenfield design can drift into “rewrite everything.”

Mitigation:

- preserve only proven `gec-rag` use cases,
- treat Pinocchio as a source of concepts, not package structure,
- keep the first version intentionally small.

### Tradeoff: Less Generic At First

This design is less generic than current Pinocchio.

That is acceptable because the explicit strategy is:

- optimize for clarity and actual use first,
- re-generalize later only when needed.

## What A New Intern Should Understand First

If a new intern starts this work, they should read in this order:

1. `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/server_bootstrap.go`
2. `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/runtime.go`
3. `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/configurable_loop_runner.go`
4. `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/run_registry.go`
5. `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/cancel_chat_handler.go`
6. `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/conversation_authorization.go`
7. `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/projectionsem/runtime.go`
8. `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/conversation.go`
9. `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/timeline_projector.go`
10. `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/http/api.go`

Then they should implement the `le-chat` subsystem from this doc, not from the old Pinocchio package surface.

## Final Recommendation

For `le-chat`, do not start from `Router`, `Server`, `ChatService`, or `StreamHub`.

Start from:

1. source lifecycle,
2. runtime execution,
3. request/run control,
4. normalized events,
5. stream delivery,
6. projection and hydration,
7. one small HTTP adapter.

That will give `le-chat` a clean architecture that preserves what `gec-rag` actually needs while intentionally leaving behind deprecated and framework-specific Pinocchio complexity.

## References

### Current `le-chat` State

- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/README.md`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/cmd/le-chat/main.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/pkg/doc.go`

### `gec-rag` Files That Define The Kept Functionality

- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/server_bootstrap.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/runtime.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/configurable_loop_runner.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/run_registry.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/cancel_chat_handler.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/conversation_authorization.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/projectionsem/runtime.go`

### Pinocchio Files Used As Conceptual Input

- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/conversation.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/chat_service.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/conversation_service.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/stream_hub.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/http/api.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/timeline_projector.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/timeline_registry.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/timeline_js_runtime.go`

### Earlier Ticket Documents

- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/ttmp/2026/04/07/WEBCHAT-001--refactor-pinocchio-webchat-into-a-reusable-package/design-doc/01-pinocchio-webchat-split-analysis-and-implementation-guide.md`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/ttmp/2026/04/07/WEBCHAT-001--refactor-pinocchio-webchat-into-a-reusable-package/sources/local/01-review-docs-pinocchio-webchat-public-api-design.md`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/le-chat/ttmp/2026/04/07/WEBCHAT-001--refactor-pinocchio-webchat-into-a-reusable-package/sources/local/02-review-docs-pinocchio-webchat-full-cleanup-plan.md`
