# ForgeChat: Six Software Design Patterns

This guide is presentation material for ForgeChat. It describes patterns that
are used in the running codebase, not disconnected textbook examples. ForgeChat
is a self-hosted WhatsApp Business inbox and CRM: React/Vite is the client;
Express and PostgreSQL are the backend; Meta Cloud API, LLM providers, Google,
and email are external integrations.

## 1. Architectural context

```mermaid
flowchart LR
  U[Team member / customer] --> F[React client]
  F -->|HTTP + SSE| A[Express API]
  M[Meta WhatsApp webhook] --> A
  A --> P[(PostgreSQL)]
  A --> W[Automation engine]
  W --> Q[Outbound queue]
  Q --> X[Meta Cloud API]
  A --> R[Agent router]
  R --> L[LLM Adapter]
  L --> O[OpenAI]
  L --> C[Anthropic]
```

The six patterns cover the points where ForgeChat has the most variation,
asynchronous work, and integration risk:

| # | Pattern | ForgeChat responsibility | Main code |
| --- | --- | --- | --- |
| 1 | Adapter | Hide LLM vendor differences | `backend/src/llm/` |
| 2 | State | Control the valid lifecycle of an outbound WhatsApp message | `backend/src/routes/webhook.js`, `services/messageSender.js` |
| 3 | Command | Treat automation canvas nodes as executable actions | `backend/src/engine/automationEngine.js` |
| 4 | Strategy | Select the correct Meta-send behavior by message kind | `backend/src/queue/sendQueue.js` |
| 5 | Facade | Give all senders one simple outbound-message interface | `backend/src/services/messageSender.js` |
| 6 | Chain of Responsibility | Apply inbound-message handling in safe precedence order | `backend/src/routes/webhook.js`, `services/agentRouter.js` |

## 2. Pattern 1 — Adapter: LLM provider integration

### Problem

OpenAI and Anthropic use different SDKs, request formats, tool-call formats,
and response shapes. The agent engine must not be filled with `if provider ===
'openai'` branches.

### Intent

Convert each vendor-specific API into ForgeChat's single `runWithTools` contract.
The agent engine talks to that contract, not to a vendor SDK.

### Participants

- **Client:** `engine/agentEngine.js`
- **Adapter interface:** `runWithTools({ systemPrompt, messages, tools, onToolCall, onStep, model, apiKey, maxIterations })`
- **Concrete adapters:** `llm/openai.js`, `llm/anthropic.js`
- **Registry:** `llm/index.js`

```js
// backend/src/llm/index.js
const PROVIDERS = { anthropic, openai };

function getProvider(name) {
  const provider = PROVIDERS[name];
  if (!provider) {
    const err = new Error(`Unknown LLM provider: ${name}`);
    err.code = 'UNKNOWN_PROVIDER';
    throw err;
  }
  return provider;
}

// client code does not know vendor SDK details
const result = await getProvider(agent.provider).runWithTools(request);
```

### Why it is the Adapter pattern

The interface required by ForgeChat (`runWithTools`) is different from both
vendor interfaces. Each adapter translates ForgeChat tools and conversation
messages to vendor format, performs the vendor loop, and maps the response back
to `{ finalText, totalInputTokens, totalOutputTokens, iterations }`.

### Adding a provider (counter-question answer)

1. Create `backend/src/llm/gemini.js` implementing `runWithTools`.
2. Translate ForgeChat's Anthropic-style `input_schema` to the new SDK schema.
3. Register it: `const PROVIDERS = { anthropic, openai, gemini }`.
4. Add contract tests that run identical fake tool calls against every adapter.

**Benefits:** open/closed design, testable vendor boundary, provider swapping.
**Trade-off:** the common interface can expose only features ForgeChat chooses
to support; a vendor-exclusive feature needs an intentional extension.

## 3. Pattern 2 — State: WhatsApp message delivery lifecycle

### Problem

Meta sends status receipts at least once and not necessarily in chronological
order. For example, a delayed `delivered` receipt can arrive after `read`.
Without explicit state rules, the UI could incorrectly move a blue double tick
back to a grey one.

### Intent

Allow a message to move only through valid forward transitions. The behavior for
each status is determined by its current lifecycle state rather than by an
unconditional database update.

### Participants

- **Context:** outbound `chat_history` row
- **States:** `sending`, `sent`, `delivered`, `read`, `played`, and `failed`
- **Transition input:** a Meta status webhook receipt
- **Transition guard:** `STATUS_RANK` and the monotonic SQL update in
  `routes/webhook.js`

```js
// backend/src/routes/webhook.js
const STATUS_RANK = {
  sending: 0,
  sent: 1,
  delivered: 2,
  read: 3,
  played: 3,
  failed: 2,
};

const newRank = STATUS_RANK[incomingStatus] ?? 0;
await client.query(
  `UPDATE coexistence.chat_history
      SET status = $1
    WHERE message_id = $2
      AND $3 > (CASE status
        WHEN 'sending' THEN 0 WHEN 'sent' THEN 1
        WHEN 'delivered' THEN 2 WHEN 'failed' THEN 2
        WHEN 'read' THEN 3 WHEN 'played' THEN 3 ELSE 0 END)`,
  [incomingStatus, messageId, newRank],
);
```

### State transitions

```mermaid
stateDiagram-v2
  [*] --> sending : pending row created
  sending --> sent : Meta accepts request
  sent --> delivered : delivery receipt
  delivered --> read : read receipt
  delivered --> played : audio played receipt
  sending --> failed : send/retry exhausted
  sent --> failed : Meta failure receipt
```

The implementation uses a rank rather than trusting arrival order. Therefore
`read → delivered` is rejected, while `sent → delivered` is accepted. `failed`
has rank 2: it may record a failure for a pending/sent message, but cannot
overwrite an already delivered or read message.

### Reliability question

`messageSender.insertPendingRow` creates the initial `sending` state before the
background queue calls Meta. `markSent` moves it to `sent`; `markFailed` records
terminal send failure. `statusReconciler` later repairs the rare race where a
Meta receipt arrives before the local temporary ID is replaced by Meta's ID.

**Benefits:** prevents invalid UI regressions, tolerates duplicate/reordered
webhooks, and makes delivery status easy to reason about.
**Trade-off:** this rank-based state machine is deliberately compact; a more
complex provider or cancellation flow may justify explicit state classes and a
formal transition table.

## 4. Pattern 3 — Command: automation workflow nodes

### Problem

The automation builder currently executes trigger, message, condition, delay,
action, and handoff nodes. A long central switch would make nodes difficult to
add, test, and audit.

### Intent

Represent an action as a data object (`node`) plus an executable handler.
The graph runner invokes a command without knowing the command's internal work.

### Participants

- **Command data:** a persisted canvas node, with `type`, `id`, and settings
- **Concrete commands:** `executeMessageNode`, `executeConditionNode`, etc.
- **Invoker:** workflow graph walker in `automationEngine.js`
- **Receiver:** database, `sendQueue`, contact mutations, or an external API

```js
// backend/src/engine/automationEngine.js
const NODE_HANDLERS = {
  trigger: executeTriggerNode,
  message: executeMessageNode,
  condition: executeConditionNode,
  delay: executeDelayNode,
  action: executeActionNode,
  handoff: executeHandoffNode,
};

async function executeNode(client, executionId, node, context) {
  const handler = NODE_HANDLERS[node.type];
  if (!handler) throw new Error(`Unsupported node type: ${node.type}`);
  return handler(client, executionId, node, context);
}
```

### Example: Message command

`executeMessageNode` resolves `{{variables}}`, creates an optimistic
`chat_history` row, and calls `enqueueSend`. The command is logged into
`automation_execution_steps`, making it replayable/auditable from the UI.

### Adding a node (counter-question answer)

Add UI metadata, define the persisted node settings, implement one handler,
add it to `NODE_HANDLERS`, define outgoing edges, and test success/error paths.
Do not put its business behavior in the graph walker.

**Benefits:** natural extension point, isolated tests, audit trail.
**Trade-off:** commands share a mutable execution context; handlers must state
clearly which context fields they add or consume.

## 5. Pattern 4 — Strategy: outbound message transport

### Problem

Text, templates, media, interactive messages, locations, contact cards, and
reactions have different Meta payloads. Retry behavior, account health,
database status updates, and audit behavior must be identical for every type.

### Intent

Select one interchangeable send algorithm by `kind`, while keeping the common
queue lifecycle independent of the selected algorithm.

### Implementation

The send queue now has an explicit strategy registry:

```js
// backend/src/queue/sendQueue.js
const SEND_STRATEGIES = Object.freeze({
  text: (args, payload) => sendText({ ...args, body: payload.body }),
  template: (args, payload) => sendTemplate({
    ...args, templateName: payload.name,
    languageCode: payload.languageCode, components: payload.components,
  }),
  media: (args, payload) => sendMedia({ ...args, type: payload.type, link: payload.link }),
  interactive: (args, payload) => sendInteractive({ ...args, interactive: payload.interactive }),
  location: (args, payload) => sendLocation({ ...args, latitude: payload.latitude, longitude: payload.longitude }),
  contacts: (args, payload) => sendContacts({ ...args, contacts: payload.contacts }),
  reaction: (args, payload) => sendReaction({ ...args, messageId: payload.messageId, emoji: payload.emoji }),
});

function sendUsingStrategy(kind, args, payload) {
  const strategy = SEND_STRATEGIES[kind];
  if (!strategy) throw new Error(`unknown send kind: ${kind}`);
  return strategy(args, payload);
}
```

The surrounding `processJobData` calls `sendUsingStrategy`, then uniformly
marks account health and updates the optimistic message row. `runWithRetry`
applies exponential backoff to every strategy.

### Adding a new type

For a future `sticker` type: write `sendSticker` in `integrations/metaSend.js`,
add a `sticker` entry to `SEND_STRATEGIES`, validate the incoming payload, and
add tests. Retry and status persistence need no modification.

**Benefits:** removes a growing conditional, makes supported kinds inspectable.
**Trade-off:** strategy functions require a normalized payload contract; that
contract must be validated near the API boundary.

## 6. Pattern 5 — Facade: one outbound-message lifecycle

### Problem

Chat replies, broadcasts, automation actions, template tests, and AI agents
all send messages. Repeating account lookup, opt-out checks, temporary ID
generation, and initial database persistence would produce inconsistent states.

### Intent

Offer a small, stable API over several lower-level concerns.

### Facade API

`services/messageSender.js` centralizes the first part of the lifecycle:

```js
// client: route, automation, or agent
const { account, error } = await resolveAccount({ fromPhoneNumber });
if (error) throw new Error(error);

const localMessageId = await insertPendingRow({
  account,
  toNumber,
  messageType: 'text',
  messageBody: body,
});

await enqueueSend({ kind: 'text', accountId: account.id, to: toNumber,
  localMessageId, payload: { body } });
```

`resolveAccount`, `insertPendingRow`, `markSent`, and `markFailed` hide account
fallback, opt-out protection, ID creation, and PostgreSQL details. The queue
finishes the lifecycle by replacing `local-...` with Meta's `wamid` or recording
the failure.

### Why not call Meta directly?

Direct calls would skip a durable UI-visible `sending` state, central opt-out
protection, retries, failure persistence, and consistent observability.

**Benefits:** consistent behavior across five entry points and a much smaller
API for callers.
**Trade-off:** this facade does not itself send messages; callers must use the
queue after creating the pending record. That separation keeps HTTP requests
quick and retryable.

## 7. Pattern 6 — Chain of Responsibility: inbound message routing

### Problem

An inbound WhatsApp message can resume a paused automation, trigger a new
keyword flow, route to an AI agent, be ignored due to human handoff, or be an
opt-out/status message. Multiple responses to one customer message are harmful.

### Intent

Pass the record through ordered handlers. A handler either handles it and stops
the chain, or declines so the next rule can decide.

### Actual precedence

```mermaid
flowchart TD
  I[New inbound record] --> O{Opt-out?}
  O -->|yes| STOP[Persist only; no auto-response]
  O -->|no| P{Paused automation?}
  P -->|yes| R[Resume automation; stop]
  P -->|no| A{Keyword automation fired?}
  A -->|yes| X[Run automation; stop]
  A -->|no| H{Human handoff / AI paused?}
  H -->|yes| STOP
  H -->|no| G{Active matching agent?}
  G -->|yes| Q[Enqueue agent run]
  G -->|no| END[No automated reply]
```

The webhook invokes `resumeAutomation`, `evaluateTriggers`, and then
`agentRouter.routeIfActive` only when earlier steps did not claim the record.
`agentRouter` adds a second ordered selection: matching keyword agent, then a
live keyword-agent session, then a catch-all agent.

```js
// simplified routing idea from routes/webhook.js
if (pausedExecutionExists) return resumeAutomation(...);
const executions = await evaluateTriggers(record);
if (executions.length > 0) return;       // automation owns this message
return agentRouter.routeIfActive(record); // only then may AI respond
```

### Why order matters (counter-question answer)

Automation may collect structured data or explicitly hand over to a person.
Letting an AI agent run first could send duplicate/conflicting messages or
reply after a human takeover. The chain encodes product policy, not merely
technical control flow.

**Benefits:** deterministic ownership, fewer duplicate responses, policy easy
to read and test.
**Trade-off:** handler order is business-critical. Changes require regression
tests for opt-out, paused flow, keyword flow, handoff, and agent cases.

## 8. Presentation script (90 seconds)

“ForgeChat is event-driven because WhatsApp webhooks and delivery receipts are
asynchronous. We use Adapter to make multiple LLM vendors look the same to our
agent engine. State prevents a late delivery receipt from moving a read message
backwards. Our visual automation builder is implemented as Command handlers,
one handler per node. Strategy selects the outbound Meta payload algorithm while
the queue owns retry and persistence. Facade makes every sending feature use the
same safe message lifecycle. Finally, Chain of Responsibility defines who owns
an incoming message, so an automation, an AI agent, and a human do not all reply
at once.”

## 9. Likely viva questions

| Question | Concise answer |
| --- | --- |
| Why not one large service? | It would couple vendor APIs, workflow behavior, message types, and routing policy. Patterns isolate those reasons to change. |
| Which pattern helps add another LLM? | Adapter. Implement the shared contract and register the new adapter. |
| Which pattern helps add another WhatsApp message type? | Strategy. Add a transport strategy; retry/status code remains untouched. |
| Why is `failed` ranked like `delivered`? | It can update a pending/sent message, but it must never replace a confirmed `delivered` or `read` state. |
| Why does a message get a local ID first? | The UI can immediately show `sending`; it is later replaced by Meta's permanent message ID or marked failed. |
| Why not let AI always answer first? | Explicit automation and human handoff are stronger product rules. The routing chain prevents duplicate/conflicting replies. |
| How do we handle duplicate or delayed receipts? | The status rank accepts only an advance, so duplicate/lower-ranked transitions become no-ops. |
| Are patterns over-engineering here? | No: each appears where a real dimension varies—vendors, message payloads, workflow actions, lifecycle state, or response ownership. |

## 10. Test checklist for the demo

1. Run backend tests: `cd backend; npm test`.
2. Show an automation with a trigger, condition, and message node; run it and
   open its execution log.
3. Send a message and show `sending → sent/delivered/read` update in the chat.
4. In Settings, switch an agent configuration from OpenAI to Anthropic without
   changing agent-engine code.
5. Explain that the Strategy registry supports text, templates, media,
   interactive replies, locations, contact cards, and reactions.
6. Demonstrate one inbound keyword owned by automation and explain why the AI
   agent is intentionally not invoked afterwards.
