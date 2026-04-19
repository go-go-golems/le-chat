---
Title: Pinocchio webchat split analysis and implementation guide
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
    - Path: 2026-03-16--gec-rag/internal/webchat/server_bootstrap.go
      Note: Real production embedding example used to validate the target public API
    - Path: 2026-04-07--llm-chat-api/backend/internal/chat/http.go
      Note: Reference resource-oriented HTTP contract used as a comparison point
    - Path: pinocchio/pkg/webchat/chat_service.go
      Note: Current app-facing prompt submission surface and queueing semantics
    - Path: pinocchio/pkg/webchat/conversation.go
      Note: Core conversation state and lifecycle that motivate the split
    - Path: pinocchio/pkg/webchat/http/api.go
      Note: Current transport adapter showing why the public boundary is still too broad
    - Path: pinocchio/pkg/webchat/router.go
      Note: Current mixed bootstrap
    - Path: pinocchio/pkg/webchat/stream_hub.go
      Note: Current websocket attachment surface that should be hidden behind the new package
ExternalSources: []
Summary: Detailed intern-oriented analysis of the current pinocchio/pkg/webchat subsystem, the way CoinVault embeds it today, lessons from the llm-chat-api scratch implementation, and a phased design for introducing a smaller separate package that makes streaming chat and timeline integration easy to embed.
LastUpdated: 2026-04-07T12:00:00-04:00
WhatFor: Explain the current system, justify the split, and provide a concrete implementation plan for a new reusable package that simplifies application integration.
WhenToUse: Use when planning or implementing the split of pinocchio/pkg/webchat into a smaller app-facing package and when onboarding engineers to the current and target architecture.
---


# Pinocchio webchat split analysis and implementation guide

## Executive Summary

`pinocchio/pkg/webchat` currently behaves like three things at once: a low-level conversation/runtime subsystem, a transport and projection subsystem, and an application/bootstrap package that also mounts UI and debug routes. The package is not confusing because the code is bad in one isolated place. It is confusing because ownership boundaries are blurred across the whole stack.

The clearest next step is not a full rewrite of `pkg/webchat`. The most pragmatic step is to introduce a new separate package, tentatively named `pkg/webchatapp`, with a small app-facing API and a small HTTP adapter. That new package should make the common embedding path easy:

1. build or resolve a runtime,
2. open a conversation,
3. send a message,
4. read a timeline snapshot,
5. attach a live stream,
6. optionally mount a resource-oriented HTTP API.

That recommendation is supported by four concrete inputs:

1. the current `pkg/webchat` code in Pinocchio,
2. the two `review-docs/` design notes plus the `webchatapp` zip spike,
3. the real production embedding patterns in `2026-03-16--gec-rag`,
4. the small event-log-oriented reference implementation in `2026-04-07--llm-chat-api`.

The recommended design is:

- Keep `pkg/webchat` as the lower-level transport/runtime/projection substrate for now.
- Add `pkg/webchatapp` as the stable, small, public integration layer.
- Add `pkg/webchatapp/httpapi` as the resource-oriented `net/http` adapter.
- Move built-in UI and debug HTTP surfaces out of the core package over time.
- Migrate `gec-rag` to the new package first.
- Only then continue the deeper internal cleanup of `pkg/webchat`.

This gives a new intern a tractable target. They do not need to untangle every internal subsystem before shipping a real simplification for application authors.

## Problem Statement And Scope

The user-visible problem is straightforward: Pinocchio should make it easy to drop a streaming chat and event timeline into an application, but the current package asks embedders to understand too many internal concepts.

Today, a production app such as CoinVault has to coordinate:

- `pinwebchat.NewServerFromDeps(...)`,
- `srv.ChatService()`,
- `srv.StreamHub()`,
- `srv.TimelineService()`,
- `webhttp.NewWSHandler(...)`,
- `webhttp.NewTimelineHandler(...)`,
- an application-owned request resolver,
- an application-owned runtime composer,
- a configurable runner,
- an authorization layer around the conversation ID,
- application route mounting on top of `srv.APIHandler()` and `srv.UIHandler()`.

This is visible in `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/server_bootstrap.go:275-399`.

The scope of this document is:

1. explain the current system clearly enough for a new engineer,
2. identify which complexity is fundamental and which complexity is accidental,
3. recommend the smallest structural split that meaningfully simplifies application integration,
4. provide a phased implementation guide with file-level direction.

This document is not proposing that Pinocchio immediately adopt the full `llm-chat-api` event model internally. That reference implementation is useful because its external contract is small and coherent, not because its internals should replace Pinocchio wholesale.

## Terms A New Intern Must Know First

Before reading the code, the intern should separate four concepts that are easy to conflate.

### Conversation

The conversation ID is the browser-visible and application-visible chat identity.

- It is used by websocket attachment and timeline snapshot reads.
- It is the main key carried through HTTP handlers.
- It is the natural unit for authorization in apps such as CoinVault.

Evidence:

- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/http/api.go:128-205`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/stream_hub.go:43-69`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/conversation_authorization.go:26-44`

### Session

The session ID is the inference/session identifier used by Geppetto and turn storage.

- It is distinct from `conv_id`.
- It is tied to LLM session state and turn snapshots.
- It is not the primary user-facing URL identity.

Evidence:

- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/conversation.go:24-58`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/llm_state.go:87-105`

### Run / Inference

A run is one active inference execution inside a conversation.

- A conversation can have many runs over time.
- Queueing, idempotency, and cancellation are run-level concerns.

Evidence:

- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/chat_service.go:98-166`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-04-07--llm-chat-api/backend/internal/chat/service.go:75-176`

### Timeline

The timeline is the durable UI-facing read model.

- It is not the same thing as the turn store.
- It is built from streamed SEM events and user-message projection hooks.
- It is what the frontend rehydrates via `/api/timeline`.

Evidence:

- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/timeline_projector.go:30-80`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/router_timeline_api.go:16-92`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/conversation_service.go:225-253`

## Current System Overview

At a high level, the current Pinocchio stack looks like this:

```text
Application HTTP routes
  -> webchat/http handlers
    -> ChatService / StreamHub / TimelineService
      -> ConvManager + Conversation state
        -> runtime composer + LLM session state
        -> event sink + stream backend
          -> SEM frame translation
            -> websocket fanout
            -> timeline projection
              -> timeline store
```

The package root contains nearly all of these concerns:

- `Conversation` and `ConvManager` lifecycle state in `conversation.go`
- queueing and prompt submission in `chat_service.go`
- websocket attach behavior in `stream_hub.go`
- HTTP route assembly in `router.go`
- process lifecycle in `server.go`
- request transport helpers in `http/api.go`
- timeline projection in `timeline_projector.go`
- debug APIs in `router_debug_routes.go`
- UI asset serving in `router.go`
- global SEM translation in `sem_translator.go`
- optional JavaScript projection runtime in `timeline_js_runtime.go`

### Why The Current Package Feels Bigger Than “A Chat Package”

The package header itself already hints that the public story is awkward. The package documentation says callers should build a `Server`, then create app-owned `/chat` and `/ws` handlers through `webhttp.NewChatHandler` and `webhttp.NewWSHandler`, mount `NewTimelineHandler`, and separately mount `APIHandler` and `UIHandler` (`/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/doc.go:1-12`).

That means the caller has to learn:

- `Server`
- `Router`
- `ChatService`
- `StreamHub`
- `TimelineService`
- `webhttp.NewChatHandler`
- `webhttp.NewWSHandler`
- `webhttp.NewTimelineHandler`

The package is already telling the reader, “this is not one API; this is a kit of partially overlapping entrypoints.”

## Current State Analysis

### 1. `Conversation` Is A God Object

The `Conversation` type stores:

- conversation identity,
- session identity,
- event sink,
- Watermill subscriber,
- websocket pool,
- stream coordinator,
- runtime metadata,
- resolved profile metadata,
- LLM conversation state,
- active request key,
- queue,
- request records,
- activity timestamps,
- debug SEM buffer,
- timeline projector,
- last seen version.

Evidence:

- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/conversation.go:23-58`

This is the clearest sign that ownership boundaries are collapsed. A single struct is simultaneously responsible for:

- runtime identity,
- request scheduling,
- transport lifecycle,
- debug buffering,
- projection state.

For an intern, this makes every change feel high-risk because any `Conversation` mutation might affect queueing, streaming, hydration, or cleanup behavior.

### 2. Runtime Composition Happens In Two Different Lifecycle Phases

The conversation manager composes runtime information during `GetOrCreate(...)` in order to obtain sink, runtime key, and runtime fingerprint (`/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/conversation.go:262-383`).

Later, `ensureLLMState(...)` composes again in order to obtain the engine and seed prompt (`/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/llm_state.go:43-105`).

That split is real accidental complexity:

- the same conceptual “build me a runtime for this conversation” operation is done twice,
- the reader has to understand which fields are authoritative at which moment,
- runtime fingerprint changes have implications for subscriber replacement and LLM state invalidation.

The current design works, but it is harder to reason about than a single app-facing “prepare runtime session” step.

### 3. There Are Three Public Service Surfaces For One Subsystem

Pinocchio currently exposes:

- `ConversationService`
- `ChatService`
- `StreamHub`

Evidence:

- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/conversation_service.go:18-40`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/chat_service.go:17-40`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/stream_hub.go:18-40`

The problem is not merely naming. The problem is that these are not separate bounded domains from the point of view of the embedder. They are slices of the same conversation subsystem.

That is why CoinVault still has to coordinate all three:

- `srv.ChatService()` for posting prompts,
- `srv.StreamHub()` for websocket attach,
- `srv.TimelineService()` for hydration.

Evidence:

- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/server_bootstrap.go:304-320`

### 4. HTTP Responsibilities Leak Across Multiple Layers

`Router` creates services, owns settings, constructs the `http.Server`, mounts UI assets, mounts timeline APIs, optionally mounts debug APIs, and wraps the runtime composer (`/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/router.go:53-141`, `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/router.go:171-229`, `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/router.go:263-352`).

`Server` then re-exposes some of the same surfaces and owns process lifecycle (`/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/server.go:20-53`, `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/server.go:117-166`).

At the same time, `webhttp` contains route-specific handlers for chat, websocket, and timeline (`/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/http/api.go:128-306`), while `router_timeline_api.go` duplicates timeline route behavior inside the root package (`/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/router_timeline_api.go:16-92`).

For an embedder, the answer to “where does HTTP live?” is currently: everywhere.

### 5. Projection And Streaming Are Tightly Coupled To JSON SEM Frames

The translation path is:

1. Geppetto event arrives,
2. `sem_translator.go` translates it to JSON-wrapped SEM frames,
3. those frames are broadcast to websocket clients,
4. `timeline_projector.go` parses the JSON SEM frame again,
5. the projector decodes typed payloads and writes snapshot entities.

Evidence:

- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/sem_translator.go:26-58`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/sem_translator.go:141-183`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/timeline_projector.go:82-119`

This is functional, but it means the internal transport representation is the same JSON envelope used for the browser wire protocol. That increases cognitive load and couples internal processing to serialized format details such as `seq`, `stream_id`, and raw JSON payloads.

### 6. Global Registration Is Still Part Of The Runtime Story

Two examples are especially important:

- the default event translator is global (`/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/sem_translator.go:33-39`)
- default timeline handlers are installed globally from `NewConvManager(...)` (`/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/conversation.go:95-111`)

The JavaScript timeline runtime is also a global-style subsystem in spirit: it loads scripts and reducer registrations into one shared runtime object (`/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/timeline_js_runtime.go:26-49`, `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/timeline_js_runtime.go:99-161`).

This makes isolated embedding harder. A reusable application package should prefer instance-owned registries and instance-owned policy injection.

### 7. There Are Multiple Timeline Write Paths

Timeline state can currently be written by:

- streamed SEM frame projection in `TimelineProjector.ApplySemFrame(...)`,
- direct timeline emission from `ConversationService.startRequestForConversation(...)`,
- user message projection in `LLMLoopRunner.projectUserChatMessageTimeline(...)`,
- timeline upsert websocket fanout hooks in `ConversationService.emitTimelineUpsert(...)` and `Router.emitTimelineUpsert(...)`.

Evidence:

- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/conversation_service.go:225-253`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/conversation_service.go:278-301`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/llm_loop_runner.go:141-147`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/timeline_projector.go:82-225`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/timeline_upsert.go:5-45`

This is maintainable only if the reader already knows the entire system. For a new intern, this is one of the main sources of “where is the real write path?” confusion.

### 8. Debug And UI Concerns Live Too Close To Core Runtime

The debug API directly inspects live `Conversation` internals, including queue depth, socket count, stream state, and buffered SEM frames (`/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/router_debug_routes.go:21-141`).

The UI handler is mounted inside the router and serves embedded static files from `/` and `/static/` (`/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/router.go:263-301`).

These features are useful, but they should be optional adapters, not part of the mental model required to use the core chat system.

## What `gec-rag` Teaches About Real Embedding Requirements

The CoinVault integration is the best proof of what applications actually need today.

### Observed Pattern

CoinVault uses Pinocchio, but it still owns:

- request resolution,
- runtime composition,
- custom chat runner behavior,
- authorization,
- route mounting,
- product-specific profile APIs,
- product-specific UI replacement.

Evidence:

- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/resolver.go:37-228`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/custom_chat_handler.go:15-123`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/server_bootstrap.go:275-399`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/conversation_authorization.go:26-220`

### Interpretation

This is an important design clue. Applications do not want Pinocchio to own all policy. They want Pinocchio to own the repetitive infrastructure while leaving:

- auth,
- profile selection,
- runtime selection,
- tool policy,
- application metadata,
- domain-specific handlers,
- UI decisions

in the application.

That means the new separate package should not be a bigger framework. It should be a smaller and cleaner boundary layer.

## What The `review-docs/` Notes And `webchatapp` Spike Already Got Right

The imported notes in `review-docs/` are directionally correct.

### Good Idea 1: A Small Core App Surface

The public API redesign document argues for one small Go API, one HTTP adapter, and a timeline-based public UI contract. That is the right direction.

Imported sources:

- `sources/local/review-docs pinocchio webchat public API design.md`
- `sources/local/review-docs pinocchio webchat full cleanup plan.md`

### Good Idea 2: A Separate `pkg/webchatapp` Package

The zip spike is especially important because it already demonstrates a workable package boundary:

- `webchatapp.App`
- `RuntimeFactory`
- `OpenConversation`
- `SendMessage`
- `Snapshot`
- `AttachWebSocket`
- `httpapi.API`

Evidence from the zip contents:

- `pkg/webchatapp/app.go`
- `pkg/webchatapp/types.go`
- `pkg/webchatapp/httpapi/api.go`

Key strengths of that spike:

1. it gives the caller one main object instead of multiple partially overlapping services,
2. it makes runtime building app-facing with `RuntimeFactory`,
3. it makes HTTP an adapter rather than the center of the design,
4. it uses resource-oriented routes.

The spike is not automatically the final answer, but it is the strongest near-term starting point.

## What The `llm-chat-api` Scratch App Gets Right

The scratch reference implementation is valuable because it strips the chat problem down to its minimal external contract.

Key properties:

- conversations are resources,
- events are ordered and resumable via sequence numbers,
- snapshot hydration is explicit,
- transports are adapters over a stable event stream,
- reducers define the UI-facing conversation state.

Evidence:

- ordered event log and subscription model in `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-04-07--llm-chat-api/backend/internal/chat/store.go:17-115`
- reducer-owned snapshot materialization in `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-04-07--llm-chat-api/backend/internal/chat/reducer.go:5-199`
- concise route surface in `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-04-07--llm-chat-api/backend/internal/chat/http.go:26-131`
- small event and snapshot vocabulary in `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-04-07--llm-chat-api/backend/internal/chat/types.go:15-76`

The key lesson is not “replace SEM with this exact event schema.” The key lesson is “small public contracts are dramatically easier to embed and explain.”

## Gap Analysis

The current system is strong on capability but weak on embeddability.

### Gaps Between Current State And Desired Embedding Story

1. The caller has to know too many service types.
2. The caller has to know too much about Pinocchio internals to mount HTTP routes.
3. The caller has no single stable app-facing API.
4. Built-in UI and debug surfaces complicate the package root.
5. Application authors still have to build custom wrappers around the supposedly reusable package.
6. The public transport contract is less resource-oriented than the scratch reference and the spike package.

### What We Should Preserve

The split should preserve the things that are actually valuable today:

- runtime composition with Geppetto integration,
- queueing and idempotency semantics,
- timeline projection and snapshot hydration,
- websocket fanout,
- durable timeline and turn stores,
- application-owned auth/profile/tool policy,
- optional debug and UI surfaces.

## Recommended Target Architecture

## Recommendation

Create a new package:

```text
pinocchio/pkg/webchatapp
pinocchio/pkg/webchatapp/httpapi
```

and treat `pkg/webchat` as the lower-level substrate during the migration.

Do not start by renaming or moving all of `pkg/webchat`. That is a larger cleanup project. First create the smaller public package that applications can adopt immediately.

### Why `pkg/webchatapp` Is The Right First Split

It matches the existing spike, it minimizes migration cost, and it lets Pinocchio evolve in two layers:

- `pkg/webchat`: lower-level transport/runtime/projection internals,
- `pkg/webchatapp`: simple application integration surface.

That is easier for a new intern to ship than a deep internal restructure with simultaneous public API replacement.

## Proposed Package Layout

```text
pkg/webchat/
  conversation.go
  chat_service.go
  stream_hub.go
  timeline_projector.go
  sem_translator.go
  ...

pkg/webchatapp/
  doc.go
  types.go
  app.go
  runtime_adapter.go

pkg/webchatapp/httpapi/
  doc.go
  api.go
```

Longer term, optional adapters should move out further:

```text
pkg/webchatdebug/
pkg/webchatui/
```

but that should be phase 3 or phase 4 work, not phase 1.

## Proposed Public Go API

The public Go API should look like the spike, with minor tightening.

```go
package webchatapp

type App struct {
    // unexported
}

type RuntimeFactory interface {
    BuildRuntime(ctx context.Context, req RuntimeRequest) (RuntimeSession, error)
}

type RuntimeRequest struct {
    ConversationID string
    SessionKey     string
    Actor          Actor
    Metadata       map[string]any
    Trigger        RuntimeTrigger
    MessageText    string
}

type RuntimeSession struct {
    Key              string
    Fingerprint      string
    Engine           engine.Engine
    EventSink        events.EventSink
    SeedSystemPrompt string
    Tools            map[string]ToolRegistrar
    Metadata         map[string]any
}

func New(cfg Config) (*App, error)
func (a *App) Close() error
func (a *App) OpenConversation(ctx context.Context, in OpenConversationInput) (ConversationRef, error)
func (a *App) SendMessage(ctx context.Context, in SendMessageInput) (SendMessageResult, error)
func (a *App) Snapshot(ctx context.Context, conversationID string, opts SnapshotOptions) (*timelinepb.TimelineSnapshotV2, error)
func (a *App) AttachWebSocket(ctx context.Context, in AttachWebSocketInput) error
func (a *App) ListConversations(ctx context.Context, opts ListConversationsOptions) ([]ConversationRef, error)
```

### Design Notes On This API

1. `App` is the only main entrypoint an embedder must learn.
2. `RuntimeFactory` is application-owned and stable.
3. `Actor` and `Metadata` give applications a home for auth and product context without forcing `webchatapp` to understand those policies.
4. `SessionKey` is app-facing and intentionally simple. Applications can map it to profile registries, runtime presets, or custom composition rules.
5. `Snapshot` and `AttachWebSocket` make the timeline contract explicit instead of burying it behind `TimelineService` and `StreamHub`.

## Proposed HTTP API

The separate HTTP adapter should use a resource-oriented surface. The `llm-chat-api` and the spike both point in this direction.

Recommended routes:

```text
POST /api/chat/conversations
GET  /api/chat/conversations
GET  /api/chat/conversations/{id}
POST /api/chat/conversations/{id}/messages
GET  /api/chat/conversations/{id}/timeline
GET  /api/chat/conversations/{id}/stream
```

This is better than forcing applications to think in terms of:

- `/chat`
- `/ws`
- `/api/timeline`

because resource-oriented paths naturally group:

- conversation creation,
- conversation lookup,
- message submission,
- hydration,
- live updates.

### Suggested Request Resolver Contract

The resolver should resolve app policy, not decode business payloads.

```go
type Action string

const (
    ActionCreateConversation Action = "create_conversation"
    ActionListConversations   Action = "list_conversations"
    ActionGetConversation     Action = "get_conversation"
    ActionSendMessage         Action = "send_message"
    ActionTimeline            Action = "timeline"
    ActionStream              Action = "stream"
)

type RequestContext struct {
    SessionKey string
    Actor      Actor
    Metadata   map[string]any
}

type RequestResolver interface {
    Resolve(req *http.Request, action Action) (RequestContext, error)
}
```

This is a better split than the current `ConversationRequestResolver`, which returns resolved prompt/runtime/body information and therefore blends transport parsing with policy resolution (`/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/http/api.go:34-85`).

## Proposed Internal Wiring

The key principle is that `webchatapp` should adapt current `pkg/webchat`, not reimplement it from scratch in phase 1.

### Internal Layering

```text
Application
  -> webchatapp.App
    -> runtimeBuilderAdapter
      -> pkg/webchat ConvManager + ConversationService + TimelineService
        -> pkg/webchat transport/projection internals
```

### Suggested Message Flow

```text
POST /api/chat/conversations/{id}/messages
  -> httpapi parses message body
  -> RequestResolver resolves Actor + SessionKey + Metadata
  -> App prepares RuntimeSession through RuntimeFactory
  -> App ensures conversation via pkg/webchat
  -> App submits prompt through pkg/webchat conversation service
  -> pkg/webchat emits SEM frames and persists timeline writes
  -> client hydrates from /timeline and tails /stream
```

### Pseudocode: `SendMessage`

```go
func (a *App) SendMessage(ctx context.Context, in SendMessageInput) (SendMessageResult, error) {
    if strings.TrimSpace(in.Text) == "" {
        return error("text is empty")
    }

    convID := normalizeConversationID(in.ConversationID, in.CreateIfMissing)

    prepared := a.prepareRuntime(ctx, RuntimeRequest{
        ConversationID: convID,
        SessionKey:     in.SessionKey,
        Actor:          in.Actor,
        Metadata:       mergeClientMessageID(in.Metadata, in.ClientMessageID),
        Trigger:        RuntimeTriggerSendMessage,
        MessageText:    in.Text,
    })

    handle := a.ensureConversation(ctx, prepared)
    result := a.startPrompt(ctx, handle, in.Text, in.IdempotencyKey)

    return normalizeResult(handle, prepared, result), nil
}
```

### Pseudocode: `AttachWebSocket`

```go
func (a *App) AttachWebSocket(ctx context.Context, in AttachWebSocketInput) error {
    prepared := a.prepareRuntime(ctx, RuntimeRequest{
        ConversationID: in.ConversationID,
        SessionKey:     in.SessionKey,
        Actor:          in.Actor,
        Metadata:       in.Metadata,
        Trigger:        RuntimeTriggerAttachStream,
    })

    handle := a.ensureConversation(ctx, prepared)
    return a.conversationService.AttachWebSocket(ctx, handle.ConvID, in.Conn, root.WebSocketAttachOptions{
        SendHello:      in.SendHello,
        HandlePingPong: in.HandlePingPong,
    })
}
```

## Recommended Separation Of Concerns

The intern should keep these ownership rules explicit.

### `pkg/webchatapp` Should Own

- stable app-facing types,
- stable runtime factory contract,
- stable actor/session/metadata contract,
- stable conversation/message/snapshot/stream methods,
- stable resource-oriented HTTP adapter.

### `pkg/webchat` Should Continue To Own Initially

- low-level conversation manager,
- queueing/idempotency implementation,
- LLM loop runner,
- stream backend and stream coordinator,
- SEM translation,
- timeline projection and stores.

### Application Repositories Should Continue To Own

- request auth and authorization,
- profile selection,
- runtime composition policy,
- tool policy,
- product-specific metadata,
- domain-specific projection extensions,
- actual UI.

This is the key architectural point. The new package should not swallow application policy. It should reduce infrastructure ceremony.

## Design Decisions

### Decision 1: Introduce A New Package Instead Of Renaming `pkg/webchat`

Rationale:

- lowest migration risk,
- uses the spike directly,
- lets existing imports keep working,
- gives applications immediate value,
- avoids an all-at-once internal reorganization.

### Decision 2: Use A Resource-Oriented HTTP Surface

Rationale:

- easier to embed in multiple applications,
- easier to reason about from the frontend,
- closer to the successful scratch reference,
- allows future SSE addition without distorting semantics.

### Decision 3: Keep Timeline Snapshot + Live Stream As The Canonical UI Contract

Rationale:

- this is already the useful contract in Pinocchio,
- it is the least app-specific part of the system,
- it aligns with rehydration and reconnect flows,
- it allows the UI layer to remain separate.

### Decision 4: Do Not Rebuild The Internals Around A New Event Model In Phase 1

Rationale:

- too much simultaneous change,
- Pinocchio already has durable timeline and turn stores,
- current behavior is valuable even if the boundaries are messy,
- the immediate need is to simplify embedding, not to redesign every internal data path.

### Decision 5: Move Debug/UI Outward Later

Rationale:

- the new package already reduces pain without tackling those features,
- production apps such as CoinVault already replace large parts of the default routing story,
- deferring this keeps the first implementation small and teachable.

## Alternatives Considered

### Alternative 1: Deeply Refactor `pkg/webchat` First

Rejected for now.

This would likely produce the cleanest eventual core, but it has the worst delivery profile for an intern:

- too many simultaneous moving parts,
- high regression risk,
- difficult to verify incrementally,
- delays the moment when apps actually get a simpler package.

### Alternative 2: Keep The Current Package And Just Improve Documentation

Rejected.

Documentation helps, but it does not change the fact that application authors still have to compose too many surfaces. The CoinVault embedding code proves that.

### Alternative 3: Replace Pinocchio With The `llm-chat-api` Design

Rejected.

The scratch app is useful as a reference, but it deliberately omits the depth that Pinocchio already supports:

- Geppetto runtime composition,
- richer SEM semantics,
- turn persistence,
- existing production integration points.

The right move is to borrow its public-contract simplicity, not replace Pinocchio with it.

## Implementation Plan

The plan below is intentionally phased so a new intern can execute it without losing the thread.

### Phase 0: Freeze The Current Behavior With Tests

Goal: make refactoring safe before public API changes.

Focus files:

- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/chat_service_test.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/conversation_service_test.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/stream_hub_test.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/router_handlers_test.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/router_deps_test.go`

Work:

1. identify the current happy-path integration behaviors,
2. add any missing contract tests before the new package lands,
3. explicitly cover conversation creation, prompt submission, queueing/idempotency, timeline snapshot, and websocket attach.

### Phase 1: Add `pkg/webchatapp` And Make It Wrap Existing Internals

Goal: ship the separate package without changing app behavior.

Create:

- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchatapp/doc.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchatapp/types.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchatapp/app.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchatapp/runtime_adapter.go`

Primary approach:

1. lift the spike from `review-docs/webchatapp_standalone_changes.zip`,
2. align naming and contracts with current Pinocchio conventions,
3. make the package compile against the current `pkg/webchat`,
4. keep exported API small,
5. keep the package instance-owned and avoid new global registries.

Definition of done:

- a caller can create an `App`,
- open a conversation,
- send a message,
- read timeline snapshots,
- attach a websocket,
- close everything cleanly.

### Phase 2: Add `pkg/webchatapp/httpapi`

Goal: make HTTP embedding simple and predictable.

Create:

- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchatapp/httpapi/doc.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchatapp/httpapi/api.go`

Primary approach:

1. start from the spike adapter in the zip,
2. preserve the small `RequestResolver` policy seam,
3. keep message-body parsing inside the adapter,
4. support route mounting under a configurable base path.

Definition of done:

- `httpapi.New(app, opts)` exists,
- `Mount(mux)` works,
- the adapter exposes clear route definitions,
- there are focused handler tests for create/list/get/send/timeline/stream.

### Phase 3: Migrate `gec-rag` To The New Package

Goal: validate the package on a real production embedding case.

Focus files:

- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/server_bootstrap.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/custom_chat_handler.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/resolver.go`

Migration target:

- CoinVault should stop depending on `srv.ChatService()`, `srv.StreamHub()`, and `srv.TimelineService()` separately.
- Instead it should depend on one `webchatapp.App` plus application-owned auth/policy wrappers.

Definition of done:

- CoinVault startup still works,
- `/chat`, `/ws`, and `/api/timeline` continue to work or are replaced by the new resource paths,
- authorization still wraps conversation access correctly.

### Phase 4: Move Optional Adapters Out Of `pkg/webchat`

Goal: reduce the conceptual footprint of the old package root.

Candidates to move:

- debug APIs from `router_debug_routes.go`,
- built-in UI asset serving from `router.go`,
- compatibility bootstrap wrappers in `server.go` and `router.go`.

This is where the old package can begin shrinking into a cleaner lower-level substrate.

### Phase 5: Decide Whether To Further Split Internal Subsystems

Only after the new package is in production should the team decide whether to separate internals more aggressively, for example:

```text
pkg/webchatcore/
pkg/webchatstream/
pkg/webchattimeline/
```

This is optional. The important thing is to first land the smaller public story.

## Concrete File-Level Guidance For The Intern

If the intern is implementing phase 1 and phase 2, they should work in this order.

1. Read `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/conversation.go` and `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/conversation_service.go` first.
2. Read the `webchatapp` spike from the imported zip and compare it with those files.
3. Create the new `pkg/webchatapp/types.go` before `app.go`.
4. Implement the runtime adapter before the HTTP adapter.
5. Add tests for `OpenConversation`, `SendMessage`, and `Snapshot` before wiring HTTP.
6. Add HTTP tests only after the core `App` tests pass.
7. Migrate `gec-rag` only after the new package is stable in Pinocchio.

### Suggested Initial File Creation Order

```text
pinocchio/pkg/webchatapp/types.go
pinocchio/pkg/webchatapp/app.go
pinocchio/pkg/webchatapp/runtime_adapter.go
pinocchio/pkg/webchatapp/app_test.go
pinocchio/pkg/webchatapp/httpapi/api.go
pinocchio/pkg/webchatapp/httpapi/api_test.go
```

## Testing And Validation Strategy

The testing strategy should prove that the new package simplifies the public story without changing runtime behavior.

### Unit Tests

- `webchatapp.App.OpenConversation`
- `webchatapp.App.SendMessage`
- `webchatapp.App.Snapshot`
- `webchatapp.App.AttachWebSocket`
- `httpapi` route parsing and resolver behavior

### Contract Tests

Reuse the current `pkg/webchat` behaviors as contracts:

- idempotency returns duplicate/completed status consistently,
- queueing preserves one active request semantics,
- timeline snapshot after message submission still contains user and assistant message entities,
- websocket attach still emits the expected hello and live stream behavior.

### Integration Tests

Use a small harness that:

1. creates an app with in-memory stores,
2. opens a conversation,
3. submits a message,
4. reads the timeline snapshot,
5. attaches a websocket client,
6. verifies that streaming continues after hydration.

### Migration Validation In `gec-rag`

After migration, verify:

- startup still succeeds,
- request resolver still maps app profiles correctly,
- conversation authorization still applies,
- `/healthz` still reports chat routes,
- frontend still rehydrates and receives live updates.

## Risks, Tradeoffs, And Open Questions

### Risks

1. The new package may become a second large framework if it absorbs too much app policy.
2. If the package exposes too many aliases of `pkg/webchat` internals, it will not actually simplify anything.
3. If CoinVault migration is delayed too long, the new package may drift away from the real production use case.

### Tradeoffs

1. A wrapper-first approach is less pure than a full internal redesign, but it is much safer.
2. Keeping websocket as the first live-stream transport is pragmatic because it matches current Pinocchio behavior, but SSE may still be worth adding later.
3. Preserving current internals initially means some accidental complexity remains below the new package boundary.

### Open Questions

1. Should `webchatapp/httpapi` ship websocket-only live streaming first, or should it also add SSE from day one?
2. Should the new package own conversation listing from phase 1, or can that wait until the route surface is otherwise stable?
3. Should timeline projection extensions stay in `pkg/webchat` for the entire first migration, or should `webchatapp` expose explicit registration hooks immediately?
4. Should the built-in debug routes move to a dedicated package as part of the same change, or later?

## Final Recommendation

The right move is:

1. create `pkg/webchatapp`,
2. adapt the existing `pkg/webchat` internals behind it,
3. add a resource-oriented HTTP adapter,
4. migrate `gec-rag`,
5. then continue shrinking `pkg/webchat`.

That gives Pinocchio a small, teachable, and useful public integration story without requiring a risky deep rewrite up front.

## References

### Current Pinocchio Code

- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/doc.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/types.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/router.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/server.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/conversation.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/conversation_service.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/chat_service.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/stream_hub.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/http/api.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/router_debug_routes.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/sem_translator.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/timeline_projector.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/pinocchio/pkg/webchat/timeline_js_runtime.go`

### Imported Review Material

- `/home/manuel/workspaces/2026-04-07/extract-webchat/review-docs/pinocchio_webchat_public_api_design.md`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/review-docs/pinocchio_webchat_full_cleanup_plan.md`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/review-docs/webchatapp_standalone_changes.zip`

### Production Embedding Example

- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/server_bootstrap.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/server.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/custom_chat_handler.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/resolver.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/internal/webchat/conversation_authorization.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/ttmp/2026/03/16/COINVAULT-004--coinvault-pinocchio-webchat-runtime-integration/design-doc/01-coinvault-webchat-integration-implementation-guide.md`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-03-16--gec-rag/ttmp/2026/03/16/COINVAULT-014--backend-code-review-and-cleanup-analysis/design-doc/03-backend-architecture-guide-and-design-for-chat-applications.md`

### Scratch Reference Implementation

- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-04-07--llm-chat-api/README.md`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-04-07--llm-chat-api/backend/internal/chat/types.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-04-07--llm-chat-api/backend/internal/chat/store.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-04-07--llm-chat-api/backend/internal/chat/reducer.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-04-07--llm-chat-api/backend/internal/chat/service.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-04-07--llm-chat-api/backend/internal/chat/http.go`
- `/home/manuel/workspaces/2026-04-07/extract-webchat/2026-04-07--llm-chat-api/ttmp/2026/04/07/llm-chat-api--llm-chat-api-reference-implementation-design-architecture-documentation/design-doc/01-llm-chat-api-reference-implementation-comprehensive-design-analysis.md`
