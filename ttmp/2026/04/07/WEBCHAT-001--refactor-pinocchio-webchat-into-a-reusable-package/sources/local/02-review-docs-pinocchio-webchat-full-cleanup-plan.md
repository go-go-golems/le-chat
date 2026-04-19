---
Title: Review Docs Pinocchio Webchat Full Cleanup Plan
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
Summary: Imported review note describing a broad structural cleanup plan for pinocchio/pkg/webchat.
LastUpdated: 2026-04-07T12:12:00-04:00
WhatFor: Preserve the earlier package-cleanup plan inside the ticket workspace.
WhenToUse: Use when comparing the current incremental package-split approach with the earlier full cleanup proposal.
---

# Pinocchio `pkg/webchat` full cleanup refactoring plan

## Executive summary

`pkg/webchat` is currently acting as a framework-sized package rather than a chat package. It mixes:

- conversation lifecycle and runtime rebuilds,
- request queueing/idempotency,
- LLM runner startup,
- event transport over Watermill/Redis,
- websocket fanout,
- SEM translation,
- timeline projection and hydration,
- debug APIs,
- profile/schema APIs,
- UI/static asset serving,
- server lifecycle helpers.

That is why the package feels intricate: the complexity is real, but most of it is not essential chat complexity. It is accumulated boundary failure.

The correct cleanup is **not** a single micro-refactor. It is a structural split that keeps the behavior but redraws ownership lines.

This document proposes a full cleanup that preserves behavior while reducing hidden coupling, duplicate code paths, and global state.

---

## What the package currently does

### 1. Conversation/runtime lifecycle

Files:
- `conversation.go`
- `conv_manager_eviction.go`
- `llm_state.go`
- `send_queue.go`
- `turn_snapshot_hook.go`
- `turn_persister.go`

Responsibilities:
- create or reuse conversations,
- track runtime key/fingerprint/profile version,
- maintain request queue + idempotency records,
- create/stop/rebuild per-conversation stream state,
- manage idle cleanup and eviction,
- build or rebuild LLM execution state,
- snapshot turns into durable stores.

### 2. Chat start / runner orchestration

Files:
- `chat_service.go`
- `conversation_service.go`
- `llm_loop_runner.go`
- `runner.go`
- `loops.go`

Responsibilities:
- accept prompt submissions,
- resolve or create conversations,
- prepare runner start envelopes,
- launch LLM/tool loops,
- preserve idempotency and queue semantics,
- emit special user-message SEM/timeline events.

### 3. Streaming transport and websocket lifecycle

Files:
- `stream_backend.go`
- `stream_coordinator.go`
- `stream_hub.go`
- `connection_pool.go`
- `ws_publisher.go`

Responsibilities:
- build publisher/subscriber pairs,
- subscribe to per-conversation topics,
- derive stream cursor/sequence,
- translate events to SEM frames,
- broadcast frames to websocket connections,
- manage idle timers and backpressure.

### 4. SEM translation and frame handling

Files:
- `sem_translator.go`
- `sem_buffer.go`

Responsibilities:
- map Geppetto events to SEM wire envelopes,
- cache message/tool IDs for streaming stability,
- keep debug copies of raw frames.

### 5. Timeline projection and hydration

Files:
- `timeline_projector.go`
- `timeline_registry.go`
- `timeline_handlers_bootstrap.go`
- `timeline_handlers_builtin.go`
- `timeline_js_runtime.go`
- `timeline_entity_v2.go`
- `timeline_service.go`
- `timeline_upsert.go`

Responsibilities:
- parse SEM frames,
- project frames into timeline entities,
- throttle delta writes,
- run custom registered timeline handlers,
- run optional JS reducers/handlers,
- read timeline snapshots,
- push timeline upsert notifications to clients.

### 6. HTTP/UI/server surfaces

Files:
- `router.go`
- `router_options.go`
- `router_deps.go`
- `router_timeline_api.go`
- `router_debug_routes.go`
- `server.go`
- `http/api.go`
- `http/profile_api.go`

Responsibilities:
- assemble core services,
- retain compatibility constructors,
- mount UI assets,
- expose timeline/debug/profile APIs,
- build `http.Server`,
- run the event router and eviction loop.

---

## Problems that make the package feel much more complex than it should

### A. `Conversation` is a god object

`Conversation` currently owns runtime metadata, the event sink, LLM state, subscriber ownership, websocket pool, stream coordinator, debug SEM buffer, timeline projector, request queueing, and activity timestamps.

That creates:
- too many reasons to change,
- hard-to-audit locking rules,
- debug code living inside core runtime state,
- implicit coupling between unrelated concerns.

### B. Three service surfaces cover one subsystem

The package currently exposes:
- `ConversationService`
- `ChatService`
- `StreamHub`

These are not independent domains. They are thin wrappers over the same conversation manager + transport state. This adds naming, lifecycle, and dependency overhead without buying much isolation.

### C. Internal processing is JSON-first instead of typed

Current flow:
- Geppetto event
- translate to SEM JSON bytes
- patch JSON to add `seq` / `stream_id`
- broadcast raw bytes
- parse the same JSON again in the timeline projector
- maybe decode embedded protobuf JSON again

This is the biggest avoidable complexity source.

### D. Global registries and singletons hide behavior

Examples:
- global `defaultEventTranslator`
- global SEM registry handlers
- global timeline handler registry
- global JS timeline runtime registration

These create:
- process-wide behavior coupling,
- test fragility,
- difficulty embedding multiple isolated webchat instances,
- unclear startup ordering.

### E. Timeline writes happen through multiple paths

Today timeline state is updated through several partially overlapping mechanisms:
- stream-projected SEM frames,
- `StartRequest.Timeline` emitter passed into runners,
- `LLMLoopRunner.projectUserChatMessageTimeline(...)`,
- websocket timeline-upsert emission hooks.

This means the write path is not singular. That is a maintenance risk.

### F. Runtime composition is effectively done twice

`ConvManager.GetOrCreate(...)` calls the runtime composer to obtain sink/fingerprint/runtime key.

`ensureLLMState(...)` composes runtime again to obtain engine and system prompt.

That means one conceptual operation is split across two different lifecycle stages, with the same composer interface doing both jobs. It is wasteful and easy to misunderstand.

### G. Debug support is embedded in the core lifecycle

`semBuf` exists only for debug/event inspection. It lives in the core conversation object and receives every frame by default, duplicating memory and widening the core state surface.

### H. HTTP responsibilities are mixed with core orchestration

The package contains:
- static asset serving,
- core API routing,
- timeline handler construction,
- debug API routing,
- profile registry API routing,
- server process lifecycle.

That is much too much for one package root.

### I. There is visible migration residue / dead surface area

Examples:
- `ChatService` is explicitly a migration wrapper over `ConversationService`.
- `router_timeline_api.go` duplicates logic already available via `http/api.go`.
- `timeline_upsert.go` duplicates behavior also present in `conversation_service.go`.
- `Router.WithDB(...)` stores `db` but the field is unused.
- `StreamHubConfig.SendNotifier` is present but unused.
- `RunLoop` / `ToolCallingLoop` appear to be leftover abstraction surface rather than central runtime architecture.

---

## Full cleanup goals

1. Keep all required capabilities:
   - websocket fanout,
   - Redis or in-memory transport,
   - timeline hydration,
   - queueing/idempotency,
   - turn snapshots,
   - optional debug APIs,
   - optional profile APIs,
   - optional JS timeline reducers.

2. Make the internal model simple enough that one can explain the runtime in a few sentences.

3. Collapse duplicate or wrapper-only APIs.

4. Replace raw JSON as the internal transport representation.

5. Make optional features actually optional in code structure.

6. Keep a compatibility façade during migration, then delete it.

---

## Target architecture after cleanup

### New package layout

```text
pkg/webchat/
  facade.go                    // temporary compatibility surface only
  app.go                       // high-level bundle constructor
  config.go                    // shared options/settings

pkg/webchat/conversations/
  manager.go                   // live conversation registry
  state.go                     // conversation state pieces
  queue.go                     // request queue/idempotency
  runtime.go                   // runtime state + rebuild logic
  sessions.go                  // lazy LLM session init
  turns.go                     // turn snapshot integration
  eviction.go                  // idle eviction

pkg/webchat/transport/
  backend.go                   // in-memory/redis transport backend
  coordinator.go               // subscriber loop
  dispatcher.go                // typed frame fanout to sinks
  websocket_pool.go            // per-connection writers/backpressure
  websocket_service.go         // attach/detach websocket connections
  subscription.go              // explicit subscriber ownership handle

pkg/webchat/sem/
  frame.go                     // typed SEM envelope
  translator.go                // instance-scoped translator
  registry.go                  // instance-scoped event handlers
  marshal.go                   // wire encoding only at boundaries

pkg/webchat/timeline/
  projector.go                 // typed-frame projection
  handlers.go                  // builtin handler registry (instance scoped)
  runtime_js.go                // optional JS runtime bridge
  entities.go                  // entity builders
  service.go                   // snapshot reads
  notifier.go                  // optional timeline.upsert fanout

pkg/webchat/httpapi/
  chat.go                      // /chat helper
  ws.go                        // /ws helper
  timeline.go                  // /api/timeline helper
  ui.go                        // embedded UI serving only

pkg/webchat/debugapi/
  handler.go                   // debug endpoints
  inspector.go                 // inspector interfaces + adapters

pkg/webchat/profileapi/
  handler.go                   // profile/schema endpoints

pkg/webchat/server/
  http_server.go               // optional process runner wrapper
```

### Core objects after cleanup

#### 1. `conversations.Manager`
Owns:
- live conversation map,
- runtime rebuild policy,
- request queue/idempotency,
- activity tracking + eviction,
- session state initialization.

Does **not** own:
- debug handlers,
- HTTP muxes,
- JS timeline runtime globals,
- UI asset serving.

#### 2. `transport.Dispatcher`
A single fanout path for typed frames.

Every frame, regardless of origin, goes through the same dispatcher:
- append to optional debug ring,
- broadcast to websockets,
- project to timeline,
- update last seen version,
- optionally emit metrics.

This removes multiple semi-overlapping frame/timeline write paths.

#### 3. `sem.Frame`
Internal representation:

```go
type Frame struct {
    Type     string
    ID       string
    Seq      uint64
    StreamID string
    Data     proto.Message
    Metadata proto.Message
}
```

Only the websocket boundary or persistence boundary marshals JSON.

#### 4. `timeline.Projector`
Consumes `sem.Frame`, not raw JSON bytes.

Custom handlers and JS reducers also receive typed frame payloads or a stable typed DTO derived from them.

#### 5. `App`
A thin composition root that wires services together and exposes:
- `Chat()`
- `WebSockets()`
- `Timeline()`
- `UIHandler()`
- `APIHandler()`
- maybe `DebugHandler()` if enabled.

No root object should manually own every internal dependency field.

---

## Target runtime flow

### Remote engine event flow

```text
Watermill message
  -> transport.Coordinator
  -> sem.Translator
  -> sem.Frame
  -> transport.Dispatcher
      -> websocket pool
      -> timeline projector
      -> optional debug ring
```

### Local synthetic event flow

```text
local code (user chat.message, timeline.upsert, ws hello/pong if still modeled as SEM)
  -> sem.Frame
  -> transport.Dispatcher
      -> websocket pool
      -> timeline projector
      -> optional debug ring
```

There is one fanout path, not several.

### Chat start flow

```text
HTTP /chat
  -> request resolver
  -> conversations.Manager.EnsureRuntime(...)
  -> conversations.Manager.Submit(...)
  -> runner.Start(...)
  -> runner emits engine events and optional local frames
  -> transport.Dispatcher handles all fanout/projection
```

---

## File-by-file fate map

### Keep but move/split

| Current file | Fate | Target location | Notes |
|---|---|---|---|
| `conversation.go` | split heavily | `conversations/manager.go`, `conversations/runtime.go`, `conversations/state.go` | extract runtime state, transport attachments, activity tracking |
| `conv_manager_eviction.go` | keep | `conversations/eviction.go` | good logic, wrong package layer |
| `llm_state.go` | merge into runtime/session state | `conversations/sessions.go` | stop recomposing runtime twice |
| `send_queue.go` | keep | `conversations/queue.go` | queue logic is useful and nicely testable |
| `turn_snapshot_hook.go` | keep | `conversations/turns.go` | make turn persistence a submodule |
| `turn_persister.go` | keep | `conversations/turns.go` | merge with snapshot hook logic |
| `llm_loop_runner.go` | keep but simplify | `conversations/runner_llm.go` | remove direct timeline special-casing |
| `stream_backend.go` | keep | `transport/backend.go` | replace `(Subscriber, bool)` with explicit handle |
| `stream_coordinator.go` | keep but rewrite around typed frames | `transport/coordinator.go` | delete JSON patch helpers |
| `connection_pool.go` | keep almost as-is | `transport/websocket_pool.go` | small rename/cleanup |
| `sem_translator.go` | keep but rewrite | `sem/translator.go` | instance-scoped registry, typed frames |
| `timeline_projector.go` | keep but rewrite input type | `timeline/projector.go` | consume typed frames |
| `timeline_js_runtime.go` | keep | `timeline/runtime_js.go` | instance-scoped registration |
| `timeline_entity_v2.go` | keep | `timeline/entities.go` | small helper module |
| `timeline_service.go` | keep | `timeline/service.go` | already tiny and clean |
| `http/api.go` | split | `httpapi/chat.go`, `httpapi/ws.go`, `httpapi/timeline.go` | keep handler logic out of root package |
| `http/profile_api.go` | move out of core | `profileapi/handler.go` | unrelated to conversation transport core |
| `server.go` | keep as optional wrapper | `server/http_server.go` | should not mirror core fields/methods |

### Merge / collapse

| Current files | Fate | Target |
|---|---|---|
| `chat_service.go` + `conversation_service.go` + `stream_hub.go` | collapse into two actual services | `conversations/service.go` and `transport/websocket_service.go` |
| `timeline_upsert.go` + duplicated code in `conversation_service.go` | collapse into one notifier | `timeline/notifier.go` |
| `router.go` + `router_options.go` + `router_deps.go` | reduce to composition/builder only | `app.go`, `config.go`, maybe `builder.go` |

### Delete after migration

| Current file / concept | Why |
|---|---|
| `types.go` catch-all fields | move every type to its own owning package/file |
| `sem_buffer.go` from core conversation state | replace with optional debug ring in `debugapi` adapter |
| `router_timeline_api.go` | duplicate of generic timeline handler construction |
| `timeline_upsert.go` root helper duplication | consolidate in timeline notifier |
| `WithDB(...)` / `db` field | dead surface |
| `StreamHubConfig.SendNotifier` | dead field |
| `RunLoop` / `ToolCallingLoop` if no remaining call sites | legacy abstraction |
| temporary compatibility wrappers (`ChatServiceConfig = ConversationServiceConfig`, `NewChatServiceFromConversation`, etc.) | once external callers migrate |

---

## Critical design changes

### 1. Replace raw JSON frame plumbing with a typed SEM frame

#### Current bad pattern
- translator returns `[][]byte`
- coordinator reparses JSON to stamp cursor
- projector reparses JSON to understand event type
- projector parses embedded protobuf JSON again

#### New pattern

```go
type Frame struct {
    Type     string
    ID       string
    Cursor   transport.Cursor
    Data     proto.Message
    Metadata proto.Message
}
```

Translator returns `[]Frame`.

Coordinator stamps cursor once.

Projector switches on `Frame.Type` and type-asserts `Frame.Data`.

Websocket code marshals `Frame` to JSON only when writing to the network.

#### Expected simplification
- delete `patchSEMPayloadWithCursor(...)`
- delete `SemanticEventsFromEventWithCursor(...)`
- delete `semEnvelope` JSON reparse from projector
- make reducers/handlers reason about real typed payloads

### 2. Centralize all frame fanout through `transport.Dispatcher`

Current state has too many special paths.

New dispatcher API:

```go
type Dispatcher interface {
    Dispatch(ctx context.Context, convID string, f sem.Frame) error
}
```

Dispatcher responsibilities:
- optional session filter,
- optional debug ring append,
- websocket fanout,
- timeline projection,
- conversation version bookkeeping.

This is the real simplification center.

### 3. Split `Conversation` into owned sub-states

Suggested shape:

```go
type Conversation struct {
    ID        string
    SessionID string

    Runtime  RuntimeState
    Requests RequestState
    Streams  StreamState
    Timing   ActivityState
}

type RuntimeState struct {
    Key                 string
    Fingerprint         string
    ProfileVersion      uint64
    Metadata            map[string]any
    InferenceSettings   *aisettings.InferenceSettings
    ResolvedRuntime     *infruntime.ProfileRuntime
    Sink                events.EventSink
    Engine              engine.Engine
    SeedSystemPrompt    string
    Session             *session.Session
}

type RequestState struct {
    ActiveKey string
    Queue     []QueuedRequest
    Records   map[string]*RequestRecord
}

type StreamState struct {
    Subscription transport.Subscription
    Coordinator  *transport.Coordinator
    WebSockets   *transport.WebSocketPool
}

type ActivityState struct {
    CreatedAt    time.Time
    LastActivity time.Time
    LastVersion  uint64
}
```

Debug buffers, timeline projector internals, and handler registries should not be direct `Conversation` fields.

### 4. Stop composing runtime twice

#### Current issue
`GetOrCreate(...)` composes runtime once. `ensureLLMState(...)` composes it again.

#### Fix
Either:
- store the composed engine/sink/seed prompt in `RuntimeState` once, or
- split the composer interface into two explicit pieces:
  - `DescribeRuntime(...)` -> key/fingerprint/metadata/sink policy
  - `BuildExecutionRuntime(...)` -> engine + seed prompt

The cleaner version for this package is to compose once and store the result.

### 5. Make global registries instance-scoped

#### Event translator
Current:
- global `defaultEventTranslator`
- global handler registry in `sem/registry`

Target:

```go
type Translator struct {
    handlers map[reflect.Type][]Handler
    messageIDs sync.Map
    toolCallCache sync.Map
}
```

#### Timeline handlers
Current:
- global handler map
- global optional runtime bridge

Target:

```go
type HandlerSet struct {
    handlers map[string][]Handler
    runtime  Runtime
}
```

One app instance should not silently affect another.

### 6. Remove debug concerns from the hot path by default

Instead of every conversation carrying `semBuf`, inject an optional debug ring through the dispatcher when debug routes are enabled.

That makes debug truly optional and removes duplicate memory usage in the default path.

### 7. Reduce the root package to a façade, not a framework dump

The root `pkg/webchat` package should export only:
- high-level constructors,
- a compact compatibility surface,
- maybe shared DTOs that are intentionally part of the public API.

Everything else should be in owning subpackages.

---

## Detailed phased implementation plan

## Phase 0: Freeze behavior with characterization tests

Before moving code, add black-box tests that describe the package from the outside.

Add or preserve tests for:
- `/chat` idempotency replay semantics,
- queued prompt promotion semantics,
- runtime fingerprint rebuild behavior,
- websocket hello/ping/pong contract,
- stream `seq` derivation from Redis stream IDs,
- timeline hydration after streaming and after local user message projection,
- debug conversation/detail routes,
- JS timeline reducer consume/non-consume semantics,
- turn snapshot persistence with runtime key/inference ID.

Goal: create a safe outer shell before structural movement.

## Phase 1: Introduce typed `sem.Frame` without changing public APIs

Work:
- add `sem.Frame` and `MarshalJSON` / `UnmarshalJSON` boundary helpers,
- add translator methods that return `[]Frame`,
- keep existing `[][]byte` API as a compatibility shim on top of typed frames.

Delete later:
- direct JSON-first helpers.

Risk:
- event payload mismatches.

Mitigation:
- golden tests on wire JSON for representative frame types.

## Phase 2: Introduce `transport.Dispatcher`

Work:
- create a dispatcher that takes typed frames,
- move websocket broadcast + timeline projection + lastSeenVersion update into it,
- route stream coordinator output through dispatcher,
- route local synthetic events through the same dispatcher.

Result:
- user chat messages no longer need separate “publish + project timeline” logic.
- timeline upsert notifications no longer need to live in both router and service layers.

## Phase 3: Split conversation state and remove god-object coupling

Work:
- extract `RuntimeState`, `RequestState`, `StreamState`, `ActivityState`,
- move queue logic behind methods on `RequestState` or `Queue`,
- keep a thin `Conversation` aggregate that references those pieces.

Result:
- clearer ownership,
- less lock confusion,
- easier debug inspector adapters.

## Phase 4: Compose runtime once

Work:
- change `GetOrCreate` to persist the composed runtime artifacts needed later,
- remove second runtime composition inside `ensureLLMState`,
- rename `ensureLLMState` to `ensureSession` or `ensureExecutionSession`.

Result:
- simpler lifecycle,
- fewer expensive runtime composer calls,
- easier reasoning about runtime rebuilds.

## Phase 5: Collapse service wrappers

Work:
- replace `ConversationService` + `ChatService` with one `conversations.Service`,
- replace `StreamHub` with `transport.WebSocketService`,
- keep root compatibility methods forwarding to the new services.

Result:
- fewer almost-identical entrypoints,
- simpler docs,
- less config duplication.

## Phase 6: Extract transport package

Work:
- move `stream_backend.go`, `stream_coordinator.go`, `connection_pool.go`, `ws_publisher.go` into `transport/`,
- replace `(message.Subscriber, bool, error)` with:

```go
type Subscription struct {
    Subscriber message.Subscriber
    Owned      bool
}
```

- keep start/stop/close semantics explicit.

Result:
- transport code no longer depends on conversation or router details except through narrow interfaces.

## Phase 7: Extract timeline package and make handlers instance-scoped

Work:
- move projector, handlers, JS runtime, entity helpers, snapshot service into `timeline/`,
- replace package globals with `HandlerSet` and `RuntimeBridge` owned by the projector/app instance,
- keep builtin handler bootstrap explicit and local to the app.

Result:
- no more process-global behavior mutation,
- cleaner tests,
- embedders can safely run multiple differently configured instances.

## Phase 8: Extract debug and profile HTTP layers

Work:
- move `router_debug_routes.go` into `debugapi/handler.go`,
- move `http/profile_api.go` into `profileapi/handler.go`,
- define inspector interfaces instead of direct access to conversation internals where possible.

Suggested debug inspector seams:

```go
type ConversationInspector interface {
    ListLive() []ConversationDebugView
    GetLive(convID string) (ConversationDebugView, bool)
    Events(convID string, filter EventFilter) ([]DebugEvent, error)
}
```

Result:
- core package no longer owns debug HTTP details,
- debug can be omitted without touching hot runtime structures.

## Phase 9: Reduce `Router` to composition only

Work:
- replace root `Router` with either `App` or `Builder` plus handler bundles,
- make UI serving a standalone handler,
- make timeline/debug/profile handlers plain constructors in their packages,
- remove duplicate timeline HTTP handler logic from `router_timeline_api.go`.

Result:
- `Router` stops being a kitchen sink.

## Phase 10: Compatibility façade

Work:
- keep legacy exported constructors and types in root package for one migration window,
- forward them to the new implementation,
- mark every compatibility symbol with a removal target release.

Examples:
- `NewServer(...)` -> build `server.HTTPServer` from `App`
- `NewChatServiceFromConversation(...)` -> compatibility wrapper only
- `StreamHub()` -> `WebSockets()` wrapper

## Phase 11: Delete compatibility residue

Delete:
- alias config types,
- wrapper-only services,
- unused DB field/options,
- duplicate timeline upsert emission code,
- raw JSON frame helpers,
- global registries.

## Phase 12: Documentation and naming cleanup

Update docs so the architecture is described in terms of:
- conversations,
- transport,
- sem translation,
- timeline projection,
- optional HTTP/debug/profile adapters.

No document should describe `pkg/webchat` as a monolithic subsystem after cleanup.

---

## Concrete API sketches for the cleaned system

### High-level bundle

```go
type App struct {
    Conversations *conversations.Service
    WebSockets    *transport.WebSocketService
    Timeline      *timeline.Service
    UI            http.Handler
    CoreAPI       http.Handler
    DebugAPI      http.Handler // optional
    ProfileAPI    http.Handler // optional
}
```

### Conversation service

```go
type Service interface {
    Ensure(ctx context.Context, req RuntimeRequest) (Handle, error)
    Submit(ctx context.Context, req SubmitRequest) (SubmitResult, error)
    PrepareRun(ctx context.Context, req PrepareRunRequest) (Handle, RunRequest, error)
}
```

### Websocket service

```go
type WebSocketService interface {
    Attach(ctx context.Context, convID string, conn *websocket.Conn, opts AttachOptions) error
}
```

### Dispatcher

```go
type Dispatcher interface {
    Dispatch(ctx context.Context, convID string, frame sem.Frame) error
}
```

This is the main internal seam.

---

## What I would explicitly preserve

These are good ideas already present in the code:

1. `ConnectionPool` architecture.
   The per-connection writer goroutine plus non-blocking enqueue design is sound.

2. Idle stream stop + separate eviction loop.
   Stopping transport before full eviction is reasonable.

3. App-owned runtime composer / request resolver split.
   Policy should remain app-owned.

4. Durable timeline hydration.
   Reconnect hydration is worth keeping.

5. Turn snapshot persistence seams.
   These are useful and should remain optional modules.

6. Handler-first HTTP integration.
   Letting apps own `/chat` and `/ws` is good.

---

## What I would explicitly remove or demote

1. Wrapper-only service layering (`ChatService`, `ConversationService`, `StreamHub`) once migration ends.
2. Global handler registries.
3. JSON round-tripping in internal frame flow.
4. Debug frame buffering in the default runtime path.
5. Duplicate timeline HTTP handlers.
6. Duplicate timeline upsert emission code.
7. Unused config fields and dead constructors/options.

---

## Expected outcomes after the cleanup

### What becomes simpler

- One can explain the runtime in one paragraph.
- New SEM event types only touch translator + projector/handler, not multiple transport layers.
- Timeline behavior is local to the timeline module.
- Debug routes stop forcing debug state into core conversations.
- Runtime rebuild logic becomes legible.
- HTTP composition becomes ordinary handler wiring instead of root-package orchestration magic.

### What gets smaller

- root package public API,
- number of “almost the same” service structs,
- number of places that know how to emit timeline upserts,
- number of raw JSON marshal/unmarshal passes.

### What gets safer

- fewer globals,
- fewer hidden side effects,
- lower test coupling,
- less risk of divergent broadcast vs persistence behavior.

---

## Cleanup postmortem: how the package got here

This is the important retrospective.

### 1. The package accumulated responsibilities incrementally

The code reads like a package that started as:
- websocket chat forwarding,

then added:
- runtime switching,
- queueing/idempotency,
- Redis streams,
- timeline hydration,
- debug endpoints,
- profile APIs,
- JS reducer extensions,
- explicit dependency constructors,
- compatibility layers for earlier surfaces.

Each addition was locally reasonable.

The problem is that there was never a full redraw of the package boundaries after the package stopped being “just a web chat helper.”

### 2. Compatibility was prioritized over structural reset

That is visible in:
- `ChatService` wrapping `ConversationService`,
- root router/server compatibility constructors,
- duplicated handler paths,
- thin alias surfaces.

This kept callers stable, but it also preserved obsolete internal structure.

### 3. Wire-format convenience became internal architecture

Using raw SEM JSON is convenient at the websocket boundary.

It should never have become the internal data model. Once it did, multiple layers started reparsing the same envelope for different reasons.

That is the single most important architectural mistake in the package.

### 4. Optional features were added inline instead of extracted

Debug, JS reducers, profile schema APIs, and timeline notifications all landed inside the same package rather than behind narrow module seams.

This is why the package feels framework-like.

### 5. The core package owns too much application integration detail

Profile/schema APIs and UI serving are useful, but they are not the same concern as conversation state and stream fanout.

Keeping them together inflated the root package and obscured the real core.

---

## Recommended execution order if doing this for real

If I were implementing this in the repository, I would do the cleanup in this exact order:

1. characterization tests,
2. typed frame introduction,
3. dispatcher extraction,
4. singular timeline write path,
5. runtime compose-once change,
6. conversation state split,
7. service collapse,
8. transport extraction,
9. timeline extraction,
10. debug/profile HTTP extraction,
11. root package façade + compatibility wrappers,
12. deletion pass.

That order minimizes risk because it fixes the internal data path first and only then moves package boundaries.

---

## Final verdict

The package is not over-complex because websockets or chat are inherently complex.
It is over-complex because one package is currently serving as:
- app builder,
- conversation runtime manager,
- stream processor,
- websocket broker,
- SEM translator,
- timeline projection system,
- debug API server,
- profile API server,
- UI asset server,
- process runner.

The cleanup should therefore be a **modularization and data-model correction** effort, not just a few local simplifications.

The highest-leverage technical changes are still:
- typed SEM frames,
- a single dispatcher fanout path,
- collapsing wrapper services,
- removing globals.

But the **full cleanup** is bigger than that: it is a deliberate re-partitioning of the package into conversation, transport, sem, timeline, http, debug, and profile modules, with the root package reduced to a thin compatibility façade.
