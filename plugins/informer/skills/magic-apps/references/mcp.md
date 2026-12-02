# MCP — exposing an app's tools to outside AI clients

> **Load this reference when:** outside AI clients (Claude, Claude Code, ChatGPT, Cursor) should call the app's tools; writing anything under `mcp/`; a tool that must ask the person for something mid-call (`ask()` / `askUrl()`, MCP elicitation); `export const needsApproval`; connecting a client (`claude mcp add`, pasting the address into Claude or ChatGPT, client metadata documents, dynamic client registration, the tenant switch); "can't connect", "This application can't sign in here"; curl-testing the endpoint under MCP 2026-07-28 or 2025-11-25.
>
> **Not in this file:** skills under `mcp/skills/` — see `skills.md`; a copilot's side of a tool that asks (`elicitation` on `_chat`, `_answer`) — see `copilot.md`; `cli/` commands, the same file contract for a terminal — see `cli.md`; the rest of the handler bag — see `server-routes.md`. The App's own OAuth server, for applications that call the App's API, is a separate door with its own switch; MCP clients never use it.
>
> **Availability:** the `mcp/` folder and the per-app endpoint are on every server from **2026.1.1** (I5-12809). Informer's chat attaches an app's tools from 2026.1.1; `export const needsApproval` and `appIds` on a copilot's `_chat` need **2026.1.4+**. **2026.2.0+** (I5-12847): the endpoint also speaks MCP 2026-07-28, and clients may introduce themselves with a client metadata document; older servers speak 2025-era MCP only and offer registration only. **2026.2.0+** (I5-13536): tools that ask (`ask` / `askUrl`) and skills. On older servers `ask` is not in the bag at all, so a handler that calls it fails there with a TypeError; check `typeof ask === 'function'` if the app targets both. `npm run dev` has no MCP endpoint of its own: the dev proxy forwards `/api/apps/<id>/mcp` to the deployed app.

An app with an `mcp/` directory is an MCP server. External clients (Claude, Claude Code, ChatGPT, Cursor) connect to a per-app endpoint, the user signs in through Informer, and the client can call the app's exposed tools and load its [skills](skills.md).

```
my-app/
  mcp/
    find_order.js       → tool "find_order", callable by MCP clients
    orders/lookup.js    → tool "orders_lookup" (nested → underscore, same as tools/)
    skills/refunds/     → skill "refunds" (a folder holding SKILL.md; nothing in it is a tool) — skills.md
  tools/
    update_status.js    → tool "update_status", agents only
```

Deploy scans both directories, so `npm run deploy` is all it takes. No manifest block, no flag: **the folder is the declaration.**

The same file contract serves a third caller: `cli/` commands, which a person runs from their terminal with `inf` (**2026.2.0+**). A handler re-exported from `cli/` serves both, branching on `run.trigger` (`'mcp'` or `'cli'`) where they differ — see `cli.md`.

## The one rule: which folder

`mcp/` and `tools/` share the same file contract (`description`, `schema`, `handler`), the same sandbox, and the same service bag. The only difference is who may call them, and that difference is the whole point:

| | `tools/` | `mcp/` |
|---|---|---|
| Who calls it | the app's own agents | any MCP client the app is shared with, **and** the app's agents |
| Who decides when | the agent's `instructions`, written by you | a stranger's model, at a moment you don't control |
| Who decides the arguments | your agent, primed by your instructions | that model, from your `schema` and `description` alone |

An agent tool is safe *because* of its context: `update_status` cancelling the oldest pending order is fine as step 3 of a workflow you wrote. The same tool is a loaded gun when an outside assistant picks the moment and the arguments. Put a tool in `mcp/` when it was **written knowing that**.

Practical consequences:

- **Don't move an agent tool into `mcp/` to "reuse" it.** Re-read it as if a stranger's LLM will call it with surprising arguments. If that reading is fine, move it. If not, write a narrower tool.
- **Beware `emit()` tools.** A tool whose job is to fire an event into your agent pipeline lets an outside client push arbitrary events into your automation. Almost never what you want in `mcp/`.
- **Agents may use `mcp/` tools.** List them in an agent's `tools:` like any other; a tool written for strangers is by construction safe for your own agent. The reverse never happens: nothing in `tools/` is reachable over MCP.
- **One namespace.** The same tool name in both directories fails the deploy with an explicit error. Names are derived identically (path under the directory, `/` → `_`).

## Writing an mcp/ tool

Identical to an agent tool, except you write the `description` and `schema` for a reader with no context:

```javascript
// mcp/find_order.js
export const description =
    'Look up an order by customer name or order number, with its shipment if it has one';

export const schema = {
    type: 'object',
    properties: {
        customer: { type: 'string', description: 'Part of the customer name, e.g. "contoso"' },
        id: { type: 'integer', description: 'The order number, if you have it' },
    },
    additionalProperties: false,
};

export async function handler({ args, query, run }) {
    if (!args.customer && args.id == null) return { error: 'Pass a customer or an id.' };

    const orders = await query(
        `SELECT id, customer, total, status, created_at
           FROM orders
          WHERE ($1::int IS NULL OR id = $1)
            AND ($2::text IS NULL OR customer ILIKE $2)
          ORDER BY created_at DESC LIMIT 20`,
        [args.id ?? null, args.customer ? `%${args.customer}%` : null],
    );
    return { found: orders.length, orders };
}
```

**The description is the API doc.** An agent tool's description can be terse because the agent's `instructions` supply the context ("use check_inventory for each item"). An `mcp/` tool has no instructions anywhere: the description and the schema are the *only* things the calling model sees. Write them like public API docs.

**Return shapes should be self-describing.** `{ found: 0, orders: [], message: 'Nothing matching "eagle rare" is in stock.' }` beats `[]`. The model relays your words to a human.

**Say what you truncated.** Returning `{ returned: 25, totalMatching: 380, ... }` stops a capped list from reading as "that's everything".

**Don't guess for the caller.** When input is ambiguous, hand back candidates and let the model choose:

```javascript
if (matches.length > 1) {
    return { found: false, ambiguous: matches.map(m => ({ id: m.id, name: m.name })),
             message: 'More than one match. Call again with one of these ids.' };
}
```

## Identity: who the tool runs as

An MCP call runs the tool **as the user who signed in**, not as the app owner:

- `context.<slot>` and `fetch` follow each dependency's `runAs`. A slot declared `runAs: user` (the default) resolves to the connected person, so their row level security applies to Datasets, Queries, and Datasources.
- `run.user` is the caller, `run.roles` their [app roles](../SKILL.md#app-roles) from the share (capped by an OAuth grant's or key's roles, as `request.roles` is; in a chat an App started, the roles of whoever reached that App; in another App the chat attaches, a person signed in as themselves, or the owner a `runAs: owner` call acts as, keeps their own roles there, while a share link, App API key, grant or app account holds none), `run.trigger` is `'mcp'`. The same handler serves an agent run (where `run.trigger` is the event) and an MCP call, so branch on `run` if you need to.
- Only people the app is **shared** with can connect at all; to anyone else the endpoint 404s.

**The app's own workspace is not per-caller.** `query()` opens the workspace as the app's Postgres role, exactly as it does for `server/` routes and agent tools. There is no automatic per-user layer on tables your app owns, so **your tool is the access control**. If a caller should only see their own rows, filter for it:

```javascript
export async function handler({ args, query, run }) {
    return await query('SELECT * FROM notes WHERE owner = $1', [run.user.username]);
}
```

That is not an MCP-specific caveat (your `server/` routes have the same property), just the place it matters most: an outside model will ask for everything.

## Asking before a tool runs in chat (2026.1.4+)

`mcp/` tools also reach Informer chats: GO's chat when the app is attached to it, and an embedded copilot that names the app in `_chat`'s `appIds` (`copilot.md`). There the tool runs as the user, and one export decides whether the user is asked first:

```javascript
export const needsApproval = false;   // safe to run unasked
// export const needsApproval = true; // ask before every call
// (omitted)                          // ask on the first call; consent carries for the rest of the conversation
```

- **It must be a `const` boolean literal**, written exactly as `export const needsApproval = …`. An expression, a `let` / `var`, or another export form (`export { needsApproval }`) can't be read at deploy: the deploy warns and stores `true`, so the tool asks every time.
- **`annotations` doesn't count.** MCP hints such as `readOnlyHint` are published to outside clients and never consulted by chat.
- **Outside MCP clients never see it.** They get `annotations` and apply their own confirmation rules.

## Tools that ask the person (2026.2.0+)

A tool can stop to ask the person calling it for something: an amount, a confirmation, a choice, or a visit to a page (another service's sign-in). The bag carries two functions for it:

```javascript
// mcp/post_refund.js
export const description = 'Refund an order. Asks the person how much to refund.';
export const schema = { type: 'object', properties: { order: { type: 'integer' } }, required: ['order'] };

export async function handler({ args, ask, query }) {
    const amount = await ask({
        message: `Refund how much of order ${args.order}?`,
        schema: {
            type: 'object',
            properties: { amount: { type: 'number', minimum: 0, title: 'Amount' } },
            required: ['amount'],
        },
    });
    if (amount.action !== 'accept') return { refunded: false, message: 'The person did not confirm an amount.' };

    // Every ask is above this line: the write below executes once.
    await query('INSERT INTO refunds (order_id, amount) VALUES ($1, $2)', [args.order, amount.content.amount]);
    return { refunded: true, amount: amount.content.amount };
}
```

- **`ask({ message, schema })`** shows a form. `schema` is `type: 'object'` whose properties are flat: strings (optional `format` of `email`, `uri`, `date` or `date-time`, which the server checks: an answer not in that format is asked again; any other `format`, such as `hostname` or `phone`, is refused and fails the call), numbers, integers, booleans, string enums, or an array of string choices (a multi-select) — MCP elicitation's shape. No nested objects.
- **`askUrl({ message, url })`** sends the person to an absolute `http` / `https` page with no user name or password in it.
- **Both resolve to the answer:** `{ action: 'accept', content }` for a filled form, `{ action: 'accept' }` for an agreed page, `{ action: 'decline' }` or `{ action: 'cancel' }` otherwise. The handler decides what a decline means.

**A tool cannot pause, so it starts over.** The first `ask` with no answer rejects, and from then on everything that reaches outside the sandbox rejects too (`query`, `fetch`, `context`, `emit`, `broadcast`, `notify`, `email`, `schedule`, `load`, `embed`, `jwt`, staged files, and any later `ask`), so a handler that catches the rejection and carries on cannot write or send anything. However the handler then ends, the call answers with the question instead of its result. When the person answers, the tool starts again **from the top** with every answer so far: the asks already answered resolve at once, in order, and the handler gets to its next question or its result. So:

- **Ask first, act after.** Code before the last `ask` executes once per question. Never post, send, or insert above an `ask`.
- **Answers are kept by question.** Each answer is fingerprinted by the question it answered (mode, message, and schema or URL). If the tool asks something different at that position next time (redeployed, or the question depends on data that moved), the person gets that question and the answers after it are dropped. Keep clocks and random values out of the `message`.
- **At most 10 stops per call;** the eleventh fails it. A question whose text changes every time counts each time. The same question asked again after an answer that didn't fit the form does not.
- **One question at a time.** The hold starts at the `ask()` call itself, so of asks started together (`Promise.all`) only the first is the question, and nothing started beside an unanswered `ask()` (a `query`, a `fetch`) ever reaches the host. `await` each `ask` before the next.
- **A malformed ask fails the call** with a message naming the fault (no `message`, a nested object, a `format` other than the four above, a `required` field the schema doesn't define, a non-http URL or one with a user name or password), so it shows up the first time the tool is tried.

**Who can answer.** An outside MCP client on 2026-07-28 that declares `elicitation` in its capabilities (`elicitation: {}` is forms only; `askUrl` needs `elicitation.url`), and an Informer chat whose client declares `elicitation` on its `_chat` request (`copilot.md`), which means an App's own copilot: **Informer GO's chat declares none**, so a tool that asks always rejects there. Anyone else gets an `ask` that **rejects at once** with an error naming the question: a 2025-era client, a client that declares no `elicitation` (*This tool needs to ask the person for an answer ("Refund how much of order 42?"), and this client cannot ask them.*), a call with no person behind it, such as an agent calling the tool or a `cli/` command (*ask() needs a person to answer, and this run has none: only a tool called over MCP or in a chat can ask*), and a call an App makes for the person (its server code, an App API key, a page reached through a share link), whatever it declares. Uncaught, that fails the call. Many clients can't answer, so a tool worth calling from any client takes what it can from `args` and asks only for what is missing, or catches the rejection and returns a result that says what to pass.

**On the wire** (2026-07-28): the call answers `resultType: "input_required"` with `inputRequests` (one `elicitation/create` request keyed `ask-1`, `ask-2`, … in the order the tool asks) and a `requestState`. The client retries the same `tools/call` with the answer in `inputResponses` (`{ "ask-1": { "action": "accept", "content": { "amount": 12.5 } } }`) and the `requestState` echoed. The state is signed, expires after 15 minutes, and is bound to the person, app, tool, arguments and the channel the call came through; an altered or expired one answers `-32602` *Invalid or expired requestState*, one from another call `-32602` *The requestState belongs to another tool call*. **Each state answers once:** sent again it answers `-32602` *The requestState was already answered*, so a client whose response was lost calls the tool again. An answer from an App calling for the person answers `-32602` *Only the person can answer a tool's question; an App cannot answer for them*. An answer that doesn't fit the form, or none, asks the same question again, under a new `requestState`.

A call that stops at a question is recorded as `completed` with `{ asked: { key, mode, message } }` as its output; the call that finishes records its result as usual. A call that fails because its client can't answer is recorded as `failed`.

## Skills (2026.2.0+)

Folders under `mcp/skills/<name>/` holding a `SKILL.md` are the app's skills: instructions an assistant loads before a task they describe. The same endpoint serves them through the `io.modelcontextprotocol/skills` extension (`skills/list`, `skills/get`, `resources/read` of `skill://<name>/<path>`), to both protocol revisions; an app with skills and no tools still has an endpoint. Nothing inside a skill's folder is a tool. Frontmatter, `metadata.roles`, deploy checks, and how chat and agents load them: `skills.md`.

## Connecting a client

The app's admin panel has an **MCP** tab with the endpoint address and a copy-paste snippet per client. From code, the address is the `inf:app-mcp` rel; never build it by hand. In Claude or ChatGPT, paste the address into the client; in Claude Code:

```bash
claude mcp add --transport http my-app https://informer.example.com/api/apps/<app-id>/mcp
```

The first tool use opens a browser for sign-in. Under the hood:

1. The endpoint answers `401` with `WWW-Authenticate: Bearer resource_metadata="…"`, its RFC 9728 protected-resource metadata, which names Informer's authorization server.
2. **The client introduces itself**, one of two ways:
   - **A client metadata document** (**2026.2.0+**): its `client_id` is the HTTPS URL of a JSON document it publishes about itself, and it goes straight to the authorization endpoint with no registration call. Claude and ChatGPT connect this way.
   - **Dynamic client registration** (RFC 7591): it creates its own client record first. Claude Code does this.
3. PKCE (`S256`) authorization code: the person signs in and approves, and the redirect carries `code`, `state` and **2026.2.0+** `iss` (RFC 9207), which the client checks against the issuer it started with.
4. The token is bound to this app only (RFC 8707) and carries the `mcp` scope: it authorizes this app's MCP endpoint and nothing else, not another app's and not the rest of the API. Refresh tokens rotate on every use; a spent one used again answers `invalid_grant` and ends the grant.

**One tenant switch governs both introductions, and it is off until a Superuser turns it on:** *Allow OAuth dynamic client registration*, at the top of **Settings › Apps & API › OAuth Clients** on 2026.2.0 (in **Administration › Settings › Security** on 2026.1.x). While it is off the authorization server advertises neither (`registration_endpoint` absent, `client_id_metadata_document_supported: false`) and a document URL `client_id` is an unknown client, so `claude mcp add` and Claude or ChatGPT cannot connect on their own; connect with an API token header instead:

```bash
claude mcp add --transport http my-app <url> --header "Authorization: Bearer <api-token>"
```

That switch is the only one an MCP client needs; who may connect is still the app's sharing. The app's own **Applications may register themselves** switch is for applications calling the app's API through the app's own OAuth server, and does not apply to MCP clients.

**When a client publishes its own document** (you are writing the client, or helping a client's publisher): the URL is `https` with a path below the root and no fragment; the document names that same URL as `client_id`, lists at least one `redirect_uris`, and holds no secret (no `client_secret`, no secret-based `token_endpoint_auth_method`). `client_name` becomes the client's name and `logo_uri` its icon, and the consent page shows the host the document is served from. Informer fetches it through its outbound guard (public addresses, no redirects, at most 5 KB and 5 seconds) and reads it again on an authorization request more than five minutes after the last fetch. A document it can't use answers `400 invalid_client` with a `reason` (`fetch_failed`, `not_json`, `client_id_mismatch`, `holds_secret`, `no_redirects`, `bad_redirect`), and a person sent to the consent page sees *This application can't sign in here* with that reason, on a page that redirects nowhere. The fix is the publisher's; nothing on the Informer side changes.

**Writing a native client by hand (2026.2.0+):** an `http` redirect to a loopback host (`127.0.0.1`, `[::1]`, `localhost`) matches its registration **on any port**, so a client may register `http://127.0.0.1/callback` and listen on whatever port is free (scheme, host, path and query must still match: not `localhost` for a registered `127.0.0.1`). A refresh may send `scope` (at most the grant's); the new tokens still carry the grant's whole scope, which the response's `scope` reports. Asking for more than the grant holds answers `400 invalid_scope`, and the refresh token stays usable.

## Testing without a client

The endpoint is JSON-RPC over HTTP, stateless: one message per request and no sessions. It speaks two protocol revisions from the same tools, chosen per request, with nothing to configure: **2026-07-28** for a request that carries its envelope in `params._meta` (**2026.2.0+**), **2025-11-25 and earlier** for one without. A 2025-era request needs both `Accept` types (`406` otherwise); every request needs `Content-Type: application/json` (`415` otherwise).

**2025-era**, the shortest curl. A real client sends `initialize` and `notifications/initialized` first; this endpoint keeps no session, so `tools/list` and `tools/call` answer without them:

```bash
curl -X POST "$URL/api/apps/<app-id>/mcp" \
  -H "authorization: Bearer <token>" \
  -H "accept: application/json, text/event-stream" \
  -H "content-type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Swap in `{"method":"tools/call","params":{"name":"find_order","arguments":{"customer":"contoso"}}}` to run one. `skills/list` works here too.

**2026-07-28**: no `initialize`. `server/discover` answers the supported versions, the capabilities (with `extensions` naming `io.modelcontextprotocol/skills` when the app has skills) and server info. Every request carries the envelope and repeats its method in `Mcp-Method`; a `tools/call` also names the tool in `Mcp-Name`:

```bash
curl -X POST "$URL/api/apps/<app-id>/mcp" \
  -H "authorization: Bearer <token>" \
  -H "accept: application/json, text/event-stream" \
  -H "content-type: application/json" \
  -H "mcp-protocol-version: 2026-07-28" \
  -H "mcp-method: tools/call" \
  -H "mcp-name: post_refund" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{
        "name":"post_refund","arguments":{"order":42},
        "_meta":{
          "io.modelcontextprotocol/protocolVersion":"2026-07-28",
          "io.modelcontextprotocol/clientInfo":{"name":"curl","version":"1.0.0"},
          "io.modelcontextprotocol/clientCapabilities":{"elicitation":{}}}}}'
```

That call comes back `input_required` with `inputRequests["ask-1"]` and a `requestState`. Send the same request again with `"inputResponses":{"ask-1":{"action":"accept","content":{"amount":12.5}}}` and `"requestState":"<the state>"` added to `params` to answer it. Drop `elicitation` from `clientCapabilities` to see what a client that can't ask gets.

What 2026-07-28 adds to the answers: results carry `resultType` (`complete`, or `input_required`); `tools/list` and `skills/list` carry `ttlMs: 300000` and `cacheScope: "private"`, so a caching client may keep the list for five minutes; an `Mcp-Method` / `Mcp-Name` that doesn't repeat the body is a `400` with `-32020`; an envelope naming a revision the server doesn't speak answers `-32022` with `error.data.supported`. On either revision, an unknown tool is `-32602`, a tool that throws is a result with `isError: true` (so the model can read it), and methods for capabilities the endpoint doesn't declare are `-32601`.

In local dev (`npm run dev`), the Vite plugin proxies `/api/*` to your server, so the endpoint is reachable at `/api/apps/<app-id>/mcp` with the plugin's auth. It reaches the **deployed** app: deploy before testing a tool you just changed.

## Observability

The admin panel's **MCP** tab lists the exposed tools with 30-day call counts, split from the **Tools** tab (which owns agent tools), so neither number flatters the other. Every MCP call writes an invocation row with its input, output, and duration; MCP-triggered rows have a null `agentId`.

## Gotchas

- **A tool in `mcp/` that isn't listed by `tools/list`** means the deploy didn't see it: the file must export a `handler`, it must not sit inside a skill's folder under `mcp/skills/`, and the app type must permit `mcp/` (Magic Reports don't; Apps do).
- **A fresh deploy's tools missing from a 2026-07-28 client** for up to five minutes: `tools/list` is cacheable for that long (`ttlMs: 300000`). Reconnect the client, or test with curl.
- **404 rather than 403** for a user the app isn't shared with. That's deliberate (the endpoint must not confirm an app exists), but it looks like a wrong URL. Check Sharing first.
- **Renaming the app** breaks clients configured with its natural id, and invalidates tokens bound that way. The uuid form of the address survives renames.
- **`claude mcp add` failing before any browser opens, or Claude or ChatGPT saying it can't connect,** usually means the tenant switch is off, not a bad URL (or the address was retyped rather than copied).
- **The browser shows *This application can't sign in here*** instead of the approval page: the client's metadata document couldn't be read or used, and the page names the reason. The client's publisher fixes it; the next attempt reads the document fresh.
- **A tool that asks fails with *this client cannot ask them*:** the client is on 2025-era MCP or declared no `elicitation` (or no `elicitation.url`, for `askUrl`). Informer GO's chat is one of these: it never answers a tool's question. Take the value from `args` when the caller can pass it, and ask only when it is missing.
- **A tool that asks did its write twice** (or once per question): the write sits above an `ask`. Move every `ask` above the first side effect.
- **A tool listed with no input schema** means its `export const schema` failed to evaluate at deploy (the log says `schema failed to evaluate`). The scanner evaluates the literal on its own, with no imports in scope — `enum: STATUS_OPTIONS` from an imported constant is the classic case. Inline the values; pin them to the shared constant with a test if they must stay in sync. Same rule for `export const description` (a plain string literal) — see the Handler Config section in `server-routes.md`.
