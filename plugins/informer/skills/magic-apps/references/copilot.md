# Embedded copilots

> **Load this reference when:** building a copilot or chat into the App; any `_chat` / `_completion` / `_object` call; wiring `useChat` / `DefaultChatTransport`; client tools and tool approvals; an attached App's tool that asks the person a question (`elicitation`, `_answer`); a chat request the server paused (`CHAT_PAUSED`, a spending limit, `resume`, Continue) or a reply cut off at its output limit; calling a model from a `server/` route; moving an App off `__INFORMER__.openChat()` / `showCopilot()` / `registerTool()`.
>
> **Not in this file:** event-driven agents that run without a user (`agents.md`); writing the `mcp/` tools a copilot attaches with `appIds`, including tools that ask (`mcp.md`); the skills attached Apps bring (`skills.md`); live updates between tabs (`channels.md`); the handler bag and `config` exports (`server-routes.md`).
>
> **Availability:** the core pattern works on every 2026.1.x server: `POST /api/models/{model}/_chat`, its automatic grant to every App, and `system` + `dynamicSystem` all shipped in **2026.1.0**. Attaching other Apps' `mcp/` tools with `appIds` (and the tool-approval flow they bring) needs **2026.1.4+**. Below that the `_chat` validator strips unknown keys, so `appIds` is dropped silently and its tools never appear. Detect it with `window.__INFORMER__.platform` (absent below 2026.1.4), and fall back to a client tool that calls one of your own routes, which reaches the other App through a `target: app` dependency slot. Recall over past chats and multi-tab sync ([Persisting the conversation](#persisting-the-conversation)) lean on 2026.1.4 features and carry their own tags. **2026.2.0+** (I5-13536): attached Apps' skills arrive as `getInstructions` topics, and `elicitation` on `_chat` plus `POST /api/apps/{id}/tools/{name}/_answer` let an attached tool ask the person mid-call ([Tools that ask the person](#tools-that-ask-the-person)); older servers strip `elicitation`, so such a tool fails there as it does for a page that omits it. **2027.1.0+** (I5-13897): the server pauses a request that reaches its spending limit or keeps repeating one failing call, and `resume` on `_chat` continues it ([Paused requests](#paused-requests)). Older servers never pause and strip `resume`, so the handling is safe to ship everywhere and needs no detection. **Legacy:** `__INFORMER__.openChat()`, `showCopilot()` and `registerTool()` still drive Informer GO's docked copilot sidebar through 2026.2.0. Don't add new uses; replace them with the embedded pattern ([Moving off the GO sidebar calls](#moving-off-the-go-sidebar-calls)).

An embedded copilot is a chat the App builds into its own UI and streams from Informer's model endpoint. It looks like the rest of the App, sees exactly what the user is looking at, acts through the App's own routes, and works wherever the App runs: a browser tab, the App's own origin, an installed PWA, or inside Informer GO. Nothing about it depends on a host page beside the App.

Each rule below prevents a failure a copilot otherwise ships with.

## The shape of an embedded copilot

1. **The browser streams the turn** from `POST /api/models/{model}/_chat`. Every App may call it: `_chat`, `_completion` and `_object` are granted automatically (as the viewing user), so they need no `access.apis` entry. Listing them anyway is fine if you want the surface explicit.
2. **A static `system` prompt** describes the copilot's job and voice. **A per-turn `dynamicSystem`** carries what the user is looking at right now, assembled by one of the App's own routes just before each turn.
3. **Client tools** are the App's actions: the model asks for one, the page runs it (usually by calling an App route), and the SDK sends the next step on its own, capped per turn.
4. **Server tools** come from Informer: built-in `functions`, `toolkitIds`, and other Apps' `mcp/` tools via `appIds`.
5. **The transcript is the App's data.** Store the AI SDK UIMessages as-is in the App's workspace, through its own routes.

Call everything root-relative: `fetch('/api/…')`. The same build is served from the App's origin, from `/api/apps/{id}/view/…` and inside GO, and the session already carries the App's identity. An absolute URL to the Informer host's view prefix is refused in origin mode on any server, whose CSP is `connect-src 'self'`.

## The transport (React)

Use the AI SDK: `ai` for the transport and helpers, `@ai-sdk/react` for `useChat`. Do not hand-roll the SSE parser in a React App. The endpoint speaks the AI SDK UI message stream, and `useChat` handles text, reasoning, tool parts and approvals for you.

```tsx
import { useMemo, useRef } from 'react';
import { useChat } from '@ai-sdk/react';
import {
    DefaultChatTransport,
    lastAssistantMessageIsCompleteWithToolCalls,
    lastAssistantMessageIsCompleteWithApprovalResponses
} from 'ai';

const MAX_AUTO_SENDS = 6;   // automatic continuations per user turn

export function useCopilot({ model, system, getContext }) {
    // Everything that may change between turns is read through a ref.
    const live = useRef({ model, system, getContext });
    live.current = { model, system, getContext };
    const autoSends = useRef(0);
    const resumeNext = useRef(false);   // set by resume(); the next post reads and clears it
    const addToolOutputRef = useRef(null);

    // Built once, so its closures see only the first render: read the live values from `live`.
    const transport = useMemo(() => new DefaultChatTransport({
        api: `/api/models/${model}/_chat`,
        prepareSendMessagesRequest: async ({ messages, trigger, messageId, id }) => {
            const { model, system, getContext } = live.current;
            const resuming = resumeNext.current;
            resumeNext.current = false;
            // Per-turn context is a nicety: if it fails, the turn still goes.
            const ctx = await getContext(messages).catch(() => null);
            return {
                api: `/api/models/${model}/_chat`,
                body: {
                    id, messages, trigger, messageId,
                    system,
                    dynamicSystem: ctx?.dynamicSystem || undefined,
                    tools: CLIENT_TOOLS,
                    outputSize: 'medium',
                    resume: resuming || undefined   // only the one post resume() makes, on the person's click
                }
            };
        }
    }), []);  // eslint-disable-line react-hooks/exhaustive-deps

    const chat = useChat({
        transport,
        experimental_throttle: 50,   // tokens arrive faster than frames; without this every token re-renders the tree. A bare `throttle` is ignored.
        sendAutomaticallyWhen: (o) => {
            // A hard ceiling: a tool loop that never settles must not bill a request every few seconds.
            if (autoSends.current >= MAX_AUTO_SENDS) return false;
            if (waitsOnPerson(o.messages.at(-1))) return false;   // the person continues it, never the page
            const go = lastAssistantMessageIsCompleteWithToolCalls(o) || lastAssistantMessageIsCompleteWithApprovalResponses(o);
            if (go) autoSends.current += 1;
            return go;
        },
        async onToolCall({ toolCall }) {
            const output = await runClientTool(toolCall);   // see Client tools
            if (output === undefined) return;               // a server tool: not ours to answer
            addToolOutputRef.current?.({ tool: toolCall.toolName, toolCallId: toolCall.toolCallId, output });
        }
    });
    // onToolCall is defined before `chat` exists, so it reaches addToolOutput through a ref.
    addToolOutputRef.current = chat.addToolOutput;

    // Busy spans the gap between tool steps: after a tool answers, the SDK sends the
    // next request by itself, and treating that beat as "done" makes UI flash in and out.
    const continuing = chat.status === 'ready' && chat.messages.length > 0 && !waitsOnPerson(chat.messages.at(-1)) &&
        (lastAssistantMessageIsCompleteWithToolCalls({ messages: chat.messages }) ||
         lastAssistantMessageIsCompleteWithApprovalResponses({ messages: chat.messages }));
    const busy = chat.status === 'submitted' || chat.status === 'streaming' || continuing;

    const send = (text) => {
        autoSends.current = 0;   // reset the ceiling on every user turn (and on approvals and edits)
        chat.sendMessage({ parts: [{ type: 'text', text }] });
    };

    // Continue on a paused request: posts the same messages again, adding none. The mark is a ref and not
    // sendMessage's `body`, which the SDK repeats on every post it then makes by itself.
    const resume = () => {
        autoSends.current = 0;
        resumeNext.current = true;
        chat.clearError();
        chat.sendMessage();
    };

    // What the reply waits on, once its turn is over: the old finishReason stays on it until the next turn starts.
    const last = chat.messages.at(-1);
    const paused = chat.status === 'error' ? isPauseRefusal(chat.error) : chat.status === 'ready' && isPaused(last);
    const cutOff = chat.status === 'ready' && isCutOff(last);

    return { ...chat, busy, send, resume, paused, cutOff };
}

const isPaused = (m) => ['spend-limit', 'repeated-failure'].includes(m?.metadata?.finishReason);
const isCutOff = (m) => m?.metadata?.finishReason === 'length';   // see Cut-off replies
const waitsOnPerson = (m) => isPaused(m) || isCutOff(m);

// The server's refusal of a paused request's next post; see Paused requests
function isPauseRefusal(err) {
    try { return JSON.parse(err?.message)?.data?.code === 'CHAT_PAUSED'; } catch { return false; }
}
```

Two more rules:

- **Stop is `chat.stop()`**: wire it to a Stop button, to Escape while busy, and to leaving the screen.
- **Do not wrap the App in `<StrictMode>`.** It double-mounts the transport (and any channel subscription) in development.

A vanilla (no-build) App has no `useChat`. Read the stream directly and run the tool loop yourself; see [Reading the stream without the AI SDK](#reading-the-stream-without-the-ai-sdk).

## The `_chat` request body

| Field | Type | Notes |
|---|---|---|
| `messages` | `UIMessage[]` | **Required.** AI SDK UIMessages: `{ id, role, parts: [...] }`. Not the OpenAI `{ role, content }` shape, and no `system` role inside the array. |
| `system` | `string` | The static prompt: the copilot's job, voice and rules. Keep it stable from turn to turn so the provider can cache it. |
| `dynamicSystem` | `string` | Per-turn context: what is on screen, the user's name and timezone, "Now: …", a summary of earlier turns. |
| `tools` | `object` | Client tools, **an object keyed by tool name**, each `{ description, inputSchema }` (JSON Schema). The server does not run these: the call streams to the page. The OpenAI array shape is rejected with a 400. |
| `functions` | `string[]` | Extra built-in server functions, e.g. `datasetSearch`, `datasetLookupAndSearch`, `datasourceSqlTables`, `datasourceSqlColumns`. The server runs them. Six are always on without listing them ([Server tools](#server-tools)). |
| `toolkitIds` | `string[]` | Toolkits whose tools the server runs. |
| `appIds` | `string[]` | **2026.1.4+.** Apps (uuid or `owner:slug`) whose `mcp/` tools the server runs as the user; unreadable ids add nothing. These tools can require approval ([Approvals](#approvals)). **2026.2.0+:** the Apps' [skills](skills.md) join too, as `getInstructions` topics named `<ownerId:slug>/<skill>`, limited to the ones the user's roles allow. |
| `elicitation` | `object` | **2026.2.0+.** The questions this page can show when an attached App's tool [asks one](#tools-that-ask-the-person): `{ form: {} }`, `{ url: {} }`, or both; `{}` means forms only. Omitted, a tool that asks fails with an error naming its question. |
| `webSearch` | `boolean` | Let the model search the web. |
| `outputSize` | `string` | `small` / `medium` (default) / `large`. Caps reply length. |
| `maxSteps` | `number` | Server-side tool rounds per request (default 20). With client tools the loop runs in the browser instead, through `sendAutomaticallyWhen`. |
| `resume` | `boolean` | **2027.1.0+.** The person chose to continue a [paused request](#paused-requests); its spending starts over. Never send it from code on its own. |

The server adds an `aiProgressMessage` parameter to every tool. The model fills it with a short "what I'm doing" line; show it on the tool card while the tool runs.

## System prompt and per-turn context

Split the prompt in two. `system` never changes within a conversation. `dynamicSystem` is rebuilt for every turn by one of the App's own routes, so it always reflects the current state.

```js
// server/copilot/context.js — POST /api/_server/copilot/context  { screen }
export async function POST({ request, query }) {
    const user = request.user;
    if (!user) return { status: 401, body: { error: 'No user' } };
    const blocks = [];
    // What the user is looking at, as the App knows it. describeScreen is yours:
    // look the record or view up here rather than trusting a large blob from the page.
    const view = await describeScreen(query, request.body?.screen);
    if (view) blocks.push(`What the user is looking at:\n${view}`);
    blocks.push(`Now: ${new Date().toISOString()}${user.timezone ? ` (user timezone ${user.timezone})` : ''}. The person's name is ${user.displayName || user.username}.`);
    return { dynamicSystem: blocks.join('\n\n') };
}
```

On the page, `getContext` posts the current screen state and returns that object. A copilot with memory adds the remembered facts and a summary of earlier turns to the same string.

## Client tools (App actions)

A client tool is how the copilot does something in the App: filter a view, open a record, draft a change. Define it once, send it on every turn, run it in `onToolCall`.

```ts
export const CLIENT_TOOLS = {
    findOrders: {
        description: 'Find orders matching a customer name or order number. Use before answering any question about a specific order.',
        inputSchema: {
            type: 'object',
            properties: { q: { type: 'string', description: 'Customer name or order number' } },
            required: ['q']
        }
    },
    openOrder: {
        description: 'Open an order in the app so the user can see it.',
        inputSchema: { type: 'object', properties: { id: { type: 'string' } }, required: ['id'] }
    }
};

async function runClientTool({ toolName, input }) {
    try {
        if (toolName === 'findOrders') {
            // The App's own route does the data work: it reads dependencies through
            // typed slots (context.<slot>), never raw platform endpoints from the page.
            const res = await fetch('/api/_server/orders/search', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ q: input.q })
            });
            return res.ok ? { orders: await res.json() } : { error: `Search failed (${res.status})` };
        }
        if (toolName === 'openOrder') {
            navigate(`/orders/${input.id}`);
            return { opened: true };
        }
    } catch (e) {
        return { error: e.message };   // return errors as data, never throw: the loop must continue
    }
    return undefined;                  // not a client tool
}
```

- **Return `{ error }` instead of throwing.** A thrown error stalls the turn; an error as output lets the model recover or explain.
- **A tool can be presentational.** A `chart` tool can return `{ rendered: true }` and let the message render the chart from the tool part's `input`.
- **Keep the ceiling.** Six automatic continuations per user turn. Reset it on each user send, approval and edit.

## Server tools

Put Informer's own capabilities on the server side of the call: `functions` for built-ins, `toolkitIds` for toolkits, and **2026.1.4+** `appIds` for other Apps' `mcp/` tools. The server runs them and streams their parts back. `onToolCall` still fires for them; return `undefined` so the page doesn't answer a call that isn't its own.

Every `_chat` also carries six built-ins you never list: `pushNotification`, `email`, `createDownload`, `searchMemory`, `evaluateMath` and `searchResources`. `onToolCall` sees those calls too. The tenant's copilot instructions from AI settings (`aiSettings.copilot.instructions`) are prepended to your `system`, so write `system` to sit under them.

A server tool that fails still arrives as `output-available`, with `output: { error, statusCode?, code? }`. Check `output.error` before painting the card as a success.

App tool names arrive as `app_<owner>_<slug>_<tool>_<hash>`, folded to `[A-Za-z0-9_-]` and truncated, so they can't be split back into their pieces and say nothing about read or write. Treat them as opaque: label the card from `input.aiProgressMessage` and the attached App's name.

### Approvals

An App's `mcp/` tool runs as the user, so unless it declares `export const needsApproval = false` the server stops and asks: on the first call in a conversation by default, on every call with `export const needsApproval = true` (`mcp.md`). The stream then carries the tool part in state `approval-requested` with `part.approval.id`, and the turn waits.

```ts
// On the tool card's buttons:
chat.addToolApprovalResponse({ id: part.approval.id, approved: true });
chat.addToolApprovalResponse({ id: part.approval.id, approved: false, reason: 'The user declined' });
```

`lastAssistantMessageIsCompleteWithApprovalResponses` then sends the next request, which is why it sits in `sendAutomaticallyWhen`. On the card, show the intent first (`input.aiProgressMessage`), then the arguments as labelled values, with the raw call behind a Details toggle. If the App keeps standing answers ("always allow"), apply them in an effect the moment a request appears, and paint an auto-approved card as running from its first frame so no prompt flashes.

### Tools that ask the person

**2026.2.0+.** An attached App's `mcp/` tool can stop mid-call to ask the person for something (`ask()` / `askUrl()`, `mcp.md`). Send `elicitation` on every `_chat` request to say the page can show such questions; without it the tool fails with an error naming the question. With it, the tool's output **is** the question and the server ends the turn at that step (only a question from that tool's own call ends it; output of the same shape from anything else is plain output).

**Only the person is asked.** The server honors `elicitation` only when the page's viewer is signed in as themselves. A page reached through a **share link** acts as the link's creator, and a `_chat` from the App's **server code** or an **App API key** acts for the person without them: for those, the tool fails just as if `elicitation` were missing. Give such a tool its values in `args` instead.

```ts
// tool part, state 'output-available'
output: {
    inputRequired: {
        inputRequests: { 'ask-1': { method: 'elicitation/create', params: { mode: 'form', message, requestedSchema } } },
        requestState                       // signed; good for 15 minutes
    },
    app, tool,                             // the App id and mcp/ tool name to answer
    note                                   // tells the model the tool is waiting on the person
}
// a URL question has params: { mode: 'url', message, url }
```

Show the question on the tool card (a form built from `requestedSchema`, or the page to open), then post the answer to that App's `_answer` route and put its `output` **in place of the question**: either the next question, in the same shape, or the finished call, `{ result, asked, note }`, which tells the model the result came from the person's answers. Continue the turn only once no question is waiting:

```ts
const waitingOnPerson = ({ messages }) =>
    messages.at(-1)?.role === 'assistant' && messages.at(-1).parts.some(p => p.output?.inputRequired);

// in useChat({ ... }): never continue while a question is on screen
sendAutomaticallyWhen: (o) => {
    if (waitingOnPerson(o) || autoSends.current >= MAX_AUTO_SENDS) return false;
    // ...as above
},

async function answerQuestion(part, answer) {   // answer: { action: 'accept', content } | { action: 'accept' } | { action: 'decline' | 'cancel' }
    const { app, tool, inputRequired } = part.output;
    const res = await fetch(`/api/apps/${app}/tools/${encodeURIComponent(tool)}/_answer`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        // args: the part's input exactly as the chat called the tool, aiProgressMessage included
        body: JSON.stringify({ args: part.input, requestState: inputRequired.requestState, answer })
    });
    const body = await res.json().catch(() => ({}));
    const output = res.ok ? (body.output ?? { error: body.error }) : { error: body.message || `Answer failed (${res.status})` };
    chat.setMessages(msgs => msgs.map(m => ({
        ...m,
        parts: m.parts.map(p => (p.toolCallId === part.toolCallId ? { ...p, output } : p))
    })));
    if (!output.inputRequired) { autoSends.current = 0; chat.sendMessage(); }   // no message: continue with the current ones
}
```

- **The page needs an `access.apis` entry** for the route: only `_chat`, `_completion` and `_object` are granted automatically. It runs as the viewing user by default, which it must: the `requestState` is bound to the person who was asked.

  ```yaml
  access:
    apis:
      - POST /api/apps/*/tools/*/_answer
  ```
- **Send `args` unchanged.** The state is bound to the person, App, tool, the call's arguments and the channel the question came through (a question asked on this App's page is answered from this App's page), and the chat's arguments include the `aiProgressMessage` the server adds to every tool. Anything else answers `400` *The requestState belongs to another tool call*; an expired or altered state answers `400` *Invalid or expired requestState*, and the fix is to call the tool again. `404` means the App isn't shared with the user or the tool isn't one of its `mcp/` tools.
- **Each state answers once.** Send it a second time (a double click, a retry after a lost response) and it answers `409` *This question was already answered: answer the question it led to, or call the tool again.* Disable the form once it is sent; if the response never came, call the tool again rather than resend.
- **Answer from the page, as the viewer.** An answer sent by the App's server code or an App API key answers `403` *Only the person can answer a tool's question; an App cannot answer for them*.
- **The answer carries the call's approval.** A tool that needed approval was approved before it asked; answering does not ask again.
- **A tool that fails after the answer** comes back as `{ error }`, which goes in place of the question like any other output.
- **An answer that doesn't fit the form** (a missing required field, a wrong type, a choice the form doesn't offer, a string not in its `format`) comes back as the same question again, with a new `requestState`.
- **The answered runs may ask only what the first request declared.** A page that sent `{ form: {} }` gets an error, not a URL question, later in the same call.
- **The question is not the end of the conversation.** A reload mid-question restores a part whose `output` still holds `inputRequired`: show the question again, or, past 15 minutes, a card saying it expired, and let the user ask again.

## Rendering the reply

Streaming markdown looks broken unless the page manages it. The rules:

- **Throttle** `useChat` at 50 ms with `experimental_throttle` (the only spelling `@ai-sdk/react` 3 reads). **Memoise** each message on its message object and streaming flag.
- **Render per block**, one sanitized HTML string per top-level block (DOMPurify; links limited to http(s)/mailto with `target=_blank rel=noopener`).
- **Pace only the live last block.** The reveal runs on its own clock, releasing whole sentences or lines while the stream is live, with a short stall fallback. Text before a tool call is not paced: it may never end in a sentence break and would sit held back for the whole turn. On a hidden tab, show everything at once, since browsers starve `requestAnimationFrame` there.
- **Memoise on the text being rendered, not the text received.** Close unbalanced `**`, `*` and backticks in the last paragraph, and keep single-paragraph list items tight so items already on screen don't reflow.
- **Fade new words by colour, not opacity.** Opacity re-rasterises glyphs and nudges them.
- **Highlight code and typeset maths only once a block has settled.**
- **Merge consecutive text parts.** The stream splits text around tool calls and citations; those seams are not paragraph breaks.
- **Give each tool card and status line one root element for its whole life**, and the same size in every state. "Thinking…" and the reply's first line share one row height, so nothing jumps.
- **Park the sent prompt at the top of the view** and let the reply grow under it. Scroll by gliding, not jumping, and follow the bottom only while busy and pinned there.

## Errors and session loss

Show `chat.error` inline with a retry that regenerates the turn, and say what went wrong in plain words:

```ts
// useChat puts the refusal's JSON body ({ statusCode, error, message, data? }) in err.message;
// the vanilla reader below sets err.status instead.
function statusOf(err) {
    if (err?.status) return err.status;
    try { return JSON.parse(err?.message)?.statusCode; } catch { return undefined; }
}
function describe(err) {
    const status = statusOf(err);
    const m = String(err?.message || err);
    if (status === 402 || /budget|credit/i.test(m)) return 'This copilot is out of AI budget for now. An admin can raise it under AI settings.';
    if (status === 401) return "You're signed out. Sign in again to keep going.";
    if (status === 403) return "AI isn't enabled for your account. Ask an admin to turn it on.";
    if (status === 400 && /AI is not enabled/i.test(m)) return 'AI is turned off on this Informer.';
    if (/Failed to fetch|network/i.test(m)) return 'Lost the connection while answering.';
    return 'Something went wrong answering that.';
}
// "Try again":
chat.clearError(); chat.regenerate();
```

### Paused requests

**2027.1.0+** (I5-13897). A request is one user message and everything the chat does to answer it, the page's automatic continuations included. The server pauses one that reaches the tenant's spending limit per chat request (Administration > AI > Allowances), or whose model makes the same failing call five times in a row. The page learns of it in two places:

- A turn the server stops between model calls, after tools it ran itself, ends with `finishReason` `spend-limit` or `repeated-failure` in the reply's `metadata` (`messageMetadata` on the `finish` event).
- A turn that ends on the page's own tools finishes as usual, and the pause arrives on the next post. Any post of a paused request is refused with a **409** whose body carries `data.code` `CHAT_PAUSED` and `data.reason`, the same two values.

Show a line such as "Paused: this request reached its spending limit." with a **Continue** button, for either one. The hook above answers both as `paused`, and `resume()` is the button's action.

- **Only a click sends `resume`, and only on one post.** It starts the spending over and lets a repeated failure go on, so a page that sends it by itself, or on the automatic posts after the click, is the runaway chat the limit exists to stop.
- **Don't offer Try again here.** It drops the finished work. After a spending pause it is refused as well, since the same words sent again stay part of the paused request for up to six hours; after a repeated failure it goes through and starts the work over. A message with other words starts a new request.
- **Give every message an `id`** (`useChat` does). The server knows an unsaved chat by its first message's id; without one the limit holds only within a single post.

### Cut-off replies

**2027.1.0+** (I5-13891). A reply that reaches the model's output limit ends with `finishReason` `length` in its `metadata`. A tool call it was still writing never ran, nor did a complete one in the same step whose tool runs on the server. The server fails each (`tool-output-error`) just before the `finish` event.

- **The page never goes on by itself**, even when every call has its answer: the next reply can reach the same limit, again and again. `waitsOnPerson` in the hook above holds it.
- **Continue is a new message.** Show "This reply reached its output limit before it finished." with a **Continue** button that calls `send('Continue')`; the hook answers `cutOff` for it. `resume()` is for a paused request: it posts the reply back as the last message, and a model can refuse a chat that ends on its own words.

### Session loss

A session can end mid-use, and every request then fails quietly one by one. Route every App fetch through one helper that fires a single signed-out event on a 401, and show one "You're signed out" screen with a Sign in action. To probe whether the session is still alive, fetch an App route with `redirect: 'manual'`: an ended session answers with a redirect to sign in, and `manual` turns that into a plain failed response instead of a CORS error. An installed PWA also needs its service worker to serve the cached shell on an off-origin redirect, or the standalone window goes blank.

## Persisting the conversation

The wire format is the storage format: store each UIMessage's `parts` as JSONB, keyed by the id the page minted.

```sql
-- migrations/001-conversations.sql
CREATE TABLE conversations (
    id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    owner text NOT NULL,
    title text,
    created_at timestamptz NOT NULL DEFAULT now(),
    updated_at timestamptz NOT NULL DEFAULT now()
);
CREATE TABLE messages (
    conversation_id uuid NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    id text NOT NULL,           -- the UIMessage id minted on the page
    seq int NOT NULL,           -- 1-based position in the transcript
    role text NOT NULL,
    parts jsonb NOT NULL,       -- UIMessage parts, as sent
    PRIMARY KEY (conversation_id, id)
);
```

- **The page saves the whole array** with one `PUT /api/_server/conversations/:id/messages`: once when the user sends (so a reload mid-stream keeps the turn) and again in `useChat`'s `onFinish`, including aborts and errors.
- **The route replaces the transcript**: delete rows not in the list (this covers edit-and-resend), upsert the rest, and only rewrite a row whose parts actually changed.
- **Respond first, then work.** `await respond({ ok: true })`, then title the conversation, summarise it, or index it in the same handler; give the route `export const config = { timeout: 120000 }`. Make the title write race-safe: `UPDATE … SET title = $2 WHERE id = $1 AND title IS NULL`.
- **Create the conversation row alongside the first turn**, not before it, and have `prepareSendMessagesRequest` await it. The prompt then appears the instant the user sends.

When the copilot needs more than a transcript:

- **Memory across conversations.** After a settled turn with at least four new messages, one `_object` call proposes facts to add or update, capped at two new ones. Most conversations teach nothing durable, so an empty answer is normal. Filter what comes back in code too (drop activity logs, ticket ids and anything long): a prompt alone will not hold that line. Keep a watermark of the last message already mined.
- **Silent compaction.** Past roughly 160k characters of text, summarise all but the most recent 14 messages with one `_object` call, folding in any earlier summary. Store the summary and the position it covers; send the summary in `dynamicSystem` and drop the covered messages from `_chat`. Never show the summary to the user.
- **Recall over past chats (2026.1.4+).** Declare `embeddings/` for messages and search them by vector, falling back to Postgres full-text search when `platform?.capabilities?.embeddings` is off. Gate the pgvector migration with `-- requires: embeddings` so it is skipped rather than failing where the extension is absent. Below 2026.1.4 that line is a plain SQL comment and the migration fails, and `platform` is absent, so ship full-text search alone there.
- **Multi-tab sync (2026.1.4+).** Broadcast changes on `@user/<username>` channels and invalidate the matching queries. Channels exist only in origin mode, so gate on `platform?.originMode`. Tag every write with a per-tab id so a tab ignores its own echo, and adopt a transcript another tab changed only while this one is idle.

## Calling the model from a server route

Use `_object` from `server/` handlers. It answers with buffered JSON, so it behaves the same in production and under the Vite plugin's `fetch` emulation, which mis-parses a `text/event-stream` body. Never consume a stream in a route. Use the bag's `fetch` with a path relative to the API root:

```js
// server/_lib/ai.js
export async function generateObject(fetch, { prompt, schema, outputSize = 'small', model = 'go_everyday' }) {
    const res = await fetch(`models/${model}/_object`, {
        method: 'POST',
        body: { messages: [{ role: 'user', parts: [{ type: 'text', text: prompt }] }], schema, outputSize }
    });
    if (res.status !== 200) throw new Error(`_object failed (${res.status})`);
    return res.body;   // the object itself, unwrapped
}
```

Models drift from schemas, so normalise the output before using it ([Defensive parsing](#defensive-parsing-for-_object)). The call is metered to the App.

The automatic grant runs `_object` as the viewing user. **2026.2.0+:** a session with no Informer user (a public route, an App-account sign-in) gets a 403 from it instead. To call the model there, declare the entry yourself and run it as the App owner:

```yaml
access:
  apis:
    - { method: POST, url: /api/models/*/_object, runAs: owner }
```

## Streaming in production

`appProxyStreaming` is off by default, so replies arrive whole through the App proxy when the model finishes. Always build the paced reveal (see [Rendering the reply](#rendering-the-reply)); it keeps a whole reply looking smooth. In local dev the Vite plugin sends `/api` straight to the server, so replies always stream there.

## Choosing a model

`go_everyday` is a sound default slug. For a picker, list `GET /api/chat-models` (it answers a HAL collection: read `_embedded['inf:model']`, and accept a bare array too) rather than hard-coding tiers. `GET /api/ai-budget` reports whether AI is configured and the user's monthly credit use against their cap (`monthly.percentUsed`, `monthly.resetsAt`), which lets the App warn before a 402. Both need `access.apis` entries: they are not auto-granted.

## Endpoint reference

Three endpoints, all granted to every App:

| Endpoint | Response | Tools | Use |
|---|---|---|---|
| `_chat` | UI message stream (SSE) | Client and server tools | The copilot |
| `_completion` | UI message stream (SSE) | None | One-shot text |
| `_object` | JSON | None | Structured output; the one to use from routes |

### Message and tool formats

Messages are AI SDK UIMessages with a `parts` array. Do not send the OpenAI shape, and do not put a system message in the array:

```js
// CORRECT
messages: [{ id: 'm1', role: 'user', parts: [{ type: 'text', text: 'Why did Q4 spike?' }] }]
// WRONG — OpenAI content string (validates, then fails deep inside the server)
messages: [{ role: 'user', content: 'Why did Q4 spike?' }]
```

Assistant messages carry tool parts typed `tool-<toolName>`, with `toolCallId`, `state`, `input` and, once answered, `output`. Send prior assistant messages back exactly as they came.

`tools` is an object keyed by name. The OpenAI array (`[{ type: 'function', function: {...} }]`) is rejected with a 400.

### Reading the stream without the AI SDK

The stream is `text/event-stream` with CRLF framing: events are separated by `\r\n\r\n`, each has an `id:` line and a `data:` line of JSON with a `type`. There is no `[DONE]` sentinel; the stream ends when the body closes.

| `type` | Meaning | Fields |
|---|---|---|
| `text-delta` | Text chunk | `delta` |
| `tool-input-available` | A tool call is ready | `toolCallId`, `toolName`, `input` |
| `tool-input-error` | The model's call didn't fit the tool's schema; a `tool-output-error` follows | `toolCallId`, `toolName`, `input`, `errorText` |
| `tool-output-available` | A server tool returned, including one that failed inside its handler: `output` is then `{ error, statusCode?, code? }` | `toolCallId`, `output` |
| `tool-output-error` | The call never reached a handler (after `tool-input-error`, or in a [cut-off reply](#cut-off-replies)) | `toolCallId`, `errorText` |
| `tool-approval-request` | A server tool needs approval | `approvalId`, `toolCallId` |
| `finish-step` / `finish` | A step / the stream ended | `finish`: `messageMetadata.finishReason`, `spend-limit` or `repeated-failure` on a [paused request](#paused-requests), `length` on a [cut-off reply](#cut-off-replies) (**2027.1.0+**) |
| `error` | Stream error | `errorText` |

A vanilla App runs the tool loop itself. `tool-input-available` fires for every valid tool call, including the ones the server runs (`functions`, `toolkitIds`, `appIds`), which are followed by their own `tool-output-available`. A call with malformed input arrives as `tool-input-error` instead, followed by `tool-output-error`. After the stream ends, append the assistant message with **every** call as a `tool-<name>` part: state `output-available` with the output (the server's for its tools, yours for yours), or state `output-error` with `errorText` for a call that errored, so the model sees the failure instead of an empty result. Run only your own tools, and post again if you ran any. Keep the same six-step ceiling.

Four things the reader has to handle that `useChat` handles for you:

- **A refusal is JSON, not a stream.** Check `res.ok` before reading; a 4xx/5xx body is `{ statusCode, error, message, data? }`. Keep the status on the error, so the page can say "out of AI budget" for a 402, "signed out" for a 401, or "AI isn't enabled for your account" for a 403 (see [Errors and session loss](#errors-and-session-loss)). Keep `data.code` too: a 409 with `CHAT_PAUSED` gets Continue, which posts the same `messages` with `resume: true` ([Paused requests](#paused-requests)).
- **Stop has to abort the request.** Pass an `AbortController`'s `signal` to `fetch`; aborting ends the read with an `AbortError`. Keep the text that already arrived as the reply rather than discarding it. A Stop before the response arrives rejects `fetch` itself with `AbortError`; treat that as a stop too, not an error.
- **A reply can wait on the person.** The `finish` event says so in `messageMetadata.finishReason`. A [paused](#paused-requests) one keeps its finished work, and Continue posts the same `messages` with `resume: true`. A [cut-off](#cut-off-replies) one ends the loop, whatever ran, and Continue is a new message.
- **An `error` event can arrive mid-stream,** after text has already been shown. Surface it where the reply was going, and offer Try again.

```js
// Reads one _chat response. Resolves with what arrived; on Stop (an aborted
// signal) it resolves with the partial text and `aborted: true` instead of throwing.
async function readStream(res, onText) {
    const reader = res.body.getReader();
    const decoder = new TextDecoder();
    let buffer = '', text = '', finishReason;
    const calls = [], serverOutputs = {}, serverErrors = {};
    try {
        while (true) {
            const { done, value } = await reader.read();
            if (done) break;
            buffer += decoder.decode(value, { stream: true });
            let cut;
            while ((cut = buffer.search(/\r?\n\r?\n/)) >= 0) {
                const raw = buffer.slice(0, cut);
                buffer = buffer.slice(cut).replace(/^\r?\n\r?\n/, '');
                const data = raw.split(/\r?\n/).filter(l => l.startsWith('data:')).map(l => l.slice(5).trimStart()).join('\n');
                if (!data) continue;
                let e; try { e = JSON.parse(data); } catch { continue; }
                if (e.type === 'text-delta') { text += e.delta; onText(text); }
                else if (e.type === 'tool-input-available' || e.type === 'tool-input-error') calls.push(e);
                else if (e.type === 'tool-output-available') serverOutputs[e.toolCallId] = e.output;
                else if (e.type === 'tool-output-error') serverErrors[e.toolCallId] = e.errorText;
                else if (e.type === 'finish') finishReason = e.messageMetadata?.finishReason;
                else if (e.type === 'error') throw Object.assign(new Error(e.errorText), { text });
            }
        }
    } catch (err) {
        if (err.name === 'AbortError') return { text, calls, serverOutputs, serverErrors, aborted: true };
        throw err;
    }
    return { text, calls, serverOutputs, serverErrors, finishReason, aborted: false };
}

// crypto.randomUUID exists only in a secure context; plain-http servers have none.
const newId = () => globalThis.crypto?.randomUUID?.() ?? Date.now().toString(36) + Math.random().toString(36).slice(2);

const PAUSES = ['spend-limit', 'repeated-failure'];
// A pause is thrown with the messages so far, so the page keeps the finished work for Continue.
const pausedWith = (messages, reason) => Object.assign(new Error('Paused'), { code: 'CHAT_PAUSED', reason, messages });

// `resume` goes on this one post, never on the ones the loop makes after it.
async function turn(messages, onText, signal, step = 0, resume = false) {
    const res = await fetch('/api/models/go_everyday/_chat', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ messages, system: SYSTEM, tools: CLIENT_TOOLS, resume: resume || undefined }),
        signal
    });
    if (!res.ok) {
        // A refusal is JSON ({ statusCode, error, message, data? }), not a stream.
        const body = await res.json().catch(() => null);
        if (body?.data?.code === 'CHAT_PAUSED') throw pausedWith(messages, body.data.reason);
        throw Object.assign(new Error(body?.message || `HTTP ${res.status}`), { status: res.status });
    }
    const { text, calls, serverOutputs, serverErrors, finishReason, aborted } = await readStream(res, onText);
    const parts = text ? [{ type: 'text', text }] : [];
    let ranMine = false;
    for (const c of calls) {
        if (c.toolCallId in serverErrors) {
            parts.push({ type: `tool-${c.toolName}`, toolCallId: c.toolCallId, state: 'output-error', input: c.input, errorText: serverErrors[c.toolCallId] });
            continue;
        }
        const mine = !aborted && Object.hasOwn(CLIENT_TOOLS, c.toolName) && !(c.toolCallId in serverOutputs);
        if (!mine && !(c.toolCallId in serverOutputs)) continue;   // stopped before it ran: leave it out
        const output = mine ? await runClientTool(c) : serverOutputs[c.toolCallId];
        if (mine) ranMine = true;
        parts.push({ type: `tool-${c.toolName}`, toolCallId: c.toolCallId, state: 'output-available', input: c.input, output });
    }
    const next = [...messages, { id: newId(), role: 'assistant', parts, metadata: { finishReason } }];
    if (PAUSES.includes(finishReason)) throw pausedWith(next, finishReason);
    if (finishReason === 'length') return next;   // cut off: the person continues it, never the loop
    if (aborted || !ranMine || step >= 6) return next;   // at most six continuations, as in the React hook
    return turn(next, onText, signal, step + 1);
}

// Wiring: one controller per user turn, so Stop cancels the turn and every step after it.
let controller = null;
async function run(messages, resume = false) {
    controller = new AbortController();
    try {
        history = await turn(messages, renderReply, controller.signal, 0, resume);
        if (history.at(-1).metadata?.finishReason === 'length') {
            showContinue('This reply reached its output limit before it finished.', () => send('Continue'));
        }
    } catch (err) {
        if (err.code === 'CHAT_PAUSED') {
            history = err.messages;
            showContinue(err.reason === 'spend-limit' ? 'Paused: this request reached its spending limit.' : 'Paused: the same step kept failing.', () => run(history, true));
            return;
        }
        // A Stop before the response arrived rejects fetch with AbortError: a stop, not a failure.
        if (err.name !== 'AbortError') showError(err.status, err.message);   // 402 budget; 401 signed out; 403 AI not enabled for this user
    } finally {
        controller = null;
    }
}
const send = (text) => run([...history, { id: newId(), role: 'user', parts: [{ type: 'text', text }] }]);
stopButton.onclick = () => controller?.abort();
```

This loop does not answer approvals. A vanilla App that attaches `appIds` must handle `tool-approval-request`: show the call, then resend with that tool part in state `approval-responded` carrying `approval: { id, approved, reason? }`. Otherwise, attach only Apps whose tools declare `export const needsApproval = false`.

### `_completion`

```js
await fetch('/api/models/go_everyday/_completion', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ prompt: 'One sentence on this trend: ' + JSON.stringify(series) })
});
```

Fields: `prompt` (required) and optional prior `messages`. It does **not** take `outputSize`. The response is the same stream as `_chat`: read `text-delta` events.

### `_object`

```js
const res = await fetch('/api/models/go_everyday/_object', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
        messages: [{ role: 'user', parts: [{ type: 'text', text:
            `Summarise these orders.\n${JSON.stringify(rows)}\n\nRespond with JSON: { "summary": "<text>", "risks": ["<risk>"] }` }] }],
        schema: {
            type: 'object',
            properties: { summary: { type: 'string' }, risks: { type: 'array', items: { type: 'string' } } },
            required: ['summary', 'risks']
        },
        outputSize: 'small'
    })
});
const raw = await res.json();   // the object itself; normalise before use
```

Fields: `messages` and `schema` (both required), and `outputSize`.

### Defensive parsing for `_object`

Models drift from schemas, the smaller tiers most. Expect:

- array fields returned as a bare string (`risks: "text"`);
- array items scattered into top-level keys (`item_1`, `risks_1`, …);
- enum values that are slightly off, and numbers as strings.

Never call `.map()` on a field without checking its type. Normalise first, and repeat the shape as a JSON example in the prompt text, so the model gets two signals:

```js
const asString = (v, max = 400) => (typeof v === 'string' ? v : v == null ? '' : String(v)).trim().slice(0, max);
function asArray(v, raw, key) {
    if (Array.isArray(v)) return v;
    if (typeof v === 'string' && v.trim()) return [v];
    if (raw && typeof raw === 'object') {
        const scattered = Object.keys(raw).filter(k => k.startsWith(`${key}_`) || /^item_\d+$/.test(k)).map(k => raw[k]);
        if (scattered.length) return scattered;
    }
    return [];
}
const result = { summary: asString(raw.summary), risks: asArray(raw.risks, raw, 'risks').map(r => asString(r, 160)) };
```

## Local development

All three endpoints work under `vite dev`: the plugin proxies `/api` to the server with your credentials, and streams live.

## Moving off the GO sidebar calls

| Legacy call | Embedded equivalent |
|---|---|
| `registerTool({ name, description, schema, handler })` | A client tool: put `{ description, inputSchema }` in the `_chat` body's `tools` object, run it in `useChat`'s `onToolCall`, answer with `addToolOutput` ([Client tools](#client-tools-app-actions)). The handler usually becomes a call to one of the App's own `server/` routes. |
| `openChat({ prompt, context, instructions })` | Open the App's own copilot panel and send `prompt` as the first user turn. Put `context` in a text part of that turn and `instructions` in `dynamicSystem` for that turn only. |
| `showCopilot()` | The App's own button or shortcut that opens its panel. |

Tools registered with `registerTool()` reach only GO's sidebar; the embedded copilot sees only the tools in its own `_chat` body, so move them together.
