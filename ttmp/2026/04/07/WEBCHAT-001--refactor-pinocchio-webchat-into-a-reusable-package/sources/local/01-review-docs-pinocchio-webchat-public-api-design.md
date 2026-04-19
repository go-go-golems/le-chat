---
Title: Review Docs Pinocchio Webchat Public API Design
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
Summary: Imported review note proposing a smaller Go and React public API for Pinocchio webchat.
LastUpdated: 2026-04-07T12:12:00-04:00
WhatFor: Preserve the prior public API proposal inside the ticket workspace.
WhenToUse: Use when comparing the current recommendation against earlier cleanup thinking.
---

# Pinocchio webchat public API redesign

## Goal

Design two intentionally small public APIs:

1. A Go API for embedding chat into an existing HTTP backend.
2. A React API for embedding the same chat functionality into an existing app.

This proposal assumes the full cleanup direction from the earlier refactor plan:

- `pkg/webchat` becomes the core conversation service.
- `pkg/webchat/httpapi` becomes the net/http adapter.
- the built-in UI is optional and separate.
- the canonical public UI contract is **timeline snapshot + timeline upsert stream**, not raw SEM internals.

---

## What is wrong with the current public surface

### Backend

Today the public entrypoints are spread across too many concepts:

- `Server`
- `Router`
- `ChatService`
- `ConversationService`
- `StreamHub`
- `webhttp.NewChatHandler`
- `webhttp.NewWSHandler`
- `webhttp.NewTimelineHandler`
- custom `ConversationRequestResolver`

That forces embedders to understand internal layering that should be private.

The current HTTP resolver also does too much. It parses transport payload, conversation identity, runtime/profile policy, and idempotency. That mixes concerns.

### React

The current frontend contract is app-specific instead of library-shaped:

- global singleton `wsManager`
- Redux-specific state layout
- URL ownership inside widget code
- browser-side SEM registration/projection as required plumbing
- custom renderer/feature registration mixed with transport lifecycle

That is workable for the standalone app, but awkward for embedding into an existing React app.

---

## Design principles

1. **One core service, one HTTP adapter, one React client.**
2. **Public UI contract is timeline-based.** Raw SEM stays available for advanced extensions, but default consumers should not need it.
3. **Conversation identity is explicit.** A client can either create a conversation first or provide one.
4. **HTTP handlers own HTTP parsing.** Policy resolvers should resolve auth/profile/context, not decode prompt bodies.
5. **React integration is headless-first.** Hooks and provider first; optional prebuilt components second.
6. **State ownership is controlled.** Existing apps should be able to own URL params, auth, routing, and theming.
7. **Extensions are explicit.** Custom entity kinds and custom stream events have clear registration points.

---

# Part 1: Go public API for existing HTTP backends

## Package layout

```text
pkg/webchat
  app.go                // core service
  types.go              // public model types
  extensions.go         // custom timeline kinds / custom stream events

pkg/webchat/httpapi
  api.go                // HTTP adapter
  routes.go             // route descriptors
  middleware.go         // optional helpers

pkg/webchat/ui          // optional built-in UI mounting only
```

The root package should expose the chat system as an application service. The HTTP package should adapt that service to `net/http`.

---

## Core service API

```go
package webchat

import "context"

type App struct {
    // unexported
}

type Config struct {
    RuntimeFactory RuntimeFactory

    StreamBackend  StreamBackend     // optional, default in-memory
    TimelineStore  TimelineStore     // optional, default in-memory
    TurnStore      TurnStore         // optional

    Tools          map[string]ToolRegistrar
    EventDecorator EventDecorator    // optional

    IdleTimeout    time.Duration
    EvictionEvery  time.Duration
    EvictAfter     time.Duration

    Extensions     []Extension       // optional
}

func New(cfg Config) (*App, error)
func (a *App) Close() error
```

### Runtime factory

The public API should not expose `ResolvedInferenceSettings`, `ResolvedRuntime`, or runtime fingerprints. Those are internal implementation details.

Instead:

```go
type RuntimeFactory interface {
    BuildRuntime(ctx context.Context, req RuntimeRequest) (RuntimeSession, error)
}

type RuntimeRequest struct {
    ConversationID string
    SessionKey     string            // profile slug, runtime key, or app-defined logical key
    Actor          Actor             // optional caller/user info
    Metadata       map[string]any    // app-defined request metadata
}

type RuntimeSession struct {
    Key              string
    Fingerprint      string
    Engine           engine.Engine
    EventSink        events.EventSink
    SeedSystemPrompt string
    Tools            []string
    Metadata         map[string]any
}
```

This keeps the runtime contract stable while allowing profile-backed apps to map `SessionKey` to full internal runtime composition.

---

## Core conversation methods

```go
type ConversationRef struct {
    ID                 string
    SessionID          string
    SessionKey         string
    RuntimeFingerprint string
    Metadata           map[string]any
}

type OpenConversationInput struct {
    ConversationID string          // optional; generated if empty
    SessionKey     string          // optional; defaults to "default"
    Actor          Actor           // optional
    Metadata       map[string]any  // optional
}

func (a *App) OpenConversation(ctx context.Context, in OpenConversationInput) (ConversationRef, error)


type SendMessageInput struct {
    ConversationID string          // required unless CreateIfMissing=true
    CreateIfMissing bool

    SessionKey     string          // used when creating or rebinding
    Actor          Actor           // optional
    Metadata       map[string]any  // optional

    Text           string
    IdempotencyKey string          // optional; generated if empty
    ClientMessageID string         // optional
}

type SendMessageStatus string

const (
    SendStarted   SendMessageStatus = "started"
    SendQueued    SendMessageStatus = "queued"
    SendDuplicate SendMessageStatus = "duplicate"
)

type SendMessageResult struct {
    Conversation   ConversationRef
    Status         SendMessageStatus
    RunID          string
    TurnID         string
    QueueDepth     int
    IdempotencyKey string
}

func (a *App) SendMessage(ctx context.Context, in SendMessageInput) (SendMessageResult, error)
func (a *App) Snapshot(ctx context.Context, conversationID string, opts SnapshotOptions) (*TimelineSnapshot, error)
func (a *App) AttachWebSocket(ctx context.Context, conversationID string, conn *websocket.Conn, opts StreamOptions) error
func (a *App) GetConversation(ctx context.Context, conversationID string) (ConversationRef, bool, error)
func (a *App) ListConversations(ctx context.Context, opts ListConversationsOptions) ([]ConversationRef, error)
```

### Why this is better

- `OpenConversation` and `SendMessage` are the only main entrypoints most backends need.
- `SessionKey` is intentionally app-facing and simple.
- creation, message sending, timeline reads, and WebSocket attach live on one object.
- `ChatService`, `ConversationService`, and `StreamHub` disappear from the public surface.

---

## HTTP adapter API

The HTTP adapter should be small and route-oriented.

```go
package httpapi

import (
    "net/http"
    "github.com/go-go-golems/pinocchio/pkg/webchat"
)

type API struct {
    // unexported
}

type Options struct {
    BasePath string                  // default "/api/chat"
    Resolver RequestResolver         // required for auth/session policy
    Upgrader websocket.Upgrader      // optional

    ExposeProfiles bool
    Profiles       ProfileProvider   // optional

    ExposeDebug    bool              // optional module
    Debug          DebugProvider     // optional module
}

func New(app *webchat.App, opts Options) (*API, error)
func (api *API) Mount(mux RouteRegistrar)
func (api *API) Routes() []Route

func (api *API) CreateConversationHandler() http.Handler
func (api *API) SendMessageHandler() http.Handler
func (api *API) StreamHandler() http.Handler
func (api *API) TimelineHandler() http.Handler
func (api *API) ConversationHandler() http.Handler
```

### Route registrar

```go
type RouteRegistrar interface {
    Handle(pattern string, handler http.Handler)
}

type Route struct {
    Method  string
    Pattern string
    Handler http.Handler
}
```

This keeps the package router-agnostic. `Routes()` supports chi/gin adapters. `Mount()` supports `http.ServeMux`.

---

## Request resolver API

The resolver should resolve only app policy and session context.

It should **not** parse message bodies.

```go
type RequestResolver interface {
    Resolve(req *http.Request, action Action) (RequestContext, error)
}

type Action string

const (
    ActionCreateConversation Action = "create_conversation"
    ActionSendMessage        Action = "send_message"
    ActionStream            Action = "stream"
    ActionReadTimeline      Action = "read_timeline"
)

type RequestContext struct {
    Actor      webchat.Actor
    SessionKey string
    Metadata   map[string]any
}

type RequestError struct {
    Status  int
    Code    string
    Message string
    Err     error
}
```

This lets the application do auth, tenancy, profile selection, or feature gating without baking transport parsing into the policy layer.

---

## Recommended HTTP routes

Use a stable resource model.

```text
POST   /api/chat/conversations
GET    /api/chat/conversations/{conversationID}
POST   /api/chat/conversations/{conversationID}/messages
GET    /api/chat/conversations/{conversationID}/timeline
GET    /api/chat/conversations/{conversationID}/stream      (websocket)

GET    /api/chat/profiles                                  (optional)
GET    /api/chat/profiles/current                          (optional)
PUT    /api/chat/profiles/current                          (optional)
```

### Why this route shape is better than `/chat`, `/ws`, `/api/timeline`

- one base path
- explicit conversation resource ownership
- no `conv_id` query-string dependency for standard flows
- easier reverse-proxying and auth middleware
- easier for client libraries to derive URLs
- easier to document

Keep legacy endpoints as compatibility adapters only.

---

## HTTP JSON contract

### Create conversation

Request:

```json
{
  "conversation_id": "optional-client-chosen-id",
  "session_key": "default",
  "metadata": {
    "page": "support-dashboard"
  }
}
```

Response:

```json
{
  "conversation": {
    "id": "conv_123",
    "session_id": "sess_123",
    "session_key": "default",
    "runtime_fingerprint": "rt_abc"
  },
  "links": {
    "messages": "/api/chat/conversations/conv_123/messages",
    "stream": "/api/chat/conversations/conv_123/stream",
    "timeline": "/api/chat/conversations/conv_123/timeline"
  }
}
```

### Send message

Request:

```json
{
  "text": "How much did we spend on AWS last month?",
  "idempotency_key": "optional-idem-key",
  "client_message_id": "msg_client_1",
  "metadata": {
    "source": "billing-tab"
  }
}
```

Response:

```json
{
  "conversation": {
    "id": "conv_123",
    "session_id": "sess_123",
    "session_key": "default"
  },
  "status": "started",
  "run_id": "run_456",
  "turn_id": "turn_789",
  "queue_depth": 0,
  "idempotency_key": "idem_456"
}
```

### Timeline snapshot

Response:

```json
{
  "conversation_id": "conv_123",
  "version": 42,
  "entities": [
    {
      "id": "msg_1",
      "kind": "message",
      "created_at": 1711970000000,
      "updated_at": 1711970001000,
      "props": {
        "role": "assistant",
        "content": "The AWS spend was ...",
        "streaming": false
      }
    }
  ]
}
```

---

## WebSocket contract

For the public UI API, the WebSocket should default to a typed **chat stream event** contract.

```go
type StreamEvent struct {
    Type           string         `json:"type"`
    ConversationID string         `json:"conversation_id"`
    Version        uint64         `json:"version,omitempty"`
    EventID        string         `json:"event_id,omitempty"`
    Data           map[string]any `json:"data,omitempty"`
}
```

Recommended public events:

```text
hello
conversation.status
message.accepted
message.queued
timeline.upsert
error
pong
```

For advanced consumers, allow:

```text
GET /api/chat/conversations/{id}/stream?mode=sem
```

But the default should be timeline-oriented. The React package should not need to know about `llm.delta`, `tool.start`, or protobuf decoding just to render a normal chat transcript.

---

## Example backend integration

### net/http with existing mux

```go
runtimeFactory := myapp.NewChatRuntimeFactory(...)

chatApp, err := webchat.New(webchat.Config{
    RuntimeFactory: runtimeFactory,
    StreamBackend:  redisOrInMemory,
    TimelineStore:  timelineStore,
    TurnStore:      turnStore,
    Tools: map[string]webchat.ToolRegistrar{
        "calculator": registerCalculator,
    },
})
if err != nil {
    return err
}

api, err := httpapi.New(chatApp, httpapi.Options{
    BasePath: "/api/chat",
    Resolver: myapp.ChatRequestResolver(),
    Upgrader: websocket.Upgrader{CheckOrigin: allowOrigin},
    ExposeProfiles: true,
    Profiles: myapp.ProfileProvider(),
})
if err != nil {
    return err
}

mux := http.NewServeMux()
api.Mount(mux)
mux.Handle("/", existingAppHandler)
```

### Mount only selected handlers

```go
mux.Handle("POST /api/chat/conversations", api.CreateConversationHandler())
mux.Handle("POST /api/chat/conversations/", api.SendMessageHandler())
mux.Handle("GET /api/chat/conversations/", api.StreamHandler())
```

This matters because many existing backends already have auth, tracing, tenancy middleware, and route grouping.

---

## Optional built-in UI API

The built-in UI should be a separate module.

```go
package ui

type Options struct {
    BasePath string              // default "/chat"
    APIBasePath string           // default "/api/chat"
    Assets fs.FS                 // optional override
    RuntimeConfig map[string]any // serialized into bootstrap config
}

func Mount(mux RouteRegistrar, opts Options)
```

That prevents the core backend integration API from being polluted with static file concerns.

---

# Part 2: React public API for existing React apps

## Package layout

```text
web/packages/chat-core
  transport.ts
  store.ts
  protocol.ts
  extensions.ts

web/packages/chat-react
  provider.tsx
  hooks.ts
  components/   // optional small primitives

web/packages/chat-ui   // optional fully styled widgets
```

### Why split this way

- `chat-core` can be used outside React.
- `chat-react` is headless and composable.
- `chat-ui` is optional and themeable.

---

## Core JS client

```ts
export type ChatClientOptions = {
  baseUrl: string;                     // e.g. "/api/chat"
  fetch?: typeof window.fetch;
  WebSocketImpl?: typeof WebSocket;
  headers?: Record<string, string> | (() => Record<string, string> | Promise<Record<string, string>>);
};

export type ConversationInfo = {
  id: string;
  sessionId: string;
  sessionKey: string;
  runtimeFingerprint?: string;
};

export type CreateConversationInput = {
  conversationId?: string;
  sessionKey?: string;
  metadata?: Record<string, unknown>;
};

export type SendMessageInput = {
  conversationId: string;
  text: string;
  idempotencyKey?: string;
  clientMessageId?: string;
  metadata?: Record<string, unknown>;
};

export type TimelineEntity = {
  id: string;
  kind: string;
  createdAt: number;
  updatedAt?: number;
  props: Record<string, unknown>;
};

export type TimelineSnapshot = {
  conversationId: string;
  version: number;
  entities: TimelineEntity[];
};

export type ChatStreamEvent =
  | { type: 'hello'; conversation: ConversationInfo }
  | { type: 'conversation.status'; status: 'idle' | 'running' | 'queued' | 'error'; queueDepth?: number }
  | { type: 'message.accepted'; idempotencyKey: string; runId?: string; turnId?: string }
  | { type: 'message.queued'; idempotencyKey: string; queueDepth: number }
  | { type: 'timeline.upsert'; version: number; entity: TimelineEntity }
  | { type: 'error'; code: string; message: string };

export interface ChatClient {
  createConversation(input?: CreateConversationInput): Promise<ConversationInfo>;
  getConversation(id: string): Promise<ConversationInfo>;
  sendMessage(input: SendMessageInput): Promise<SendMessageResult>;
  getTimeline(conversationId: string, opts?: { sinceVersion?: number; limit?: number }): Promise<TimelineSnapshot>;
  connect(conversationId: string, opts?: { signal?: AbortSignal }): ChatConnection;
}

export interface ChatConnection {
  subscribe(listener: (event: ChatStreamEvent) => void): () => void;
  close(): void;
  getState(): 'connecting' | 'connected' | 'reconnecting' | 'closed';
}

export function createChatClient(opts: ChatClientOptions): ChatClient
```

### Why this is better than the current frontend entrypoint

- no global singleton
- no Redux dependency
- no protobuf dependency for ordinary consumers
- no manual URL/path building in app code
- no need to manage raw SEM buffering in every app

---

## Headless React API

```tsx
export type ChatProviderProps = {
  client: ChatClient;

  conversationId?: string;
  onConversationIdChange?: (id: string | undefined) => void;

  sessionKey?: string;
  autoCreate?: boolean | 'on-send';
  autoConnect?: boolean;
  hydrate?: boolean;

  extensions?: ChatExtension[];
  children: React.ReactNode;
};

export function ChatProvider(props: ChatProviderProps): JSX.Element;
```

### Main hooks

```ts
export type UseChatResult = {
  conversation?: ConversationInfo;
  conversationId?: string;

  status: 'idle' | 'creating' | 'sending' | 'streaming' | 'error';
  connection: 'disconnected' | 'connecting' | 'connected' | 'reconnecting';

  items: TimelineEntity[];
  messages: ChatMessage[];

  error?: ChatError;

  createConversation(input?: { conversationId?: string; sessionKey?: string }): Promise<ConversationInfo>;
  connect(): Promise<void>;
  disconnect(): void;
  sendMessage(text: string, opts?: SendMessageOptions): Promise<SendMessageResult>;
  reset(): void;
};

export function useChat(): UseChatResult;
export function useTimeline(): TimelineEntity[];
export function useMessages(): ChatMessage[];
export function useConnectionState(): ConnectionState;
export function useConversation(): ConversationInfo | undefined;
```

### Message type

```ts
export type ChatMessage = {
  id: string;
  role: 'user' | 'assistant' | 'system' | 'thinking';
  content?: string;
  streaming?: boolean;
  createdAt: number;
  updatedAt?: number;
  raw: TimelineEntity;
};
```

This gives existing apps a stable high-level hook without forcing them to manually filter timeline entities.

---

## Controlled conversation ownership

This is critical.

The provider should support both controlled and uncontrolled conversation IDs.

### Controlled

```tsx
function SupportPage() {
  const [conversationId, setConversationId] = useQueryState('c');

  return (
    <ChatProvider
      client={chatClient}
      conversationId={conversationId ?? undefined}
      onConversationIdChange={(id) => setConversationId(id ?? null)}
      sessionKey="support"
      autoCreate="on-send"
    >
      <SupportChatPanel />
    </ChatProvider>
  );
}
```

### Uncontrolled

```tsx
<ChatProvider client={chatClient} sessionKey="default" autoCreate>
  <ChatScreen />
</ChatProvider>
```

This is much better than burying URL management inside a singleton widget.

---

## Optional prebuilt components

Provide a small component layer, but keep it optional.

```tsx
export function ChatTimeline(props: {
  renderers?: Partial<Record<string, React.ComponentType<{ entity: TimelineEntity }>>>;
}): JSX.Element;

export function ChatComposer(props: {
  placeholder?: string;
  disabled?: boolean;
  onSubmit?: (text: string) => void;
}): JSX.Element;

export function ChatStatusBadge(): JSX.Element;
export function ConversationBoundary(props: { children: React.ReactNode }): JSX.Element;
```

Existing apps can compose their own UI while reusing the transport and store.

---

## Extension API

The public React extension API should be entity-centric first.

```ts
export type ChatExtension = {
  id: string;

  reduceEvent?: (event: ChatStreamEvent, api: ExtensionAPI) => void;
  renderers?: Partial<Record<string, React.ComponentType<{ entity: TimelineEntity }>>>;
  selectors?: {
    [name: string]: (state: ChatState) => unknown;
  };
};
```

### Why entity-centric

Most apps want one of two customizations:

1. render a custom entity kind
2. react to a custom stream event

They do not want to re-implement the whole projection model.

For typical use, the backend should project custom server behavior into `timeline.upsert` entities, and the React app should only need a renderer.

---

## Example React integration

```tsx
import { createChatClient } from '@pinocchio/chat-core';
import { ChatProvider, useChat, ChatTimeline, ChatComposer } from '@pinocchio/chat-react';

const client = createChatClient({
  baseUrl: '/api/chat',
  headers: () => ({ Authorization: `Bearer ${auth.token}` }),
});

function BillingChatPanel() {
  const chat = useChat();

  return (
    <div className="billing-chat">
      <header>
        <strong>Billing assistant</strong>
        <span>{chat.connection}</span>
      </header>

      <ChatTimeline
        renderers={{
          invoice_summary: InvoiceSummaryCard,
        }}
      />

      <ChatComposer
        placeholder="Ask about invoices, spend, or subscriptions"
        onSubmit={(text) => chat.sendMessage(text)}
      />
    </div>
  );
}

export function BillingPage() {
  const [conversationId, setConversationId] = useQueryState('c');

  return (
    <ChatProvider
      client={client}
      conversationId={conversationId ?? undefined}
      onConversationIdChange={(id) => setConversationId(id ?? null)}
      sessionKey="billing"
      autoCreate="on-send"
      autoConnect
    >
      <BillingChatPanel />
    </ChatProvider>
  );
}
```

---

## Transport behavior the React package should own

The React package should internally handle:

- opening the socket
- buffering incoming stream events until hydration completes
- timeline hydration on initial connect
- replay ordering by version
- reconnect with stale-callback invalidation
- idempotent local optimistic state for pending user messages

That logic should not leak into every integrating app.

---

## Public state shape

Keep one normalized state shape internally:

```ts
type ChatState = {
  conversation?: ConversationInfo;
  itemsById: Record<string, TimelineEntity>;
  order: string[];
  version: number;
  status: 'idle' | 'creating' | 'sending' | 'streaming' | 'error';
  connection: 'disconnected' | 'connecting' | 'connected' | 'reconnecting';
  queueDepth: number;
  error?: ChatError;
};
```

Then all hooks derive from that.

That is much cleaner than making Redux slice structure part of the public contract.

---

## Compatibility plan from current React code

### Current -> new

- `wsManager.connect(...)` -> internal implementation of `ChatProvider`
- Redux `timelineSlice` -> internal store in `chat-core`
- `registerDefaultSemHandlers()` -> not needed for normal apps
- `timelineEntityFromProto(...)` -> internal codec detail
- `ChatWidget` URL ownership -> controlled `conversationId` + `onConversationIdChange`

### Legacy bridge

Provide a thin adapter during migration:

```ts
export function createLegacySemClient(opts: ChatClientOptions): ChatClient
```

That client can consume the current mixed SEM/timeline stream while the backend migrates to the new public stream contract.

---

# End-to-end design summary

## Best public backend API

A single root app:

```go
chatApp, _ := webchat.New(...)
api, _ := httpapi.New(chatApp, httpapi.Options{...})
api.Mount(mux)
```

Not:

```go
server := webchat.NewServer(...)
chat := server.ChatService()
streams := server.StreamHub()
chatHandler := webhttp.NewChatHandler(...)
wsHandler := webhttp.NewWSHandler(...)
```

## Best public React API

A single client plus provider:

```tsx
const client = createChatClient({ baseUrl: '/api/chat' })

<ChatProvider client={client} conversationId={id} onConversationIdChange={setId}>
  <MyChatUI />
</ChatProvider>
```

Not:

```tsx
wsManager.connect(...)
registerDefaultSemHandlers()
registerThinkingModeModule()
dispatch(timelineSlice.actions.upsertEntity(...))
```

---

# Strong recommendations

1. Make **timeline snapshot + timeline upsert** the default public UI contract.
2. Hide raw SEM, protobuf JSON, queue internals, runtime fingerprints, and transport quirks behind the app/client libraries.
3. Collapse the Go public surface to `webchat.App` and `httpapi.API`.
4. Collapse the React public surface to `createChatClient`, `ChatProvider`, and a small hook set.
5. Keep built-in UI, debug APIs, and profile APIs as optional modules, not core requirements.

This design is smaller, easier to document, easier to version, and much easier to embed into real applications than the current service-plus-router-plus-standalone-app surface.
