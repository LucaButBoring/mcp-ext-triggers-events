# SEP-XXXX: Task Event Streams

- **Status**: Draft
- **Type**: Standards Track
- **Created**: 2026-05-27
- **Author(s)**: Luca Chang (@LucaButBoring)
- **Sponsor**: None (seeking sponsor)
- **PR**: TBD

## Abstract

This SEP extends the `Task` type (defined by [SEP-2663](https://modelcontextprotocol.io/seps/2663-tasks-extension)) with an optional `eventStream` field that associates a task with an event stream from the [Events extension](https://modelcontextprotocol.io/seps/3415-events-extension) (SEP-3415). A client that receives a `CreateTaskResult` containing `eventStream` subscribes to the named event type with the provided arguments, receiving intermediate results routed to the model while the task executes in the background. Because the field is on `Task`, non-terminal task states returned by `tasks/get` and `notifications/tasks` may also carry it, allowing clients to discover or recover the subscription after task creation. After the task reaches a terminal status, the server ends each subscription once it has delivered every event the task produced.

## Motivation

[SEP-2663](https://modelcontextprotocol.io/seps/2663-tasks-extension) provides no mechanism for delivering intermediate output to the model during task execution. The model's only visibility into an in-progress task is the `statusMessage` field — a single optional string observable at poll time. For tasks executing over minutes to hours, the model cannot present partial findings, adjust its reasoning based on what has been discovered, or decide to cancel a task producing irrelevant results.

The [Events extension](https://modelcontextprotocol.io/seps/3415-events-extension) delivers typed, schema-validated event occurrences to clients, routed to an LLM for reasoning rather than processed programmatically by the host application. This proposal connects Events to Tasks: a server declares an event stream on task creation, the client subscribes, and intermediate results flow to the model while the task executes.

The existing mechanisms in the Tasks extension cannot serve this purpose: `statusMessage` is a single unstructured string with no sequence semantics, no schema, and no replay; `inputRequests` carries blocking semantics (the task moves to `input_required` and halts until the client responds); and progress and logging notifications are explicitly prohibited on tasks by SEP-2663.

### Use Cases

**Deep Research.** A research task spawns sub-queries and produces intermediate findings over several minutes. The model cannot present partial results or refine its query based on early findings until the task completes. With an event stream, each batch of findings reaches the model as it is produced.

**CI/CD Monitoring.** A task triggers a CI pipeline (build, lint, test, deploy) that runs for several minutes. The model cannot report which stage passed or failed until the entire pipeline finishes. With an event stream, per-stage results arrive as each stage completes — the model can tell the user the build passed while tests are still running, or surface a lint failure immediately.

**Agent-to-Agent Delegation.** A model delegates work to another agent as a task, and the agent reasons through multiple steps. The supervising model has no visibility into the delegated agent's progress. With an event stream, the supervising model observes reasoning traces and can cancel the task if the delegated agent pursues an unproductive path.

## Specification

### Terminology

This SEP uses the following terms, and describes a task's intermediate results in event-sourcing terms:

- **Task**: a task as defined by SEP-2663: a unit of asynchronous work that a server starts in response to a request, which moves through a status lifecycle, possibly pausing for input, and ends with a result or an error. A task is comparable to a job in a job system, and its task event stream to the output a job emits while it runs. Unlike an aggregate in event sourcing, a task's status and result are not reconstructed from its event stream; clients observe them through `tasks/get` and `notifications/tasks`.
- **Task event stream**: the append-only history of events a task produces while it runs, which a client reads through the subscription that the task's `eventStream` field describes. Each task has at most one. Events may be appended to a task event stream by more than one server instance or worker. This SEP does not assume that a task is bound to, or served from, any particular instance.
- **Event**: an `EventOccurrence`, as defined by the Events extension, in a task event stream.
- **Subscription**: a subscription as defined by the Events extension, identified by an event type `name` and its `arguments`. Any number of subscriptions can read the same task event stream, each from its own cursor.
- **Replay**: reading a task event stream from an earlier position, such as `initialCursor`, rather than from its current end.
- **Consumer**: a party that reads events through a subscription and acts on them, such as a client that delivers them to a model.

### Extension to `Task`

The `Task` type defined by [SEP-2663](https://modelcontextprotocol.io/seps/2663-tasks-extension) gains an optional `eventStream` field:

```typescript
interface Task {
  // ... existing Task fields (taskId, status, ttlMs, pollIntervalMs, etc.)

  /**
   * An event stream the client can subscribe to for intermediate results
   * from this task. The client subscribes with the provided name and
   * arguments, using any delivery mode of the Events extension that the
   * event type supports.
   */
  eventStream?: TaskEventStream;
}

interface TaskEventStream {
  /**
   * The event type name, as it appears in the server's events/list response.
   */
  name: string;

  /**
   * Subscription arguments, conforming to the event type's inputSchema.
   */
  arguments: object;

  /**
   * An opaque cursor marking the event stream position at task creation.
   * The client passes this as the subscription cursor to replay events
   * emitted before it subscribed. Omitted when the event type does not
   * support replay, in which case the client subscribes from the current
   * position.
   */
  initialCursor?: string;
}
```

Every task shape in SEP-2663 is built on `Task`: `CreateTaskResult` is `Result & Task`, and the `DetailedTask` variants used by `tasks/get` and `notifications/tasks` all extend `Task`. So `eventStream` can appear on task creation, on polling responses, and on status notifications. [Server Requirements](#server-requirements) limits it to non-terminal statuses, because the event stream has ended by the time a task reaches a terminal status.

Returning `eventStream` after creation lets a client that did not act on `CreateTaskResult` find the event stream later. For example, a client might resume polling a persisted task ID after a restart, or only gain Events support partway through a task's lifetime.

**Example Response (`CreateTaskResult`):**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "resultType": "task",
    "taskId": "786512e2-9e0d-44bd-8f29-789f320fe840",
    "status": "working",
    "createdAt": "2026-05-27T10:30:00Z",
    "lastUpdatedAt": "2026-05-27T10:30:00Z",
    "ttlMs": 3600000,
    "pollIntervalMs": 15000,
    "eventStream": {
      "name": "ci.stage_results",
      "arguments": {
        "taskId": "786512e2-9e0d-44bd-8f29-789f320fe840"
      },
      "initialCursor": "evt-cursor-0"
    }
  }
}
```

**Example Response (`tasks/get`):**

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "resultType": "complete",
    "taskId": "786512e2-9e0d-44bd-8f29-789f320fe840",
    "status": "working",
    "createdAt": "2026-05-27T10:30:00Z",
    "lastUpdatedAt": "2026-05-27T10:32:00Z",
    "ttlMs": 3600000,
    "pollIntervalMs": 15000,
    "eventStream": {
      "name": "ci.stage_results",
      "arguments": {
        "taskId": "786512e2-9e0d-44bd-8f29-789f320fe840"
      },
      "initialCursor": "evt-cursor-0"
    }
  }
}
```

### Server Requirements

Servers **MUST NOT** include `eventStream` in `CreateTaskResult`, `tasks/get` responses, or `notifications/tasks` notifications unless the server advertises the Events extension (`io.modelcontextprotocol/events`) and the client declared it in the per-request capabilities of the request being answered (for `notifications/tasks`, the `subscriptions/listen` request). When a server includes `eventStream`:

1. The named event type **MUST** be resolvable via `events/list`.
2. The provided `arguments` **MUST** be valid according to the event type's `inputSchema`.
3. A client that subscribes with the provided `name` and `arguments` **MUST** receive events related to the associated task.
4. If the event type supports replay, the server **SHOULD** populate `initialCursor` with a cursor marking the stream position at task creation, so that a client subscribing with it does not miss events emitted before its subscription is established. The server **MUST** omit `initialCursor` for event types that do not support replay.

Servers **MAY** include `eventStream` on some task instances and omit it on others for the same tool, based on expected duration, arguments, or resource availability.

Servers **MUST NOT** include `eventStream` on a task in a terminal status (`completed`, `failed`, or `cancelled`).

For `tasks/get` responses and `notifications/tasks` notifications:

1. If the server included `eventStream` in `CreateTaskResult`, the server **SHOULD** include it in responses for the task while the task is non-terminal.
2. Every `eventStream` the server returns for a given task **MUST** have the same `name`, `arguments`, and `initialCursor` as every other `eventStream` it returns for that task, including the one in `CreateTaskResult`. `initialCursor` always marks the stream position at task creation, not the position at the time of the `tasks/get` request. A client that subscribes with it replays the task's full event history, subject to [Event Retention](#event-retention).

### Client Requirements

When a client receives a `CreateTaskResult` with `eventStream` defined:

1. The client **SHOULD** subscribe to the event stream using the provided `name` and `arguments`, following the Events extension's subscription semantics. If `initialCursor` is present, the client **SHOULD** subscribe with it as the cursor to replay events emitted before the subscription is established; otherwise the client subscribes from the current position.
2. If the client does not support Events or subscription fails, the client **MUST** continue polling via `tasks/get`.
3. The client **SHOULD** deliver received events to the model. The delivery mechanism is implementation-defined.
4. The client **MUST NOT** treat the event stream as a substitute for task status observation. Clients **MUST** continue observing task status via `tasks/get` or `notifications/tasks`.

When a client receives a `tasks/get` response or `notifications/tasks` notification with `eventStream` defined:

1. If the client has no active subscription to the event stream, it **MAY** subscribe as described above. If the client has a cursor from a previous subscription to this event stream, it **SHOULD** subscribe with that cursor instead of `initialCursor`, so that events it has already delivered are not replayed.
2. If the client already has an active subscription to the event stream, it **SHOULD NOT** subscribe again.

The event stream and the task polling lifecycle are independent. A client may observe task completion via `tasks/get` before, after, or concurrently with the end of its subscription.

### Event Delivery Semantics

Events delivered through a task event stream **MUST** conform to the `EventOccurrence` schema defined by the Events extension. The structure of the `data` field is governed by the event type's `payloadSchema`.

A task **MAY** emit zero events and complete normally.

### Event Identity

Events may be appended to a task event stream by more than one server instance or worker (see [Terminology](#terminology)), and may reach a consumer through more than one subscription or replay. Event identity is therefore defined across the whole stream:

1. Every event in a task event stream **MUST** have an `eventId` that is unique within that stream, whichever server instance or worker appended it.
2. An event **MUST** carry the same `eventId` on every subscription that delivers it and on every replay.

This is stronger than the Events extension, which scopes deduplication to a single subscription. It lets consumers deduplicate on `(taskId, eventId)` across subscriptions, replays, and client instances. A consumer associates each event with its task through the subscription that delivered it.

Delivery order is as defined by the Events extension. This SEP adds no ordering guarantees.

### Multiple Consumers

A task event stream is not tied to the client that created the task. Any number of consumers may subscribe to it: for example, a client that resumed polling a persisted task ID after a restart, a second instance of the same client, or a user interface observing the task alongside the model.

1. Servers **MUST NOT** limit subscriptions to a task's event stream to the client or connection that created the task. Whether a requester may subscribe is decided by authorization (see [Security Implications](#security-implications)), not by which client created the task.
2. Each subscription **MUST** receive every event of the task that matches its arguments, whether or not other subscriptions also receive it.

This SEP does not define a way for several consumers to divide a task's events so that each event is handled by only one of them (see [Why Not Let Consumers Share a Subscription?](#why-not-let-consumers-share-a-subscription)). Consumers that need this can share a single subscription at their end, either through a webhook endpoint that distributes deliveries among them, or by consuming the subscription one at a time with a cursor kept in shared storage. In both cases they deduplicate on `(taskId, eventId)`.

### Event Retention

When the event type supports replay, a task event stream is a single log that every subscription reads from its own cursor. Storage grows with the number of events rather than with the number of subscriptions, and SEP-3415's client-held cursors record each subscription's position.

1. If the server includes `initialCursor`, it **SHOULD** retain the task's events until it discards the task (see `ttlMs` in SEP-2663), so that any consumer can replay the task's full history for as long as the task can be retrieved.
2. A server that discards a task's events before that point signals the gap with `truncated: true`, as SEP-3415 requires.

### Stream Lifecycle

A task event stream ends at a position, not at a time:

1. After the task reaches a terminal status (`completed`, `failed`, or `cancelled`), the server **MUST** end each subscription to its event stream once that subscription has been delivered every event the task produced before the transition. For a subscription replaying from `initialCursor` or an older cursor, this is when the replay reaches the last of those events.
2. Events produced after the task reaches a terminal status are not part of its event stream. The server **MUST NOT** deliver them.
3. The server **SHOULD** end each subscription promptly once the first rule is satisfied.
4. If a client subscribes to the event stream of a task that is already in a terminal status, the server delivers any of the task's events after the supplied cursor, then ends the subscription.
5. A client that observes a terminal task status before its subscription ends **MAY** keep consuming until the server ends the subscription, to receive the remaining events, or **MAY** cancel the subscription if it does not need them.

Ending a subscription uses the mechanism the Events extension defines for the active delivery mode.

### Interaction with Task Cancellation

If the client sends `tasks/cancel` for a task with an active event stream subscription:

1. The server ends the subscription as described in [Stream Lifecycle](#stream-lifecycle) once the task reaches a terminal status.
2. The client **MAY** cancel its subscription immediately upon sending `tasks/cancel`, without waiting for the server to end it.
3. Events received between sending `tasks/cancel` and the end of the subscription are valid; the client **MAY** deliver them or discard them.

### Typical Convention

This specification does not mandate an event type naming convention. The expected common pattern is a task-scoped event type parameterized by `taskId`:

**Event type definition (from `events/list`):**

```json
{
  "name": "ci.stage_results",
  "description": "Per-stage results from a CI pipeline task.",
  "delivery": ["push", "poll"],
  "inputSchema": {
    "type": "object",
    "properties": {
      "taskId": {
        "type": "string",
        "description": "The task to subscribe to."
      }
    },
    "required": ["taskId"]
  },
  "payloadSchema": {
    "type": "object",
    "properties": {
      "stage": { "type": "string" },
      "status": { "type": "string", "enum": ["passed", "failed", "skipped"] },
      "durationMs": { "type": "integer" },
      "summary": { "type": "string" }
    },
    "required": ["stage", "status"]
  }
}
```

A server might expose a single generic `task.intermediate_results` event type or tool-specific types (e.g., `ci.stage_results`, `research.findings`) depending on whether intermediate results share a common structure across tools.

### Message Flow

#### Task with Event Stream in an Agent Loop

```mermaid
sequenceDiagram
    participant U as User
    participant H as Host/Model
    participant C as Client
    participant S as Server

    Note over U,H: === Agent Turn 1 ===
    U->>H: "Run CI on my branch"
    H->>C: Call tool: run_ci(branch: "feature/auth-refactor")

    Note over C,S: Task Creation
    C->>S: tools/call {name: "run_ci", arguments: {branch: "feature/auth-refactor"}}
    S->>C: CreateTaskResult {resultType: "task", taskId: "ci-001",<br/>status: "working", eventStream: {name: "ci.stage_results",<br/>arguments: {taskId: "ci-001"}, initialCursor: "evt-cursor-0"}}

    Note over C,S: Client subscribes from the initial cursor
    C->>S: events/stream {name: "ci.stage_results",<br/>arguments: {taskId: "ci-001"}, cursor: "evt-cursor-0"}
    S--)C: notifications/events/active

    Note over C,H: Client informs host of task creation
    C->>H: Task ci-001 created (working)
    H->>U: CI pipeline started.
    Note over U,H: === Agent Turn 1 Ends ===

    Note over S: Build stage completes

    S--)C: notifications/events/event<br/>{data: {stage: "build", status: "passed", durationMs: 42000}}
    C->>H: Event from task ci-001

    Note over U,H: === Agent Turn 2 (triggered by event) ===
    H->>U: Build passed (42s). Tests running...
    Note over U,H: === Agent Turn 2 Ends ===

    Note over S: Lint stage completes

    S--)C: notifications/events/event<br/>{data: {stage: "lint", status: "passed", durationMs: 8000}}
    C->>H: Event from task ci-001

    Note over U,H: === Agent Turn 3 (triggered by event) ===
    H->>U: Lint passed (8s). Tests still running...
    Note over U,H: === Agent Turn 3 Ends ===

    Note over S: Test stage completes with failures

    S--)C: notifications/events/event<br/>{data: {stage: "test", status: "failed",<br/>summary: "2 failures in auth_test.go"}}
    C->>H: Event from task ci-001

    Note over U,H: === Agent Turn 4 (triggered by event) ===
    H->>U: Tests failed: 2 failures in auth_test.go
    Note over U,H: === Agent Turn 4 Ends ===

    Note over S: Pipeline complete, task reaches terminal status

    S--)C: notifications/events/terminated

    Note over C,S: Client polls and discovers completion
    C->>S: tasks/get {taskId: "ci-001"}
    S->>C: CompletedTask {status: "completed",<br/>result: {content: [{type: "text",<br/>text: "Pipeline failed: 2 test failures in auth_test.go"}]}}
    C->>H: Task ci-001 completed with result

    Note over U,H: === Agent Turn 5 (triggered by task completion) ===
    H->>U: CI complete. Build and lint passed, tests failed.<br/>Want me to look at the failures?
    Note over U,H: === Agent Turn 5 Ends ===
```

#### Graceful Degradation (Client Without Events Support)

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: tools/call {name: "run_ci", arguments: {branch: "feature/auth-refactor"}}
    S->>C: CreateTaskResult {resultType: "task", taskId: "ci-002",<br/>status: "working", pollIntervalMs: 15000,<br/>eventStream: {name: "ci.stage_results",<br/>arguments: {taskId: "ci-002"}}}

    Note over C: Client ignores eventStream (no Events support)

    C->>S: tasks/get {taskId: "ci-002"}
    S->>C: WorkingTask {status: "working", eventStream: {...}}

    C->>S: tasks/get {taskId: "ci-002"}
    S->>C: WorkingTask {status: "working", eventStream: {...}}

    C->>S: tasks/get {taskId: "ci-002"}
    S->>C: CompletedTask {status: "completed", result: {...}}
```

### Error Handling

**Subscription failure.** If subscription to the declared event stream fails:

1. The client **MUST NOT** treat the subscription failure as a task failure.
2. The client **MUST** continue polling via `tasks/get`.
3. The client **SHOULD** log the failure. A subscription failure when the server declared `eventStream` indicates a server bug or a transient error.

**Unexpected stream termination.** If the subscription is terminated, or its connection drops, before the client observes a terminal task status via `tasks/get`:

1. The client **MAY** resubscribe using the last known cursor, or using the `initialCursor` from the most recent `tasks/get` response if it has no cursor of its own.
2. The client **MUST** continue `tasks/get` polling regardless of stream state.
3. If resubscription fails, the client proceeds without intermediate results. The task lifecycle is unaffected.

**Race between the end of the stream and task completion.** The subscription ending and the task reaching a terminal status are causally related but not atomic from the client's perspective. A client may observe either first. Clients **MUST** handle both orderings. Because a subscription ends only after it has delivered every event the task produced (see [Stream Lifecycle](#stream-lifecycle)), a client that observes the end of its subscription has received all of the task's events. It still retrieves the task's result via `tasks/get` or `notifications/tasks`.

## Rationale

### Why Not Move All Task Observation to Events?

Events exist to deliver occurrences that a model can reason about and act on. Task status transitions (`working` → `completed`) are not actionable by the model — they are infrastructure signals that the host application processes to drive its polling loop, retrieve a final result, or update UI. Delivering them as events introduces a class of event that the model cannot meaningfully respond to, contradicting the Events extension's design intent. A proposal could carve out "application-only" events that the host intercepts before routing to the model, but this erodes the semantic clarity that makes Events useful in the first place: every event type now requires the client to decide whether it is model-directed or application-directed, and the Events extension provides no mechanism for declaring this distinction.

Intermediate results are different: they are actionable by the model (it can present them to the user, adjust its reasoning, or decide to cancel), and they are not required for the task lifecycle to complete. Events carries content the model reasons about; task status remains an application concern the host handles via `tasks/get`.

### Does Coupling to Events Create an Undesirable Dependency?

Both the Tasks extension and Events are incubating. Coupling two unstable surfaces risks compounding breakage.

The dependency is purely additive. `eventStream` is optional — task creation, polling, completion, and cancellation work identically whether or not the field is present. A client that supports Tasks but not Events loses no functionality.

The coupling is shallow. This proposal does not extend or modify Events. It references Events' existing subscription interface (`name` + `arguments`). If that interface changes, only `TaskEventStream` and client subscription logic track the change; the Tasks extension itself is unaffected.

The alternative — a task-specific streaming mechanism — would duplicate subscription lifecycle, delivery mode negotiation, cursor management, and stream termination logic. Two independent streaming surfaces evolving in parallel would create a harder reconciliation problem than one shallow reference.

### Why Inline on `CreateTaskResult` Instead of Tool-Level or Separate Discovery?

**Tool-level declaration.** Event stream availability is a per-task-instance decision, not a per-tool property. A server may emit intermediate results for some invocations but not others depending on arguments, expected duration, or resource availability. A tool-level declaration either forces the server to always stream (wasteful) or requires a "maybe present" qualifier the client cannot act on until it sees `CreateTaskResult` — at which point the declaration added nothing.

**Separate discovery method.** A `tasks/getEventStream` method adds a round-trip during which the task may have already emitted events. Unless the event type supports cursor-based replay (optional per the Events extension), those events are lost. Inlining on `CreateTaskResult` eliminates this gap.

**Also returning it from `tasks/get`.** The `tasks/get` response reuses the existing polling path instead of adding a new method, so clients get the event stream without an extra round-trip. It does not replace the inline declaration on `CreateTaskResult`, which is still the only way to subscribe before the task's first events are emitted. Instead, it covers clients that never processed `CreateTaskResult`: SEP-2663 recommends that clients persist task IDs and resume polling after a restart, and without this field those clients would have no way to recover the subscription. Because `initialCursor` is fixed at task creation, a client that discovers the event stream late can still replay the full stream when the event type supports replay.

### Why `{ name, arguments }` Instead of a Pre-Created Subscription Handle?

A pre-created subscription couples the server to a specific delivery mode and removes client control. A client may prefer poll over push (serverless environments cannot hold connections open), or may want to manage cursor advancement differently. Returning `{ name, arguments }` maps directly to the Events subscription interface: the client calls `events/stream`, `events/poll`, or `events/subscribe` with the provided values, choosing its preferred delivery mode and managing its own cursor state.

### Why Replay From Task Creation?

SEP-3415 leaves replay of events from before a subscription out of scope: a general upstream has no natural point to replay from, so `cursor: null` means "start from now". A task does have a natural starting point, its creation, and the server returns `initialCursor` in the same response that tells the client the task exists, before the client could have subscribed. Without it, a client loses the events a task produces between `CreateTaskResult` and the subscription being established, and a client that discovers the event stream later through `tasks/get` cannot recover the events it missed.

`initialCursor` needs no change to the Events extension. Cursors are opaque and minted by the server, and the client passes `initialCursor` like any other cursor.

### Why Not Let Consumers Share a Subscription?

Some messaging systems let consumers join a group in which each event goes to only one member, so that a pool of workers can divide a stream. Supporting that in MCP would require the server to track each group's membership and position. SEP-3415 deliberately keeps subscription state with the client, and poll delivery holds no server-side state at all, so a group concept would conflict with both. A task's events are also usually consumed by a single agent, not divided among workers. Consumers that need to divide the work can share a single subscription at their end (see [Multiple Consumers](#multiple-consumers)), or use an intermediary that forwards events to infrastructure that supports this.

## Backward Compatibility

This SEP introduces no backward incompatibilities:

- `eventStream` is an optional field on `Task`. Existing implementations that omit it continue to work unchanged.
- Clients that do not support Events ignore `eventStream` and poll via `tasks/get`.
- The task lifecycle (status transitions, `tasks/get`, `tasks/cancel`) is unaffected.
- No new extension identifiers are introduced.

Incompatible changes to the Tasks extension or the Events extension would require updating `TaskEventStream` and client subscription logic but would not invalidate the overall approach of declaring an event stream at task creation time.

## Security Implications

**Event stream as a second access surface for task data.** The task ID serves as a bearer token for accessing task state via `tasks/get`. This proposal introduces a second access path: the typical convention parameterizes the event stream by `taskId`, so a client that knows the ID can subscribe. Servers **MUST** enforce the same authorization checks on event subscriptions as on `tasks/get`. If the server's Events implementation does not support per-subscription authorization, the server **MUST NOT** include `eventStream` on tasks with sensitive intermediate results, or **MUST** require a credential the server can validate independently of the task ID.

**Information disclosure via event payloads.** Intermediate results may contain data the server would not include in the final result (e.g., raw source material later summarized). Servers **SHOULD** apply the same data sensitivity controls to event payloads as to final task results.

**Resource exhaustion.** Each task with an event stream adds a subscription to the server's event delivery infrastructure. A client creating many tasks in parallel multiplies connection and memory overhead, and because any authorized requester can subscribe to a task's event stream (see [Multiple Consumers](#multiple-consumers)), one task can also accumulate many subscriptions. Servers **SHOULD** enforce limits on concurrent event subscriptions per client and per task, and end subscriptions promptly once tasks reach terminal status (see [Stream Lifecycle](#stream-lifecycle)).

**Event stream outliving task.** If the server discards a task (e.g., TTL expiry) but fails to end the associated subscriptions, the client may continue receiving events for a nonexistent task. Clients **SHOULD** treat events received for a task that `tasks/get` reports as nonexistent as stale, and discard them. Events received after the client has observed a terminal status are not stale: the subscription delivers the task's remaining events before it ends.

## Reference Implementation

TBD
