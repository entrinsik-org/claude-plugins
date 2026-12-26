# Server-Side Routes

> **Load this reference when:** writing handler files under `server/`, serving paths of unknown depth from one handler (a `[...param]` catch-all), working with the V8 sandbox helpers (`query`, `transaction`, `fetch` and its base64 envelope for binary responses, `respond`, `column` for serving a file stored in a `bytea` column ("serve the uploaded files", "the video won't seek", "the file is too big to return"), `notify`, `email`, `log`, `crypto`, `jwt`, `accounts`, the base64/markdown/extractText globals, the standard web globals such as `URL`, `URLSearchParams`, timers and `TextEncoder`), reading `request` (including `request.app` for the App's own addresses), configuring per-handler `timeout`, `roles` or `crossSite`, offering a route as an action in Informer's own menus on Datasets, Reports, Jobs and other items (`config.action`, `export const form`), wiring frontend calls to `/api/...`, or sending push notifications and helping users opt in (`notify()`, `notifications:` in `informer.yaml`, `window.__INFORMER__.notifications`, an app service worker's `importScripts('/_app/push-sw.js')`).
>
> **Not in this file:** public token-gated webhook endpoints — see `webhooks.md`. Agent tool handlers — see `agents.md` (they share the same sandbox, so this file is the authoritative sandbox reference). Live broadcast to open pages (`broadcast()`, `channels/` handlers, the page-side `channel()` API) — see `channels.md`. The typed dep proxy (`context.<slot>.<method>()`) — see SKILL.md "Accessing Your Dependencies". Commands people run from a terminal (`cli/`, `reply()`, `follow()`, `client`) — see `cli.md`. Caching `GET` responses with `config.cache` (`ETag` / `304`, `ttl`, `tables`, CDN `edge`) — see `response-cache.md`. Signing and checking tokens in depth (`jwt`, `keys:`, the JWKS), outside sign-ins (`accounts.*`), forms other sites post (`config.crossSite`), allowed sites — see `app-standards.md`.
>
> **Availability:** `server/` routes ship in every App release (2026.1.0+), so there is nothing to detect for the folder itself. Later additions carry their floor inline: bare `/api/{path}` routes and origin mode **2026.1.2+**, the `platform` descriptor **2026.1.4+** (absent below it, so read `platform?.version` / `platform?.capabilities`), and `notify()` reaching the installed app, `notify()` recipients beyond a username string (a user object, an app account's id), `jwt`, `accounts`, `config.crossSite`, `config.action`, the standard web globals (`URL`, timers, `TextEncoder`, …), `column()` bodies and `[...param]` catch-all paths **2026.2.0+**. Below a floor, follow that section's fallback.

Apps can include **server-side JavaScript handlers** that run on the Informer server in sandboxed V8 isolates. These handlers have direct access to the app's Postgres workspace and can make authenticated API calls — ideal for business logic, data transformations, webhooks, or anything that shouldn't run in the browser.

## How It Works

1. Create a `server/` directory in your project root
2. Add `.js` handler files using file-convention routing (like Next.js)
3. Run `npm run deploy` — Informer scans, bundles, and registers routes automatically
4. Your app calls server routes via `fetch('/api/...')`

Handler code runs in an **isolated-vm V8 isolate** — a separate V8 heap with no access to Node.js APIs, the filesystem, or the network. All I/O goes through injected callbacks (`query` and `fetch`).

## File-Convention Routing

File paths under `server/` map to URL routes:

| File | Route | Example URL |
|------|-------|-------------|
| `server/index.js` | `/` | `/api/` |
| `server/orders/index.js` | `/orders` | `/api/orders` |
| `server/orders/[id].js` | `/orders/:id` | `/api/orders/abc123` |
| `server/orders/[id]/approve.js` | `/orders/:id/approve` | `/api/orders/abc123/approve` |
| `server/files/[...path].js` (**2026.2.0+**) | `/files/:path+` | `/api/files/css/theme/site.css` |

- `[param]` segments become dynamic route parameters (available as `request.params.param`)
- `index.js` files map to the parent directory path
- **2026.2.0+** a final `[...param]` segment is a catch-all: it takes the rest of the path — see [Catch-all routes](#catch-all-routes-202620)

### Catch-all routes (**2026.2.0+**)

A `[param]` stands for exactly one segment, so a handler that serves a tree of unknown depth — the files of an uploaded package, a docs tree, a proxy to nested paths — needs a catch-all. Name the **last** segment `[...param]`:

```javascript
// server/files/[pkg]/[...path].js → GET /api/files/7/css/theme/site.css
export async function GET({ query, request }) {
    const { pkg, path } = request.params;      // '7', 'css/theme/site.css'
    const [file] = await query(
        'SELECT content_type, body FROM package_files WHERE pkg = $1 AND path = $2',
        [pkg, path]
    );
    if (!file) return { status: 404, body: { error: 'Not found' } };
    return { status: 200, headers: { 'content-type': file.content_type }, body: file.body };
}
```

- **Last segment only.** `[...path].js` or a `[...path]/index.js` folder. Anywhere else the deploy fails with a message naming the file. So do these: a catch-all named with anything but letters, digits and `_` (`[...file-path]`); a `[name+]` or `[name]+` segment, which would read as one; and, under `server/`, a `[path].js` beside a `[...path].js` in the same folder (give the two different names: `openapi.json` lists a route by its parameter names). `npm run dev` checks none of these, so they fail only at deploy.
- **One or more segments.** `/api/files/7` does not reach the handler above — add `server/files/[pkg]/index.js` to answer it.
- **The value is one string** — each segment URL-decoded, joined with `/`. Split it yourself if you want the parts.
- **The most literal segments win.** When a catch-all and another route both match, the one that matches more of the path's segments by name answers. With `server/files/[pkg]/manifest.js` beside the handler above, `/api/files/7/manifest` goes to `manifest.js`. With a generic `server/[collection]/[id].js` beside `server/docs/[...path].js`, `/api/docs/readme.txt` goes to the catch-all, as every deeper path under `/api/docs` does. When both match as many, the route without a catch-all wins; between two catch-alls, the one with more segments before the catch-all.
- **The value never holds a `.` or `..` segment, or a segment containing `/` or `\`.** That holds for one hidden under further encoding too (`%252E%252E`). A request that would produce one answers `403 Invalid path` before any route is matched, on `server/` routes and `webhooks/` alike, or matches no catch-all, so the value is safe to look up or to append to a path. It is still caller input: pass it to `query()` as a parameter, never into the SQL text.
- **`webhooks/` takes catch-alls the same way; `channels/` does not** — a channel's `[param]` is always one segment of its name, and a catch-all there fails the deploy.
- **Not an interface operation.** `config.implements` on a catch-all route gets a deploy warning and the operation is left unmapped, since an interface call refuses `/` in a parameter. In `openapi.json` the route reads `/files/{pkg}/{path}`, with a note on the parameter that it spans segments.
- Bytes rather than text: return `encoding: 'base64'` as in [Return Values](#return-values).

**Below 2026.2.0** a `[...path].js` file still deploys, but as an ordinary one-segment parameter named `...path`: `/api/files/7/site.css` matches with `request.params['...path']`, and a deeper path matches no route (`403 API endpoint not allowed for this app` at the bare `/api/...`, which reads like a missing `access:` entry; `404 Server route not found` at `/api/_server/...`). There is no `platform.capabilities` flag for it, so either declare `requires: { informer: '>=2026.2.0' }` in `informer.yaml`, or keep to fixed depths: one file per depth (`[p1].js`, `[p1]/[p2].js`, …), each a few lines that join their params and call one shared function imported from a project-local module (see [Imports](#imports)).

## Handler Structure

Each handler file exports **named functions** for each HTTP method it supports:

```javascript
// server/orders/index.js

export async function GET({ query, request }) {
    const rows = await query('SELECT * FROM orders ORDER BY created_at DESC LIMIT 50');
    return rows;
}

export async function POST({ query, request }) {
    const { customer, total } = request.body;
    const rows = await query(
        'INSERT INTO orders (customer, total) VALUES ($1, $2) RETURNING *',
        [customer, total]
    );
    return { status: 201, body: rows[0] };
}
```

**Supported methods:** `GET`, `POST`, `PUT`, `PATCH`, `DELETE`

Each handler function receives a single context object with these properties:

| Property | Type | Description |
|----------|------|-------------|
| `query` | `async (sql, params?) => rows` | Execute SQL against the app's workspace. Returns an array of row objects. |
| `transaction` | `async (fn) => result` | Run `fn({ query })` in one DB transaction: commits when it resolves, rolls back if it throws. Does not nest. See [Using `transaction()`](#using-transaction). |
| `fetch` | `async (path, options?) => { status, body }` | Make an authenticated API call through Informer (subject to the app's whitelist, except that an action's handler may also read the items it was handed, **2026.2.0+**: [Actions on Informer's Items](#actions-on-informers-items-202620)). Any non-binary body that parses as JSON comes back parsed, whatever its content type (a `text/plain` `42` arrives as a number); other text comes back as a string. A binary response under 400 (any content type but JSON, `text/*` or an event stream: images including SVG, PDF, zip, wasm) comes back as a base64 envelope — see pitfall 5 under [Using `fetch()`](#using-fetch). Not in a channel actor, where it throws — `channel-actors.md`. |
| `context` | `object` | Typed dep proxies keyed by slot name. Call deps as `context.<slotName>.<method>(args)`. Methods per `target`: `dataset` → `search(esQuery)` / `fields()`; `query` → `execute(params)`; `datasource` → `query({ language, payload, params?, inputs?, limit? })`, returning an array of rows — `language` follows the datasource (`'sql'`, `'u2'`, `'informer'`, `'web'`), and in SQL `$name` binds from `params` (declared `inputs` **2026.1.3+**, `params` alone **2026.1.4+**), so never interpolate request input into `payload` (rules: `informer-yaml.md` → "Datasource slot queries"); `integration` → `request(opts)`. Throws boom 422 with `errorCode: 'dependency_unbound'` if the installer hasn't bound the slot yet, or `'dependency_broken'` if the bound target was deleted. Prefer this over raw `fetch()` — slots survive bundle export/import and resource renames; raw paths don't. Empty in a channel actor. |
| `respond` | `async (response) => void` | Send an early HTTP response while the handler continues running in the background. Accepts the same shape as a synchronous return — a response object (`{ status, headers?, body?, encoding? }`) or any plain value (wrapped as 200 JSON). See [Using `respond()`](#using-respond). **2026.1.4+** throws once `app.routes.maxBackgroundPerApp` (10) of the App's handlers are still running after `respond()` on this server. |
| `column` | `(sql, params?) => body` | Name one stored `bytea` value as a response's `body`. The server reads it from the workspace and sends it, with byte ranges, and the bytes never enter the isolate. See [Serving a stored file](#serving-a-stored-file-202620). **2026.2.0+**, in `server/` and `webhooks/` handlers of an App with a workspace; `undefined` below that release and in a Magic Report. |
| `load` | `async (spec) => { id, status }` | Start a warehouse load into the App's own tables from a dependency slot. It runs as a task in the ledger, outside the isolate; return the descriptor so the page can watch `/api/tasks/{id}/events`. Throws before any task exists on an unbound or broken source slot (422 `dependency_unbound` / `dependency_broken`), a load already touching those tables (409 `load_already_running`) or a spent compute budget (402 `compute_budget_exhausted`). Not in a channel actor. See `warehouse-etl.md`. **2026.2.0+** |
| `schedule` | `async (route, { delay?, payload?, key? }) => { scheduled, pending?, fireAt }` | Kick one of the App's own routes (`/_server/…`) as the App owner after `delay` ms (clamped to 0–60s). Calls for the same `key` coalesce while one is pending (`scheduled: false, pending: true`) and keep the earlier fire time. In-process, so lost on restart: pair it with an `automations:` cron. Not in a channel actor. See `warehouse-etl.md` §7. **2026.2.0+** |
| `emit` | `async (event, payload) => void` | Emit an app event to trigger agents. Creates an `AppEvent` record and notifies the event dispatcher. |
| `broadcast` | `async (channel, event, payload?, options?) => { ok: true, seq }` | Push a fire-and-forget frame to every open page subscribed to `channel` (origin-mode servers only); `seq` is the frame's number in that channel's sequence, and the server keeps recent frames for reconnecting pages unless `options` is `{ replay: false }` (typing, cursors). No DB row, no delivery report; rejects on a bad or wildcard channel name, a bad or reserved (`error`, `connected`) event, a payload over 64 KiB, or the App's rate limit. The live counterpart of `emit()` — see `channels.md`. Inside a channel actor a broadcast to its **own** channel resolves `{ ok: true, queued: true, seq: null }` — `channel-actors.md`. **2026.1.4+** |
| `uploads` | `object` | Resolve a file the page staged with `__INFORMER__.upload()` — `uploads.get(id)` returns a handle (`copyInto(table)`, `text()`, `json()`, `extractText()`, `discard()`; the handle itself binds as a `bytea` query parameter). Bytes never enter the isolate. A handle also goes out as the `data` or a `form` field of `context.<slot>.request()` — the host streams it to the integration. A read refused for what the caller sent (`413`, `422`, and `extractText()`'s `400` / `503`) throws with `statusCode`; let it escape and the route answers that status (**2027.2.0+**; `500` before). An escaped `404` or `409` from `uploads.get()` still answers `500`. See `streams.md`. **2026.1.4+** |
| `downloads` | `object` | Stage bytes for the browser — `downloads.create({ filename })` returns a handle (`fromQuery(sql)`, `writeRows(rows)`, `write(chunk)`, `end()`, `url`); return it or `respond()` with it to stream it as the response. `context.<slot>.request({ …, into: dl })` fills and seals it from an integration's response (`into: 'upload'` stages a fresh upload instead). See `streams.md`. **2026.1.4+** |
| `embed` | `async (useCase, text) => { embedding, revision }` | Query-time vector from the platform embedding model, scoped to a declared `embeddings/` use case (unknown names throw). Returns an object, not a bare array: `revision` is the stamp the pump writes beside every stored vector, and a search must filter on it as well as ordering by distance, or a repointed model silently returns near-random neighbours. Bounded — 100k characters per call, 100 calls per invocation, refused on an exhausted compute budget. Always a function where the server has it and throws when the app type lacks the capability, so feature-detect on `platform?.capabilities?.embeddings`. See `embeddings.md`. **2026.1.4+** |
| `notify` | `async (to, message) => { id, subscribed }` | Enqueue a push notification. `to` says who — `request.user`, a saved `request.user.id`, or a username — and the server works out whether that is an Informer user or one of the App's accounts. On an origin-mode server it goes to the recipient's installed copy of this App (a PWA with notifications turned on); otherwise to their Informer GO phones. `subscribed: false` means they have nowhere to receive it. See [Using `notify()`](#using-notify). **2026.2.0+** for the installed-App delivery, `subscribed`, and every recipient but a username string |
| `email` | `async (to, message) => { id }` | Enqueue an email for delivery via the tenant's mail transport. See [Using `email()`](#using-email). |
| `crypto` | `object` | Cryptographic helpers (async): `hmac`, `hash`, `randomUUID`, `randomBytes`, `timingSafeEqual`, `verifyHmac`, `encrypt`/`decrypt` (AES-256-GCM), `verify`. **2026.2.0+**: `randomUUID` is synchronous, `getRandomValues` joins it, and the same object is the global `crypto`. See [Using `crypto`](#using-crypto). |
| `jwt` | `object` | Signed tokens (all async): `sign(keyName, claims, options?)` with one of the App's own `keys:` — the private half never enters the isolate — and `verify(token, { keys, issuer?, audience?, … })` / `decode(token)` for tokens others sign (asymmetric algorithms only, no network: hand it the signer's key set). Failures throw with a stable `err.code` (`jwt_expired`, `jwt_bad_signature`, …). Also in webhooks, agent tools, channel handlers and channel actors. See `app-standards.md`. **2026.2.0+** (absent below it) |
| `accounts` | `object` | An outside sign-in's state (all async): `beginSignIn({ data? })` → `{ state, nonce }`, `finishSignIn(state)` → `{ nonce, data }` once, to the browser that began it, else `null`. Signs nobody in. Only while answering a browser's request on the App's own origin, before the handler responds; otherwise throws `accounts_no_browser`. Server routes and webhooks only (a webhook always throws `accounts_no_browser`). See `app-standards.md`. **2026.2.0+**, origin mode |
| `log` | `function` | Structured logging. `log(message, data?)` or `log.info()`/`log.warn()`/`log.error()`/`log.debug()`. Writes to `app_log`. See [Using `log()`](#using-log). |
| `env` | `object` | App environment variables — decrypted values from the app's Environment. Set in **Admin → Environment**; declared keys in `informer.yaml` `env:` arrive as unset placeholders for the installer to fill per tenant. Encrypted at rest; never returned by any API. |
| `platform` | `{ version, originMode, capabilities }` | What the platform offers: the Informer build version, whether apps serve from their own origins (`originMode`, the precondition for live channels and, **2026.2.0+**, for `notify()` reaching the installed app), and the app type's capability flags (`serverRoutes`, `webhooks`, `mcp`, `storage`, `embeddings`, …). Feature-detect with `platform?.capabilities?.<name>` instead of probing for a helper or comparing versions — optional chaining, because older servers inject no `platform` and a bare `platform.capabilities` throws there; the same object is `window.__INFORMER__.platform` in the browser. Informer ≥ the release carrying I5-12984; absent on older servers (treat a missing `platform` as "unknown"). **2026.1.4+** |
| `request` | `object` | The incoming request (see below). |

A `cli/` command gets the tool bag instead — `args` and `run` in place of `request` and `respond` — with three helpers only a command has: `reply(message, data)`, `follow(channel)` and, in a session, `client` (the terminal that ran it). See `cli.md`. **2026.2.0+**

**Sandbox globals (available without destructuring):**

The following are callable **by name** inside the V8 isolate. `markdown` and `extractText` are also passed on the handler argument, so destructuring them works; the `base64*` helpers and `atob` / `btoa` are **not** on the argument — destructure one and it binds `undefined` (`base64Decode is not a function`). Call those by name.

| Global | Type | Description |
|--------|------|-------------|
| `markdown` | `async (text) => string` | Convert markdown text to HTML using `marked`. |
| `extractText` | `async (data, contentType) => string` | Extract plain text from a base64 file (PDF, Excel, Word, text). Throws on unsupported types (e.g. images). See [Using `extractText()`](#using-extracttext). |
| `base64Decode` | `async (encoded) => string` | Decode base64 to UTF-8 text (handles multi-byte; safer than `atob`). |
| `base64Encode` | `async (string) => string` | Encode UTF-8 string to base64. |
| `base64UrlDecode` | `async (encoded) => string` | Decode base64url to UTF-8 (Gmail API payloads, JWT segments). |
| `base64UrlEncode` | `async (string) => string` | Encode UTF-8 string to base64url. |
| `atob` / `btoa` | `(string) => string` | Standard Web APIs. Use `base64*` variants above for non-ASCII. |

**Web standard globals (2026.2.0+):**

Handlers have the standard web globals on `globalThis`, as in a browser, and within the limits below they answer what Node answers. The same set is there in webhooks, agent tools, `mcp/` tools, channel handlers and actors, and at the top level of a handler's file. Below 2026.2.0 none of the globals exists and each throws a `ReferenceError` (inside a `try` it fails silently); the handler's `crypto` is there, but its `randomUUID()` returns a Promise and it has no `getRandomValues`: take addresses apart with a regex or string methods, build query strings with `encodeURIComponent`, and use `config.actor.tick` or a scheduled automation for anything on a clock. No capability flag marks them; gate on the target version (`requires: { informer: '>=2026.2.0' }`).

| Global | Notes |
|--------|-------|
| `URL`, `URLSearchParams` | WHATWG parsing, `URL.canParse()`, the property setters. The handler's `fetch` takes a `URL` and uses only its path and query, since it always calls this Informer server. A URL over 2,097,152 characters (percent-encoded) throws a `TypeError`. |
| `setTimeout`, `setInterval`, `clearTimeout`, `clearInterval`, `queueMicrotask` | Timers end with the run — see below. |
| `TextEncoder`, `TextDecoder` | UTF-8 only (another label throws a `RangeError`; under `npm run dev` Node's decoder also takes labels such as `utf-16le` or `latin1`, so one that works locally throws once deployed); `new TextDecoder(label, { fatal, ignoreBOM })`, and `decode(bytes, { stream: true })` for input that arrives in pieces. |
| `structuredClone` | Plain data, `Date`, `RegExp`, `Map`, `Set`, `ArrayBuffer`, typed arrays, errors (a `DOMException` too; deployed, an error keeps its `message` and `stack` but not its `cause`, which Node's own `structuredClone` keeps under `npm run dev`), cycles. A function, a symbol, a `Promise`, a `WeakMap` / `WeakSet`, or another of these web globals' own objects (`URL`, `Headers`, `AbortSignal`, …) throws a `DataCloneError` (under `npm run dev` Node's own `structuredClone` copies an `AbortSignal`, `Event` or `TextEncoder` to `{}`, so a clone that works locally can throw once deployed). |
| `AbortController`, `AbortSignal` | With `AbortSignal.abort()`, `.timeout()` and `.any()`. Pass `signal` to the handler's `fetch` to stop waiting for its answer (deployed only: under `npm run dev` the handler's `fetch` ignores it). |
| `Headers` | As the `headers` of a returned response or of `respond()`; several `Set-Cookie` values all reach the browser. Latin-1 values only. The handler's `fetch` accepts one but, deployed, sends no caller headers, from a `Headers` or a plain object (under `npm run dev` a plain object's headers are sent, so a header that works locally is dropped after deploy). |
| `Event`, `EventTarget`, `DOMException` | For code that listens and dispatches. |
| `crypto.randomUUID()`, `crypto.getRandomValues(typedArray)` | Synchronous, from the server's secure generator; `getRandomValues` fills at most 65,536 bytes per call. The global `crypto` is the handler argument's `crypto`. Under `npm run dev` the argument's `crypto` stays async and has no `getRandomValues` (plugin 2.16.0 included), so keep the `await` on `randomUUID()`. |

Not there: Node's globals (`Buffer`, `process`, `global`, `setImmediate`), `Blob`, `File`, `FormData`, `Request`, `Response`, the stream classes, `performance`, `navigator`, `URLPattern`, `crypto.subtle`, `WebSocket`, `MessageChannel`. `npm run dev` runs handlers in Node, where all of these exist; plugin **2.16.0+** warns, naming the file, when a handler uses one.

**Timers end with the run.** When the handler returns, throws or hits `config.timeout`, every pending timeout and interval is cleared, so a callback never runs after the handler settles. A pending timer does not keep the handler alive: to wait, `await new Promise(r => setTimeout(r, 500))`. After `respond()` the handler is still running, so its timers still fire until it returns. A timer set at a file's top level waits for the handler to start. An error thrown in a timer, `queueMicrotask` or event listener callback goes to the App's log (the first 10 per run) and does not fail the request. In a channel actor timers run during a call (`send()`, a join, a `tick()`) and end with it; `config.actor.tick` is still the steady clock. Under `npm run dev` a timer left pending still fires after the handler returns, so code that relies on that works locally and not once deployed.

**`request` object:**

| Property | Type | Description |
|----------|------|-------------|
| `request.method` | `string` | HTTP method (`GET`, `POST`, etc.) |
| `request.path` | `string` | Matched route path (e.g. `/orders/:id`) |
| `request.params` | `object` | Route parameters (e.g. `{ id: 'abc123' }`) |
| `request.query` | `object` | Query string parameters |
| `request.body` | `any` | Request body (parsed JSON for POST/PUT/PATCH). **2026.2.0+**: a form another site posts to a `config.crossSite` route arrives as its raw `application/x-www-form-urlencoded` string |
| `request.rawBody` | `string\|null` | Raw request body string (for HMAC signature verification). Only available on webhook routes. |
| `request.headers` | `object` | Request headers |
| `request.roles` | `string[]` | The viewer's assigned role IDs (see App Roles in SKILL.md) |
| `request.user` | `object` | Current user identity (see below) |
| `request.callerApp` | `object\|null` | **2026.2.0+** `{ id, name }` of the App whose dependency slot (`target: app`, `pack` or `interface`) made the call, else `null`. Set by the server; no header or parameter can set it. `request.user` is then the identity the slot acts as. A route meant for other Apps only checks it — see `app-interfaces.md` |
| `request.app` | `object` | The App's own identity and addresses: `{ id, naturalId, name, baseUrl, origin, apiUrl }`. `origin` is the App's own origin (`https://<label>.<apps-domain>`), `null` in path mode; `apiUrl` is the base an outside caller appends a route to. `baseUrl` is the App's view URL on the **Informer** origin, even in origin mode. Build absolute links (emails, share URLs) from these, never from headers. **2026.1.1+**; `origin` and `apiUrl` **2026.1.4+** |

**`request.user` object:**

| Property | Type | Description |
|----------|------|-------------|
| `request.user.username` | `string` | Login username. **Informer users only** |
| `request.user.displayName` | `string` | User's display name. **Informer users only** |
| `request.user.email` | `string\|null` | Email address |
| `request.user.timezone` | `string\|null` | Timezone (e.g. `America/New_York`). **Informer users only** |
| `request.user.id` | `string` | **2026.2.0+, origin mode.** The person's account id in this app (a uuid). Always set for one of the app's own accounts; for an Informer user only on a request from the app's own pages |
| `request.user.issuer` | `string` | **2026.2.0+, origin mode.** Where the person signed in: `informer`, `local`, `oidc:<name>`, `realm:<digest>`, or `app:<callerAppId>` for a person another App vouched for (`accounts.accept`). Set whenever `id` is |
| `request.user.subject` | `string` | **2026.2.0+, origin mode.** The issuer's own id for the person (an Informer user's username). Set whenever `id` is |
| `request.user.name` | `string\|null` | **2026.2.0+, origin mode.** Display name. Set whenever `id` is |
| `request.user.claims` | `object` | **2026.2.0+, origin mode.** What the issuer said about the person; `{}` for an Informer user. Set whenever `id` is |

One of the app's own accounts (`accounts:`) has no `username`, `displayName` or `timezone`, and an Informer user has `id` and `name` only on a request from the app's own pages on an origin-mode server. So code that serves both kinds of person reads `name ?? displayName` and `email`, and names the person to `notify()` with `id ?? username`. A key you store and look up again from another place (a `channels/` handler, `npm run dev`, another App's call) is `username ?? id`, since the same Informer user's `id` is there on one request and missing on the next — see `accounts-and-login.md` for the unified shape.

## Sanitized Request Inputs

`request.headers` is always `{}` for server routes — use `request.user` / `request.roles` for identity. `request.query` has Informer's `app_token` stripped before the handler runs (your own params pass through untouched).

Webhook handlers use a narrower deny-list (signature headers and Bearer tokens are preserved for verification) — see [Sanitized Request Inputs](webhooks.md#sanitized-request-inputs) in `webhooks.md`.

## Calling Typed Dep Slots

The handler's `context` object carries one property per `dependencies:` slot, with methods that proxy to the bound target. See "Accessing Your Dependencies" in SKILL.md — that's the canonical reference, with worked examples for all five target types (`dataset` / `query` / `datasource` / `integration` / `app`), the `dependency_unbound` / `dependency_broken` error pattern, and the rules for the frontend equivalents.

The short version: in a handler, write `context.<slotName>.<method>(args)` — never raw `fetch('/api/datasets/<uuid>/...')`. Slots survive bundle export/import and resource renames; raw paths don't.

## Return Values

Handlers can return values in several formats — pick the one that matches the response you want to send:

**Simple value** — automatically wrapped as a 200 JSON response:
```javascript
export async function GET({ query }) {
    const rows = await query('SELECT * FROM orders');
    return rows; // → 200, Content-Type: application/json
}
```

**Response object** — full control over status, headers, and body:
```javascript
export async function POST({ query, request }) {
    const { customer } = request.body;
    if (!customer) {
        return { status: 400, body: { error: 'Customer is required' } };
    }

    const rows = await query(
        'INSERT INTO orders (customer) VALUES ($1) RETURNING *',
        [customer]
    );
    return { status: 201, body: rows[0] };
}
```

> **How a return value becomes a response — and relaying dependency data.** The runtime reads your return as a full response descriptor (`{ status, headers?, body?, encoding? }`) **only when `typeof result.status === 'number'`**; any other value — including an object whose `status` is a string — is wrapped as a `200` JSON response with itself as the body. (Two exceptions: a staged download handle returned as it is (`return dl`), and, **2026.2.0+**, a bare `return column(sql, params)`, which is a `200` of the stored bytes.) Two things follow when a handler relays data from a dependency. First, `context.<slot>.request(...)` already returns the **parsed upstream body** — a JSON response is the object or array itself, not a `{ status, body }` wrapper (a non-2xx throws; a binary 2xx returns a base64 envelope) — so return it directly; there is no envelope to peel off with `res.body` / `res.data`. Second, if a relayed record owns a **numeric** `status` field of its own, wrap it so it is sent as data rather than read as a descriptor: `return { status: 200, body: record }`.

**No return value** — returns 204 No Content:
```javascript
export async function DELETE({ query, request }) {
    await query('DELETE FROM orders WHERE id = $1', [request.params.id]);
    // implicit 204
}
```

**Download handle** — the staged bytes stream as the response body, with the handle's filename and content type (see `streams.md`):
```javascript
export async function GET({ downloads }) {
    const dl = await downloads.create({ filename: 'orders.csv' });
    await dl.fromQuery('SELECT * FROM orders');
    return dl;   // or: return await dl.end()
}
```

**Text response (non-JSON)** — when `body` is a string with no `encoding` field, the runtime sends it as-is. Use this for CSV, HTML, SVG, plain text — anything you can produce as a UTF-8 string:
```javascript
export async function GET({ query }) {
    const rows = await query('SELECT id, customer, total FROM orders');
    const csv = ['id,customer,total', ...rows.map(r => `${r.id},${r.customer},${r.total}`)].join('\n');
    return {
        status: 200,
        headers: {
            'content-type': 'text/csv',
            'content-disposition': 'attachment; filename="orders.csv"'
        },
        body: csv
    };
}
```

**Binary response** — set `encoding: 'base64'` to send raw bytes (images, PDFs, file downloads). The body is decoded from base64 before being written to the HTTP response, and the `content-type` you set on `headers` is sent as-is:
```javascript
// Types a browser shows without running anything the uploader wrote
const INLINE = /^(image\/(png|jpeg|gif|webp|avif)|application\/pdf|(audio|video)\/[\w.-]+)(\s*;[^,]*)?$/i;

export async function GET({ query, request }) {
    const [row] = await query(
        `SELECT translate(encode(data, 'base64'), E'\\n', '') AS data, mime_type, name
         FROM attachments WHERE id = $1`,
        [request.params.id]
    );
    if (!row) return { status: 404, body: { error: 'Not found' } };
    const inline = INLINE.test(row.mime_type);
    return {
        status: 200,
        headers: {
            'content-type': inline ? row.mime_type : 'application/octet-stream',
            'content-disposition': `${inline ? 'inline' : 'attachment'}; filename*=UTF-8''${encodeURIComponent(row.name).replace(/['()*]/g, c => '%' + c.charCodeAt(0).toString(16).toUpperCase())}`,
            'x-content-type-options': 'nosniff'
        },
        body: row.data,
        encoding: 'base64'
    };
}
```

Postgres' `encode(col, 'base64')` does the heavy lifting in SQL, with one catch: it breaks its output into lines of 76 characters, and a base64 body with a line break in it is refused (`500`, for any value of 57 bytes or more). So always strip them with `translate(…, E'\n', '')`, written `E'\\n'` inside a JavaScript template literal as above. The whole file is held in the isolate on the way, so this suits bytes the handler makes itself and small stored files; on **2026.2.0+**, serve a stored file of any size with a [`column()` body](#serving-a-stored-file-202620) instead. With `inline` the browser renders the file directly, so the example allows it only for types a browser shows without running the uploader's markup (images, PDFs, audio, video) and sends everything else as an `attachment`; [Serving a stored file](#serving-a-stored-file-202620) says why, and why the name is written as `filename*=UTF-8''…`.

If your source is base64url instead of standard base64 (Gmail API attachments, JWT segments), normalize first: `await base64Encode(await base64UrlDecode(input))`. The runtime validates against the standard alphabet and rejects the `-` / `_` characters that base64url uses.

| Response field | Type | Notes |
|----------------|------|-------|
| `status` | `number` | HTTP status code |
| `headers` | `object` | Response headers. `content-type` is forwarded verbatim; defaults to `application/json` if unset |
| `body` | `any` | Object/array → JSON-stringified. String → sent as-is. With `encoding: 'base64'` → decoded to bytes. A `column()` → the stored bytes (**2026.2.0+**) |
| `encoding` | `'base64'` | Optional. When set, `body` must be a base64-encoded string and is written as raw bytes |

### Serving a stored file (**2026.2.0+**)

A file kept in a `bytea` column — an image, a PDF, a video, one file of an uploaded package — is served by returning `column(sql, params)` as the `body`. The handler decides who may see the file and sets the headers. The server then reads the value from the workspace in slices and sends it, so the bytes never enter the isolate and the file's size isn't bounded by the isolate's memory:

```javascript
// server/attachments/[id].js
// Types a browser shows without running anything the uploader wrote
const INLINE = /^(image\/(png|jpeg|gif|webp|avif)|application\/pdf|(audio|video)\/[\w.-]+)(\s*;[^,]*)?$/i;

export async function GET({ query, column, request }) {
    const [file] = await query(
        'SELECT mime_type, name, version FROM attachments WHERE id = $1',
        [request.params.id]
    );
    if (!file) return { status: 404, body: { error: 'Not found' } };
    const inline = INLINE.test(file.mime_type);
    return {
        status: 200,
        headers: {
            'content-type': inline ? file.mime_type : 'application/octet-stream',
            'content-disposition': `${inline ? 'inline' : 'attachment'}; filename*=UTF-8''${encodeURIComponent(file.name).replace(/['()*]/g, c => '%' + c.charCodeAt(0).toString(16).toUpperCase())}`,
            'x-content-type-options': 'nosniff',
            etag: `"${file.version}"`
        },
        body: column('SELECT data FROM attachments WHERE id = $1', [request.params.id])
    };
}
```

- **The statement selects exactly one row, with the `bytea` value as its first column.** It can only read (it is wrapped in a subquery), and it is executed once for each slice of a large value, so look the row up by its key and pass plain values as parameters — strings, numbers, booleans, `null`. Pass every parameter the statement names: a missing one is an error, as it is for `query()`. An upload handle is not accepted here.
- **Status and headers are the handler's.** `content-type` defaults to `application/octet-stream`, not `application/json`. `Content-Length` is always the length of the bytes sent (the value, or the range on a `206`), whatever the handler set.
- **A file someone uploaded is sent under the type the handler states.** An HTML or SVG file shown `inline` opens as a page, and on an App with its own origin that page is the App's, with the viewer's session. Show inline only types a browser displays without running the uploader's markup, as the example does, and send everything else as an `attachment` with `x-content-type-options: nosniff`. Match the whole type, not its start: `video/x+xml` is XML, and of a list such as `image/png, text/html` a browser renders the last. Write the name as `filename*=UTF-8''…`: a `"` or a non-Latin character in a plain `filename="…"` breaks the header, and `encodeURIComponent` leaves `'`, `(`, `)` and `*`, which `filename*` does not allow, so the example encodes those too.
- **No row, or a `NULL` value, answers `404`** with `{ "error": "Not found" }`. Check the row yourself first, as above, when the `404` should carry your own body.
- **Several rows, a first column that isn't `bytea`, or a failing statement answers `500`; a workspace that can't be reached answers `503`.** The caller is told nothing more; the reason is in the App's Logs tab as `column(): …`, linked to the request, and the request list shows the status the caller got.
- **Byte ranges.** A `GET` answered `200` honors a single `Range` with `206` and `Content-Range`, reading only the bytes asked for, so `<video>` and `<audio>` can seek. A range past the end answers `416`. Types the server may compress on the way out (`text/*`, JSON, SVG) are never read as a range of the stored bytes: the whole value is read, and the caller gets a range of it only when it goes out uncompressed.
- **Set an `etag`.** A matching `If-None-Match` on a `GET` or `HEAD` then answers `304` and nothing is read, and a download can resume: a browser resumes with `If-Range`, which is checked against the handler's `etag`, and without one the whole value is sent again.
- **`respond()` takes a column body too**, and `return column(sql, params)` on its own is a `200` of `application/octet-stream`.
- **It is the whole body.** A `column()` anywhere else — inside an object or a list at any depth, or as a `body` with no numeric `status` beside it — fails the handler, so a statement never goes out as JSON. Only a value `column()` itself returned counts: data of the same shape (a request body handed back, a stored row) is plain JSON.
- **No `encoding` beside it.** `encoding: 'base64'` with a column body fails the handler.
- **`webhooks/` handlers get `column()` as well.** A Magic Report has no workspace, so `column` is `undefined` there, and the `typeof` check below covers it.
- **On a `config.cache` route** a column body is never tagged or stored (`X-Informer-Cache: bypass; reason=download`), and the handler is called for every request. Set your own `cache-control` for the browser.

**Store large media uncompressed.** Postgres compresses a `bytea` column by default, and reaching a slice in the middle of a compressed value means decompressing it from the start. For video and other files that are already compressed, put this in the migration that creates the table, before any file is loaded (it applies to values written afterward):

```sql
ALTER TABLE attachments ALTER COLUMN data SET STORAGE EXTERNAL;
```

**Which way to send bytes:**

| The bytes are… | Return |
|---|---|
| a file in a `bytea` column, any size, loaded by a page (`<img>`, `<video>`, a link, an `<iframe>`) | a `column()` body |
| made by the handler and small (a generated icon, a few KB of PDF) | `encoding: 'base64'` |
| a large export the person saves once (CSV, JSONL) | a staged download — `streams.md` |

**Below 2026.2.0** `column` is `undefined` in the handler bag, so calling it throws a `TypeError`. There is no `platform.capabilities` flag for it. Either declare `requires: { informer: '>=2026.2.0' }` in `informer.yaml` (2026.1.4+ refuses the deploy; 2026.1.0–2026.1.3 ignore the key, so the `typeof` check is the only gate there), or detect it and fall back to a base64 body for files small enough to pass through the isolate:

```javascript
export async function GET({ query, column, request }) {
    if (typeof column === 'function') {
        return { status: 200, headers: { 'content-type': 'image/png' }, body: column('SELECT data FROM logos WHERE id = $1', [request.params.id]) };
    }
    // translate(): encode() wraps base64 at 76 characters, which the strict check on the body rejects
    const [row] = await query(`SELECT translate(encode(data, 'base64'), E'\\n', '') AS data FROM logos WHERE id = $1`, [request.params.id]);
    if (!row) return { status: 404, body: { error: 'Not found' } };
    return { status: 200, headers: { 'content-type': 'image/png' }, body: row.data, encoding: 'base64' };
}
```

## Using `query()`

The `query` callback executes SQL against the app's Postgres workspace — the same schema managed by `migrations/`. It takes a SQL string and an optional params array, and returns the result rows directly.

```javascript
export async function GET({ query, request }) {
    // Parameterized query (always use $1, $2, etc.)
    const orders = await query(
        'SELECT * FROM orders WHERE status = $1 ORDER BY created_at DESC',
        [request.query.status || 'pending']
    );

    // Aggregation
    const [stats] = await query(`
        SELECT COUNT(*) as count, SUM(total) as revenue
        FROM orders WHERE status = 'completed'
    `);

    return { orders, stats };
}
```

All `query()` calls within a single request share the same database connection, which is automatically closed when the handler completes.

## Using `transaction()`

Because all `query()` calls in a request share one connection, `transaction(fn)` wraps several statements so they commit together or not at all. It runs `fn` inside a single `BEGIN`/`COMMIT`: it commits and returns `fn`'s value when `fn` resolves, and rolls back (re-throwing the error) if `fn` throws. The object passed to `fn` exposes `query` — the same connection — so every statement inside runs in the transaction.

```javascript
export async function POST({ transaction, request }) {
    const { sku, customer } = request.body;
    const order = await transaction(async ({ query }) => {
        const [row] = await query(
            'INSERT INTO orders (customer, sku) VALUES ($1, $2) RETURNING *',
            [customer, sku]
        );
        await query('UPDATE inventory SET on_hand = on_hand - 1 WHERE sku = $1', [sku]);
        return row; // resolve → COMMIT; throw anywhere → ROLLBACK
    });
    return { status: 201, body: order };
}
```

- Do the whole unit of work inside `fn`. Calling `respond()` to flush an early response does **not** commit the transaction — only `fn` resolving does.
- Transactions do **not** nest: calling `transaction()` while one is open throws (a guard against silently committing the outer work early). Flatten into the single outer transaction. The guard only tracks `transaction()` — hand-rolling `query('BEGIN')` / `query('COMMIT')` alongside it silently breaks atomicity, so don't.
- Don't fire un-awaited `query()` calls during a transaction: all queries share one connection, so a statement started concurrently outside the callback can be swept between `BEGIN` and `COMMIT`.
- A thrown error rolls the writes back, except if the connection drops exactly at `COMMIT` (ambiguous commit — the write may have landed), so don't blindly retry.
- `transaction()` needs a workspace database, like `query()`; on a tier without one, calling it throws a clear "no workspace database" error.

## Using `fetch()`

The `fetch` callback makes authenticated API calls through Informer, using the viewer's credentials. It goes through the same whitelist as client-side API calls, so the endpoint must be allowed in `informer.yaml`. The one exception: an action's handler may also read the items it was handed, a fixed set of paths per kind, without an `access:` entry (**2026.2.0+**, [Actions on Informer's Items](#actions-on-informers-items-202620) → Reading the items).

```javascript
export async function GET({ fetch }) {
    // Fetch data from a dataset
    const result = await fetch('datasets/admin:sales-data/_search', {
        method: 'POST',
        body: { query: { match_all: {} }, size: 100 }
    });

    return result.body.hits.hits.map(h => h._source);
}

export async function POST({ fetch, request }) {
    // Call an integration
    const result = await fetch('integrations/salesforce/request', {
        method: 'POST',
        body: {
            url: '/data/v59.0/sobjects/Contact',
            method: 'POST',
            data: request.body
        }
    });

    return { status: result.status, body: result.body };
}
```

The `path` argument is relative to `/api/` — pass `'datasets/admin:sales-data/_search'`, not `'/api/datasets/...'`.

### Common pitfalls

The sandboxed `fetch` and `request` behave differently from their browser counterparts. The five mistakes below come up often because muscle memory from browser code doesn't transfer.

**1. `fetch()` returns `{ status, body }`, not a Web `Response`.** No `.ok`, no `.json()`, no `.text()`, no `.headers` getter.

```javascript
// WRONG — Web Response methods don't exist server-side
const response = await fetch('datasets/admin:sales/_search', { method: 'POST', body: { query: { match_all: {} } } });
if (!response.ok) throw new Error('Failed');     // ❌ .ok is undefined
const data = await response.json();              // ❌ .json is not a function

// CORRECT — destructure or read fields directly
const result = await fetch('datasets/admin:sales/_search', { method: 'POST', body: { query: { match_all: {} } } });
if (result.status !== 200) return { status: result.status, body: { error: 'Search failed' } };
const hits = result.body.hits.hits.map(h => h._source);
```

**2. Pass `body` as a plain object — never `JSON.stringify` it, never set `Content-Type`.** The runtime handles both.

```javascript
// WRONG — double-serializes into a JSON string literal
body: JSON.stringify({ query: { match_all: {} } })

// CORRECT
body: { query: { match_all: {} } }
```

**3. Don't `new URL(request.url)`.** `request.url` is undefined in the sandbox (the request carries `method`, `path`, `headers`, `body`, `params`, `query`, `roles`, `apiKey`, `user` and `app`; webhooks add `rawBody`), so `new URL(request.url)` throws: a `TypeError` on 2026.2.0+, where `URL` exists, and a `ReferenceError` below it, where the isolate has no `URL` at all. The fields you'd extract are already parsed:

```javascript
// WRONG — request.url is undefined (and below 2026.2.0 so is URL)
const url = new URL(request.url);
const status = url.searchParams.get('status');

// CORRECT — use the pre-parsed objects
const status = request.query.status;
const orderId = request.params.id;
```

For the App's own address, read `request.app.origin` (`null` in path mode) or `request.app.apiUrl` (both **2026.1.4+**) — not `request.app.baseUrl`, which is on the Informer origin even in origin mode. To split another absolute URL you hold (a HAL `_links.self.href`), use `new URL(href).origin` on **2026.2.0+**; below it use a pattern, `/^(https?:\/\/[^/?#]+)/i.exec(url)?.[1]`, because a `try { new URL(...) } catch` fallback there hides the `ReferenceError` and silently takes the fallback every time.

**4. Plain-text upstream responses break the dev `apiFetch` body parser.** In dev mode, the Vite plugin's `apiFetch` reads the upstream body with `resp.json()` first and only falls back to `resp.text()` on failure — but `resp.json()` already consumes the stream, so the fallback throws "Body already read" and the call appears to fail silently. If you're proxying through an upstream that returns `text/plain`, parse it in the handler and return JSON, rather than passing the raw body through.

**5. A binary response comes back as a base64 envelope, not bytes or text.** For a response under 400 whose content type isn't JSON, `text/*` or an event stream, `fetch()` returns `{ status, body, encoding: 'base64', contentType, headers }` with `body` base64-encoded. That includes `image/svg+xml`, so an SVG you fetch arrives as base64, not markup. Forward the envelope unchanged with `return res` or `respond(res)` (it has the response-descriptor shape), put it in a data URI with `data:${res.contentType};base64,${res.body}`, read a text-like one with the `base64Decode` global, or get bytes with `Uint8Array.from(atob(res.body), c => c.charCodeAt(0))` — not `base64Decode`, which returns UTF-8 text and corrupts binary. A **zero-length** binary body comes back with `body: ''` and **no** `encoding`, so check `res.encoding === 'base64'` before decoding rather than trusting the status. A 4xx/5xx response with a binary content type falls through to the normal `{ status, body }` path.

```javascript
// An app's icon, inlined for a page that can't load images from the Informer origin
const res = await fetch(`apps/${id}/contents/favicon.svg`);
const icon = res.status === 200 && res.encoding === 'base64' ? `data:${res.contentType};base64,${res.body}` : null;
```

## Using `respond()`

The `respond` callback sends an early HTTP response to the caller while the handler keeps running in the background. This is useful when an external caller has a tight response deadline (e.g. Slack's 3-second limit for slash commands) but the handler needs more time to complete its work.

```javascript
// server/slack/commands.js

export const config = { timeout: 25000 };

export async function POST({ query, fetch, respond, request }) {
    const { text, response_url } = request.body;

    // Ack immediately — the HTTP response is sent now
    await respond({ response_type: 'ephemeral', text: 'Processing your request...' });

    // Everything below runs in the background (isolate stays alive)
    const result = await fetch('datasets/admin:sales-data/_search', {
        method: 'POST',
        body: { query: { match_all: {} }, size: 50 }
    });

    // Post the real answer back via response_url
    await fetch('integrations/slack/request', {
        method: 'POST',
        body: { url: response_url, method: 'POST', data: { text: `Found ${result.body.hits.total} records` } }
    });
}
```

**Key behavior:**

- Only the **first** `respond()` call takes effect — subsequent calls are ignored
- `respond()` accepts the same shapes as a synchronous return: a plain value (wrapped as 200 JSON), a response object (`{ status, body, headers? }`), a binary response (`{ status, headers, body, encoding: 'base64' }`), or a stored file (`{ status, headers, body: column(sql, params) }`, **2026.2.0+**) — see [Return Values](#return-values) for the full shape table
- The isolate, database connection, and timeout all remain active until the handler fully returns (or times out). The timeout counts from the request, not from the reply
- If background work throws an error after `respond()`, it does **not** affect the already-sent response. **2026.1.4+** the throw, or a timeout kill while still working after `respond()`, is written to the App's Logs tab (`Failed after respond(): …` / `Stopped at the N ms timeout while still working after respond()`) and to the invocation row's `error`; before that it reached only the server log
- **2026.1.4+** The work after `respond()` is billed: when it ends, the remainder is metered as app compute and the invocation row's `durationMs` is corrected to the whole run. Before that only the time up to the reply was recorded
- **2026.1.4+** `respond()` is refused past `app.routes.maxBackgroundPerApp` (default 10): with that many of the App's handlers still running after `respond()` on this server, it throws `respond(): N of this app's handlers are already running after respond() on this server, and 10 is the limit.` Each such handler holds an isolate and a workspace connection until it ends. An uncaught throw fails the request like any handler error, so either catch it and return the result instead, or keep post-reply work short enough that the slots turn over
- If `respond()` is never called, the handler returns normally — `respond` is entirely opt-in
- Dev-server note: `@entrinsik/vite-plugin-informer` before 2.11.0 answered a `respond({ status: 202, body })` with a plain 200 whose body was the descriptor. Production always sent the real status; upgrade the plugin rather than coding around it, and feature-detect `typeof respond === 'function'` only when the same route must also run on servers that predate `respond`

**When to use `respond()`:**

- Webhook receivers with tight deadlines (Slack, Stripe, GitHub)
- Fire-and-forget patterns where the caller only needs an acknowledgment
- Long-running operations where you want to ack first, then process asynchronously

**When NOT to use `respond()`:**

- Normal CRUD handlers — just return the result directly
- When the caller needs the actual result in the response body

## Using `log()`

The `log` callback writes structured log entries to the app's log table (`app_log`). Logs are visible in the **Logs tab** of the App Admin panel in Informer GO, and can be filtered by level, source, and agent.

```javascript
// server/orders/index.js

export async function POST({ query, log, request }) {
    const { customer, total } = request.body;

    log.info('Creating order', { customer, total });

    const [order] = await query(
        'INSERT INTO orders (customer, total) VALUES ($1, $2) RETURNING *',
        [customer, total]
    );

    log('Order created', { orderId: order.id });  // shorthand for log.info()
    return { status: 201, body: order };
}
```

**Log levels:**

| Method | Level | Use case |
|--------|-------|----------|
| `log(message, data?)` | `info` | Shorthand — logs at info level |
| `log.debug(message, data?)` | `debug` | Verbose diagnostic info |
| `log.info(message, data?)` | `info` | Normal operational events |
| `log.warn(message, data?)` | `warn` | Unexpected but recoverable situations |
| `log.error(message, data?)` | `error` | Failures that need attention |

**Parameters:**

- `message` — string describing the event. Non-string values are automatically JSON-stringified.
- `data` — optional object with structured metadata (stored as JSONB). Useful for filtering and debugging.

**Key behavior:**

- Logging is **fire-and-forget** — it never blocks or throws. If the log write fails, it's silently dropped.
- The `source` field is set automatically based on where the handler runs: `'server'` for server routes, `'webhook'` for webhook handlers, `'tool'` for agent tool handlers.
- Correlation fields are set automatically based on context: `invocationId` for server routes and webhooks; `agentId` and `runId` for agent tool handlers. You don't need to pass them.
- Available in **server routes**, **webhook handlers**, **agent tool handlers**, and **channel handlers** (every `channels/` export — `join` / `joined` / `leave` and the event exports — logged with `source: 'channel'`).

## Handler Config

Handlers can export a `config` object to customize behavior:

```javascript
// server/webhooks/stripe.js

export const config = {
    timeout: 60000,            // Wall-clock timeout in ms (default: 30000)
    roles: ['admin', 'manager'] // Restrict to specific roles (see App Roles)
};

export async function POST({ query, request }) {
    // Only users with 'admin' or 'manager' role can reach this handler
    const event = request.body;
    await query('INSERT INTO webhook_events (type, payload) VALUES ($1, $2)', [
        event.type,
        JSON.stringify(event)
    ]);
    return { status: 200, body: { received: true } };
}
```

| Config | Type | Default | Description |
|--------|------|---------|-------------|
| `timeout` | `number` | `30000` | Wall-clock timeout in ms, from the request (a `respond()` does not restart it). Handler is killed if it exceeds this. **2026.1.4+** capped at `app.routes.maxTimeoutMs` (default 900000, 15 min): a larger value deploys with a warning and is stopped at the ceiling. |
| `roles` | `string[]` | `[]` (open) | If set, only viewers with at least one matching role can call this route. Returns 403 otherwise. |
| `api` | `'public'` | (internal) | Marks this file's routes as part of the App's **public API** — advertised in its `openapi.json` contract for other Apps to build on. **2026.2.0+** also the only routes another App's `target: interface` slot reaches with `request()`. |
| `implements` | `string` \| `string[]` | none | **2026.2.0+** The app interface operations this route implements: `'tickets.search'` (every major the App implements) or `'tickets@1.search'` (one). Makes the implementing method public API, not the file's other methods; deploy checks method, path parameters and declared `schema` against the interface and warns on a mismatch. See `app-interfaces.md`. |
| `cache` | `true` \| `{ ttl, vary, tables, edge }` | none | **2026.2.0+** (older servers ignore it). `GET` only: `200` responses get an `ETag`, and a matching `If-None-Match` answers `304` before the handler loads, until a workspace write, deploy, env change or `ttl` invalidates it. Reads through `fetch()` / `context` slots need a `ttl`. Full rules: `references/response-cache.md`. |
| `crossSite` | `boolean` | `false` | **2026.2.0+**, origin mode, `public: true` Apps. A `POST` handler under `server/public/` takes a form another site posts (an LTI login or launch, a payment provider's return), always signed out (`request.user` `null`, `request.roles` `[]`, whatever cookie rides). Elsewhere it is ignored with a deploy warning. Refusals: `403` `cross_site_not_accepted` (a route that doesn't take one), `cross_site_platform_api` (a platform API); multipart `415`. See `app-standards.md`. |
| `action` | `{ on, title, group?, permission?, roles? }` | none | **2026.2.0+** (older servers ignore it). A `POST` handler under `server/` only: offer the route as an action on Informer's items, from an item's page, a row's menu, or a selection. See [Actions on Informer's Items](#actions-on-informers-items-202620). |

**`config`, `schema`, `description` and an action's `form` are read as literals.** The deploy scanner lifts `export const config = { … }` (and `export const schema = { … }`, `export const description = '…'`, `export const form = { … }`) out of the source text and evaluates each on its own, with none of the file's imports in scope. Write them as self-contained literals directly on the `export const`: no identifiers from imports (`enum: STATUS_OPTIONS`), no spreads of imported objects, no `export { config }` re-export. A `config` or `form` that can't be evaluated **fails the deploy** (`config` may carry the role gate); a `schema` or `description` that can't be evaluated is **dropped with a deploy warning** and the route publishes with no contract. Need the same values at runtime? Keep the literal in the handler and import it from there, or mirror it in a `lib/` module with a test pinning the copy.

### Describing your routes for consumers

Two sibling exports enrich the App's `openapi.json` contract — the document other Apps (and their dev tooling) read instead of your source. `export const description = '<string literal>'` sets the operation description; `export const schema = { GET: { query, response }, POST: { body } }` declares JSON-Schema shapes per method (a flat, non-method-keyed schema applies to every exported method). Full contract semantics, the `config.api = 'public'` marker, and the root `API.md` guide: `references/app-api.md`.

## Actions on Informer's Items (**2026.2.0+**)

A `server/` route whose `config` carries `action` adds an action to the items Informer lists, after the ones plugins add: on an item's page, in a row's menu, and on a selection in the list, each time as an entry of its own with the App's icon, after the item's own entries and before **Delete**. Choosing it calls the route's `POST` handler as that person, with the items. Use it when the App's work starts from something the person is already looking at in Informer ("profile this Dataset", "file a ticket about these Reports", "reassign these Jobs"), rather than making them open the App and find the item again.

```javascript
// server/actions/profile.js
export const config = {
    action: {
        on: ['dataset.page', 'dataset.row', 'dataset.bulk'],
        title: 'Profile with Acme',
        permission: 'write',   // optional: dataset:write on each item
        roles: ['analyst']     // optional: one of this App's roles from informer.yaml
    }
};

// optional: a form Informer draws before calling the route; its values arrive as `values`
export const form = {
    sections: [{ fields: [{ key: 'depth', label: 'Depth', control: 'number', min: 1 }] }]
};

export async function POST({ request, fetch }) {
    const { kind, items, values } = request.body;
    for (const item of items) {
        const { status } = await fetch(`datasets/${item.id}/fields`);
        if (status !== 200) return { status, body: { message: `Could not read ${item.name}` } };
        // ...
    }
    return { message: `Profiling ${items.length}`, open: { path: '/runs/latest' } };
}
```

| `config.action` | Type | Meaning |
|---|---|---|
| `on` | `string[]` | Required. Where it shows: `<kind>.<point>`, a kind of `dataset`, `datasource`, `report`, `query`, `job` or `library`, and a point of `page` (the item's page), `row` (a list row's menu) or `bulk` (a selection) |
| `title` | `string` | Required, 1 to 200 characters. Shown as written in every language; a superuser may rename it |
| `group` | `string` | 1 to 200 characters, shown as written. This App's actions with the same `group` sit under one submenu entry named by it, where the first of them would be; without one, the action is an entry of its own. Give one only when the App has several actions on the same items. Changing it alone keeps the entry accepted |
| `permission` | `string` | Checked as `<kind>:<permission>` on each item (`write` is `dataset:write`). An item without it is left out of a selection; a page or row without it does not show the action |
| `roles` | `string[]` | This App's roles: the action shows only to a person holding one |

`export const form` is optional, a literal like `config` (an object, never a function), in the vocabulary plugins' forms use: `sections: [{ label?, fields: [{ key, label, control, ... }] }]` with controls such as `text`, `number`, `textarea`, `select` (`options`), `checkbox`, `string-list`, `timezone` and `notice`. Deploy fails on a form Informer cannot draw, naming the file.

**Its name.** The route's path names it: `server/actions/profile.js` is `actions.profile`, linked as `app.<app id>.actions.profile`. The path takes letters, digits, `-` and `_`, and no `[parameter]`. A malformed `config.action`, an action file with no `POST`, or a path with a parameter fails the deploy, naming the file. Roles `informer.yaml` does not define, a `permission` one of its kinds lacks, or `config.action` outside `server/` deploy with a warning; an action whose `roles` are all undefined shows to no one. A Magic Report (`type: report`) has no `fetch()` to read the items, so its actions are dropped with a warning.

**Nobody sees it until a superuser accepts it.** Each deploy proposes one entry per action (a draft proposes none). A superuser accepts, renames, orders or declines it: **Settings > Menus** in Informer GO (also offered right after a superuser's Marketplace install, not an update), or `/api/app-entries`, sending the `proposal` they read, as `informer-yaml.md` → `contributes:` describes. Accepting fixes the entry's label: the superuser's, or else `title` as it is then. A redeploy that changes only `title`, or only the order of `on` or `roles`, keeps an accepted entry and its label; the new `title` waits in Settings > Menus until a superuser picks "Use the app's name", which makes the entry follow `title` from then on. A change to what `on`, `permission` or `roles` covers proposes it again; removing the route removes the entry. After it is accepted, a person sees the action who can open the App, holds one of `roles` if it names any, holds one of the route's own `config.roles` if it names any, and holds `permission` on the item if it names one. An App's own requests to Informer (its pages, its server code's `fetch()`) are offered no App action and run none, its own or another App's: where its `access:` admits an action route, that route answers `404` for an App action. Plugins' actions are not withheld from them. Tell the person deploying to ask their superuser to accept it, or no one will see it.

**The route still takes direct posts.** `config.action` changes nothing about who can reach the route: anyone who can open the App and holds the route's `config.roles` can `POST` to it, with any `kind` and `items` they like. `permission` and `action.roles` are checked, and the items' grant made, only when Informer starts the action. So put any role gate in `config.roles` as well, confirm each item through `fetch()` before acting on it (outside a real action that reaches only what `access:` allows), and never write to the App's tables from `request.body.items` alone.

**The body.** Informer checks the roles once, then read access and the permission on each item, and posts only the items the person may act on. On a selection where the person holds `permission` on none of the items they can read, it answers `403`, and where none of those offers the action (a draft offers none) `409`, without calling the route:

```json
{ "kind": "dataset", "items": [{ "id": "6f1c…", "name": "Orders", "kind": "dataset" }], "values": { "depth": 2 } }
```

`kind` is the kind of the page or list it was chosen from; each item carries its own, since an action on Reports and Ad Hoc Queries may act on both in one selection. A selection posts 1 to 100 items. `values` is the form's values, or `{}`; check them yourself. `item.id` is the item's id, never its `owner:slug`.

**Reading the items.** Until the handler finishes, `fetch()` may read the items it was handed, as the person and without an `access:` entry, but only these paths under each item's address:

| Kind | What `fetch()` may read |
|---|---|
| Dataset | `GET datasets/<id>`, `/fields`, `/data` and `/export/*`, and `GET` or `POST` `/_search` |
| Ad Hoc Query | `GET queries/<id>` and `/fields` |
| Datasource, Report, Job | `GET datasources/<id>`, `reports/<id>` or `jobs/<id>`: the item alone |
| Library | `GET libraries/<id>/files`, `/files/*` and `/files/*/contents`. Not `libraries/<id>` itself, whose representation embeds its Integration's headers |

Nothing else, of these items or their kind, unless `access:` whitelists it: a deployed action that calls `jobs/<id>/history` or `libraries/<id>` gets `403`. The access ends when the handler finishes, its `respond()` background work included, and a call to the same route from anywhere else (the App's own page, `curl`) gets no such access, only what `access:` allows, so don't build an action that also serves as a page route. Paths are relative to `/api/`, as everywhere in `fetch()`.

**The answer.**

| Field | Meaning |
|---|---|
| `message` | What Informer shows afterward. When absent, a plain "Done", except where `open` moves the person in place, which shows nothing: arriving there is the confirmation |
| `skipped` | On a selection, how many items the route left out. Informer adds the ones it left out itself and shows the total |
| `open` | Where Informer goes next: `{ path }`, a page of this App from its root (starting with one `/`, never `//` or `/\`, and no backslash or whitespace), or `{ link, params }`, an app interface's handoff link such as `tickets.create` (see `app-interfaces.md`), resolved as this App's own handoff links are, never to this App itself |

An action names no other App and no URL directly: `{ link, params }` reaches whichever App the tenant chose for the interface. Where no App takes the link (none implements it or is chosen as its default, the person can't open it, or the interfaces haven't loaded yet) the action still answers `200` with its message, and Informer GO opens a page that says why. A link the interfaces don't define, or params the link refuses (with a default App or without one), is the route's mistake and answers `500`, as any other `open` shape does. **That `500` comes after the handler has finished, and everything it did stands**: its database writes, anything it changed in Informer through `fetch()` (each call commits on its own), and its outside calls. The person, shown an error, may choose the action again and repeat them. Check `open`, and `params` against the interface, before doing the work. A `4xx` the route returns (`return { status: 422, body: { message } }`) is the action's answer, its `message` shown. A `401`, a throw or a `5xx` answers `502` with the route's message (and its `correlationId`, when the body carries one), and a handler past `config.timeout` `504`. The person waits for the answer: for long work, start it with `respond()` and answer at once, saying where its result will appear.

**Below 2026.2.0** the server ignores `config.action` and `form`: the route deploys as an ordinary `POST` and no menu item appears. There is no `platform.capabilities` flag for it, so declare `requires: { informer: '>=2026.2.0' }`. `npm run dev` adds nothing to Informer's menus either: test an action against a deployed App, after its entry is accepted.

## Using `notify()`

Enqueue a push notification. Returns immediately; delivery happens asynchronously. The notification carries this app's name, and tapping it opens this app, optionally deep-linking via `path`. Only users who can open the app receive it (**2026.2.0+**; older servers deliver to anyone named).

### Who to notify (**2026.2.0+**; below it, a username string only)

Say who, and `notify()` works out what kind of person that is. Never branch on whether the recipient is an Informer user or one of the app's own accounts (`accounts:` — see `accounts-and-login.md`):

```javascript
await notify(request.user, { title: 'Export ready' });        // whoever made this request
await notify(order.placed_by, { title: 'Order shipped' });    // request.user.id ?? request.user.username, saved earlier
await notify('jane', { title: 'Order needs approval' });      // an Informer user by username
```

| Recipient | Reaches |
|-----------|---------|
| `request.user` — or `run.user` in an agent tool | That person |
| An id string — the `request.user.id` your code saw | The account of this app with that id. An Informer user's id reaches them as their username does |
| `account:<id>` — the recipient the Outbox and the messages API show for a message to an account | The same account as its bare id |
| A username string | That Informer user, whether or not they have ever opened the app |
| `{ account: id }` | The account with that id and no one else. An id that is no account of this app goes `dead`, where a bare string would be tried as a username. Throws when `id` is not a uuid |

To notify someone later, store `request.user.id ?? request.user.username` and pass it back as it is. If the same value is also a key your code looks up from elsewhere, store `request.user.username ?? request.user.id` instead: `notify()` takes it just as well, and it does not change between requests. An app account always has an `id`; an Informer user has one only on a request from the app's own pages on an origin-mode server, and none under `npm run dev`, in `channels/` handlers, on a path-mode server, or when an App API key, an outside application's sign-in or another App's `request()` calls the route. A string that is the id of one of this app's accounts is that account; any other string is a username, so either value reaches the right person.

**Below 2026.2.0** `notify()` takes a username string and nothing else (bulk items take `username`): pass `request.user.username`. App accounts are 2026.2.0 themselves, so below it there is none to reach.

Where it arrives depends on the server — read `platform.originMode` in the handler bag (`window.__INFORMER__.platform.originMode` on the page):

- **Origin mode, 2026.2.0+:** the recipient's **installed** copy of this app — added to the Home Screen, or installed from the browser — with notifications turned on. Installing the app is how a user opts in, and the notification shows the app's own icon and name. A user who has not installed it and turned notifications on receives nothing, so check `subscribed` and fall back to `email()`.
- **Path mode, or any server below 2026.2.0:** the recipient's Informer GO phones (FCM).

> **Migrating an App that already calls `notify()`.** When an origin-mode server moves to 2026.2.0, the App's notifications stop reaching Informer GO phones. There is no fallback to GO: a recipient with no subscription for this App gets nothing, and the message goes `dead` at once. Users subscribe only through the platform banner or the App's own `enable()` button, so an App with neither reaches nobody after the upgrade. Declare `notifications: true` (or add your own button, below) and handle `subscribed === false`.

```javascript
// Single notification
export async function POST({ notify, email }) {
    const { id, subscribed } = await notify('jane', {
        title: 'Order Shipped',
        body: 'Your order #1234 has shipped!',
        path: '/orders/1234'     // optional deep link within this app
    });
    // === false, not !subscribed: below 2026.2.0 it is undefined
    if (subscribed === false) await email('jane@acme.com', { subject: 'Order Shipped', html: '<p>Your order #1234 has shipped!</p>' });
    return { notificationId: id };
}
```

An App that cannot work below 2026.2.0 can instead declare `requires: { informer: '>=2026.2.0' }` in `informer.yaml` (see `informer-yaml.md`); then `subscribed` is always present, but the App no longer deploys to older servers.

**Bulk notifications** — pass an array to send multiple in a single call:

```javascript
const { ids, queued, unsubscribed } = await notify([
    { username: 'jane', title: 'Report Ready', body: 'Your Q1 report is ready' },
    { username: 'bob', title: 'Report Ready', body: 'Your Q1 report is ready' },
]);
// unsubscribed: recipients with nowhere to receive it (2026.2.0+; absent below)
```

**2026.2.0+:** an item takes `to` in place of `username` — any recipient from the table above (`{ to: order.placed_by, title: … }`, `{ to: request.user, title: … }`). `username` still works and is read the same way, and `account` is the explicit form. An item with no recipient rejects the whole call, before anything is queued. `unsubscribed` names each recipient as the app gave it: the string, or a user object's username (its id when it has no username).

**Parameters (single):**

| Parameter | Type | Description |
|-----------|------|-------------|
| `to` | string \| object | Who to notify — see "Who to notify" above. Below 2026.2.0, an Informer username string |
| `message.title` | string | **Required.** Notification title |
| `message.body` | string | Notification body text |
| `message.path` | string | Deep link within the app (e.g. `/orders/123`). Resolves against this app's view URL on tap. |
| `message.data` | object | Custom data (values coerced to strings). Keep it small: an installed app's notification must fit in about 4 KB. The keys `appId`, `appName` and `appPath` are the platform's — values the app sets for them are replaced or dropped, so deep-link with `path`, not `data.appPath`. |

**Bulk:** Array of `{ to, title, body, path?, data? }` objects (`username` or `account` in place of `to`).

Messages are retried up to 3 times on failure, then moved to `dead` status. **2026.2.0+:** some failures go `dead` at once, since retrying cannot fix them — the recipient is not a user or not an account of this app, their account is disabled, they cannot open the app, an app account's sign-in has ended, they have no device to receive it (`subscribed: false`), every device it was sent to is gone, the notification was refused as too large, or the License Manager could not say whether it was delivered (`504 lm_indeterminate`; a notification is sent at most once). A License Manager older than 3.3.5 answers every Informer GO send failure that way, so against it nothing is retried. Message history is viewable via `GET /api/apps/{id}/messages`.

### Helping users opt in (**2026.2.0+**, origin mode)

**Declare it in `informer.yaml`** so the platform helps users opt in: Informer GO shows a bell in the app's title bar that walks them through installing it, and the installed app shows a banner ("Get notifications from {app}?" — Turn on / Not now) each time it opens while notifications are off, until the user turns them on, picks Not now, or the app calls `disable()`. Older servers ignore the key.

```yaml
notifications: true
```

Or keep the Informer GO install offer and drop the banner, when the app offers its own button:

```yaml
notifications:
  prompt: false
```

`{ prompt: true }` (or `{}`) is the same as `true`; `false` and `null` are the same as leaving it out. Anything else, including an unknown key inside the object, fails the deploy with a 400. The declaration drives only the banner and the GO install offer: `window.__INFORMER__.notifications` is on the page either way.

**Your own button** — `window.__INFORMER__.notifications` (installed app only; call `enable()` from a click handler, since the browser asks for permission inside the user's gesture). Feature-detect it: below 2026.2.0 it does not exist.

```javascript
const n = window.__INFORMER__.notifications;
const state = n ? await n.status() : 'unsupported';
// 'not-installed' | 'unsupported' | 'blocked' | 'off' | 'on'
if (state === 'off') {
    button.onclick = async () => {
        // resolves the new status; 'blocked', 'off' and 'unsupported' are not errors
        const next = await n.enable().catch(err => { showError(err.message); return null; });
        if (next && next !== 'on') showHint(next);
    };
}
// n.disable() turns them off again (resolves 'off')
```

`'not-installed'` means a browser tab or the app inside Informer GO — installing is the opt-in, so show install guidance there, not a button. Every method resolves `'unsupported'` on a path-mode server, and for sessions that act for someone else or have no one to notify: a share link, an admin impersonating a user, and a draft preview (the App Builder's `-draft` origin is not the installed app). A person signed in with one of the app's own accounts (`accounts:` — local, OIDC or a connected realm) turns notifications on like an Informer user. Web Push goes through the License Manager's relay, so on a server whose License Manager connection is configured offline every method resolves `'unsupported'` too. Where the License Manager has no relay (one older than 3.3.5), `GET /_app/push` answers `501 web_push_unavailable`: no banner shows and `enable()` resolves `'unsupported'`. Either way nobody can subscribe, so the `email()` fallback carries everything. The installed app never subscribes on its own; on load it only repairs a subscription the browser already holds, so a user's "off" stays off.

**An app account's notifications last as long as the sign-in that turned them on.** Signing out, a password reset or disabling the account ends them, and `notify()` then answers `subscribed: false` (the message goes `dead`: "sign-in to this app has ended", or "has no notification subscription for this app" once realm sign-outs have ended every device it stored). A local or OIDC account that signs out on one device is signed out on all of them, so its other devices go quiet too; a realm account signs out one device at a time. A realm account's also end, on every device, when the realm's directory removes the person, an administrator changes how the realm signs people in, or the tenant's second-factor policy changes. Delivery asks the realm's connected directory about a realm account at most once a day (a realm with none connected is not asked), so a removal nothing reported to Informer can take up to a day to stop them (that message goes `dead`: "sign-in to this app has ended (directory-absent)"). While the directory cannot answer, a message to a realm account stays `pending` with "The realm directory did not answer", using none of its attempts, and goes `dead` only once it is an hour old. A session that only ran out ends nothing. Signing in again and opening the installed app restores them with no second "Turn on", and deleting the account removes its subscriptions. Nothing for the app to write: no cleanup at sign-out, no re-subscribe at sign-in.

**A shared device belongs to whoever turned notifications on.** When someone else opens the installed app on that browser, Informer users included, the load-time repair is refused (`PUT /_app/push` answers `409 subscription_belongs_to_another`), the first person stops receiving there, and the page shows the second person `'off'`, with the banner when the app declares it, so they can turn on their own. `enable()` from a click takes the browser over.

**An app that ships its own service worker** must add `importScripts('/_app/push-sw.js');` to it, or its worker replaces the platform's and notifications never show. The failure is silent: `enable()` still subscribes and resolves `'on'`, and `notify()` reports `subscribed: true`, but nothing appears. The platform owns the app's push subscription: one the app makes itself, with its own VAPID key, is replaced the next time the app opens — always send through `notify()`.

**Not emulated in dev.** Under `npm run dev`, `notify()` logs to the console and resolves `{ id }` with no `subscribed` (the 2026.2.0 recipients need plugin **2.16.0+**; below it the dev `notify()` takes a username string only, and throws on `request.user` and on a bulk item's `to` or `account`, so pass `request.user.username` there), and `window.__INFORMER__.notifications` is absent, so the feature-detect above lands on `'unsupported'`. Test delivery on a deployed origin-mode server, with the **published** app installed and opened as yourself, not the draft preview.

## Using `email()`

Enqueue an email for delivery via the tenant's configured mail transport (SMTP, Gmail API, Microsoft Graph). Returns immediately with the message ID.

```javascript
export async function POST({ email, request }) {
    const { id } = await email('jane@acme.com', {
        subject: 'Invoice #1234',
        html: '<h2>Invoice</h2><p>Amount due: <strong>$1,500</strong></p>'
    });
    return { emailId: id };
}
```

**Bulk emails:**

```javascript
const { ids, queued } = await email([
    { to: 'jane@acme.com', subject: 'Monthly Report', html: '<p>See attached</p>' },
    { to: 'bob@acme.com', subject: 'Monthly Report', html: '<p>See attached</p>', from: 'reports@acme.com' },
]);
```

**Parameters (single):**

| Parameter | Type | Description |
|-----------|------|-------------|
| `to` | string | **Required.** Recipient email address |
| `message.subject` | string | **Required.** Email subject line |
| `message.html` | string | HTML email body |
| `message.from` | string | Sender address (defaults to tenant's configured default) |

**Bulk:** Array of `{ to, subject, html, from? }` objects.

## Using `crypto`

Host-backed cryptographic helpers, available in server routes, webhooks, and agent tools alike. **Every method is async** — `await` them — except, on **2026.2.0+**, `randomUUID` and `getRandomValues`, which are synchronous (an `await` in front of `randomUUID` still works). From 2026.2.0 the same object is also the global `crypto`. Under `npm run dev` the argument's `crypto` stays async and has no `getRandomValues` (plugin 2.16.0 included), so keep the `await` on `randomUUID()`, which works on every version and in dev.

| Method | Description |
|--------|-------------|
| `crypto.hmac(algorithm, key, data, encoding?='hex')` | HMAC digest |
| `crypto.hash(algorithm, data, encoding?='hex')` | Plain digest (e.g. `sha256`) |
| `crypto.randomUUID()` | RFC 4122 v4 UUID (synchronous on **2026.2.0+**) |
| `crypto.getRandomValues(typedArray)` | Fills an integer typed array with secure random values and returns it, synchronously, at most 65,536 bytes per call. **2026.2.0+** |
| `crypto.randomBytes(length, encoding?='hex')` | Random bytes (length capped at 1024; lengths ≤ 0 are silently clamped to 1) |
| `crypto.timingSafeEqual(a, b)` | Constant-time compare; `false` on length mismatch. **Throws on `null`/`undefined` inputs** — guard missing headers with `\|\| ''`. Use instead of `===` for secrets/signatures. |
| `crypto.verifyHmac(algorithm, key, data, signature, encoding?='hex')` | Compute HMAC + constant-time compare → boolean. The safe way to verify webhook signatures. **Throws on a `null`/`undefined` signature** — guard a missing header with `\|\| ''`. |
| `crypto.verify(algorithm, data, signature, publicKey, signatureEncoding?='base64')` | Verify an asymmetric (RSA/ECDSA) signature against a PEM key → boolean |
| `crypto.encrypt(plaintext, key)` | AES-256-GCM → self-describing `iv:tag:ciphertext` (base64). `key` is any passphrase (hashed to 32 bytes). |
| `crypto.decrypt(payload, key)` | Reverses `encrypt`; throws on a malformed payload (not `iv:tag:ciphertext`), wrong key, or tampering |

```javascript
const sig = await crypto.hmac('sha256', secret, payload, 'hex');
const id = await crypto.randomUUID(); // keep the await: below 2026.2.0 and under `npm run dev` it returns a Promise
const ok = await crypto.verifyHmac('sha256', secret, request.rawBody, header);
const token = await crypto.encrypt(JSON.stringify({ userId: 7 }), env.APP_SECRET);
const { userId } = JSON.parse(await crypto.decrypt(token, env.APP_SECRET));
```

## Using `extractText()`

Extract plain text from a base64-encoded file on the host, using the platform's bundled parsers. The isolate has no npm, so this is the way to read a PDF or Office document into text. Async (it crosses the isolate boundary), so `await` it.

```javascript
const text = await extractText(base64Bytes, 'application/pdf');
```

| Content type | Result |
|--------------|--------|
| `application/pdf` | Extracted page text (empty for a scanned, image-only PDF) |
| Excel (`.xlsx`, `.xls`) | One CSV block per sheet, under a `### Sheet: <name>` heading |
| Word (`.docx`) | Extracted document text |
| `text/*`, `application/json`, `application/csv`, `application/xml` | Returned unchanged |

Any other content type (including images) throws. A workbook sent as `application/msexcel` or `application/x-msexcel` reads as Excel too (**2027.2.0+**; it throws as unsupported before). When the server cannot read the file in the time the call has left, or right now, it throws a `503` whose error carries `retryAfter` seconds (**2027.2.0+**, `streams.md`). For a PDF or image you want an agent to read **natively as a document** (layout, scanned pages) rather than as text, return it from a tool with the `$file` convention instead (see `agents.md`).

## Imports

Files under `server/`, `webhooks/`, `tools/`, `mcp/`, `channels/`, and `embeddings/` are bundled at deploy by an esbuild plugin that resolves imports **only against the app's own library** — the host filesystem and `node_modules` are invisible.

**Use relative imports only** (`./foo`, `../shared/util.js`); implicit `.js` / `.json` / `/index.js` resolution works. The bundler rejects (and `npm run deploy` fails on):

- Bare specifiers — `fs`, `node:crypto`, `lodash`, anything not starting with `./` or `../`. Apps have no `node_modules` and no Node built-ins.
- Absolute paths (`/etc/...`, `C:\...`).
- `..` paths that escape the project root.

For HTTP, hashing, base64, and markdown, use the injected sandbox helpers (`fetch`, the `crypto` helpers, the `base64*` globals, `markdown`) — don't try to import their underlying libraries. For third-party logic, copy what you need into a project-local file and import that.

`npm run dev` uses Vite, not this bundler — a forbidden import may run in dev and only fail at deploy.

## Sandbox Constraints

Server handlers run in a sandboxed V8 isolate. This means:

- **No Node.js APIs** — no `require()`, `fs`, `http`, `process`, `Buffer`, etc. The bundler blocks these as imports (see [Imports](#imports) above); even if you got one past the bundler, the runtime has no Node module system to load it.
- **No network access** — all external calls must go through `fetch()` (which enforces the whitelist, except for the items an action's handler was handed, **2026.2.0+**)
- **`jwt` and `accounts` are host-backed** (**2026.2.0+**, async) — `jwt.sign` signs with an App key whose private half stays on the server; `jwt.verify` / `jwt.decode` check and read tokens against keys you hand over and reach no network, so fetch a signer's key set through an Integration or slot. `accounts.beginSignIn` / `finishSignIn` bind a sign-in's state to the requesting browser with a cookie and work only before the handler responds. Errors carry a stable `err.code`. See `app-standards.md`.
- **No filesystem** — use `query()` for persistence (a `cli/` command in a session reaches the person's own folders through `client.files` — `cli.md`)
- **Standard web globals from 2026.2.0** — `URL`, `URLSearchParams`, timers, `TextEncoder` / `TextDecoder`, `structuredClone`, `AbortController`, `Headers`, `Event` / `EventTarget` and `crypto.getRandomValues` (see **Web standard globals** under [Handler Structure](#handler-structure)). **Below 2026.2.0 there are none**: the isolate has JavaScript's built-ins only, so `new URL(...)` throws a `ReferenceError` (inside a `try` it fails silently); take addresses apart with a regex or string methods and build query strings with `encodeURIComponent`. On every version there is no `request.url`; read `request.path` / `request.query` / `request.params`, and `request.app` for the App's own addresses.
- **Timers end with the run** (**2026.2.0+**) — a timeout or interval still pending when the handler settles is cleared, never fired, and a pending one does not keep the handler alive. Below 2026.2.0 there are no timers.
- **`fetch()` returns binary as a base64 envelope** — a response under 400 that isn't JSON, `text/*` or an event stream (SVG and `.wasm` included) arrives as `{ status, body, encoding: 'base64', contentType, headers }`; an empty one has no `encoding`. Forward it as-is, or decode bytes with `atob()` + `charCodeAt` (never `base64Decode()`, which returns UTF-8 text). See pitfall 5 under [Using `fetch()`](#using-fetch).
- **Files and large data bypass the isolate** — `uploads` / `downloads` handles move bytes host-side (staging store ↔ Postgres ↔ browser); only `text()` / `json()` / `base64()` / `extractText()` bring bytes in, capped at 10 MB. A handle as `context.<slot>.request()` `data` / `form`, or `into`, moves bytes between the staging store and an integration host-side too. See `streams.md`. A `column()` body (**2026.2.0+**) sends a stored `bytea` value to the browser host-side as well: [Serving a stored file](#serving-a-stored-file-202620).
- **`load()` and `schedule()` hand work to the host** — a load is a task outside the isolate, so the route returns `{ id, status: 'queued' }` at once and its timeout does not bound the load. `schedule()` timers live in the server process and are lost on restart, so a minute-cron automation stays the durable sweeper. Below 2026.2.0 neither is in the bag. See `warehouse-etl.md`.
- **`embed()` is bounded** — at most 100,000 characters per call and 100 calls per handler invocation, and refused once the app's compute budget is exhausted. Every call is billed, so embed a corpus in the `embeddings/` pump, not per request. See `embeddings.md`.
- **`btoa()` and `atob()` are available** — base64 encode/decode strings (Latin-1 only, per spec)
- **UTF-8 base64 helpers** — `base64Decode()`, `base64Encode()`, `base64UrlDecode()`, `base64UrlEncode()` are async functions that correctly handle multi-byte UTF-8 characters (e.g. smart quotes, emoji). **Prefer these over `atob()`/`btoa()` for any text that may contain non-ASCII characters.**
- **`markdown(text)`** — async function that converts markdown text to HTML using `marked`. Useful for generating formatted email bodies.
- **`extractText(data, contentType)`** — async function that extracts plain text from a base64 file (PDF, Excel, Word, text/*). Throws on unsupported types (e.g. images). See [Using `extractText()`](#using-extracttext).
- **`log(message, data?)`** — structured logging with level methods (`log.info()`, `log.warn()`, `log.error()`, `log.debug()`). Writes to `app_log` in production; prints to console in dev mode.
- **128 MB memory limit** — the isolate is killed if it exceeds this
- **Wall-clock timeout** — defaults to 30s, configurable via `config.timeout`
- **Ephemeral** — a fresh isolate is created for each request; no state persists between calls (a `channels/` file that declares `config.actor` keeps one per channel instead — see `channel-actors.md`)
- **WebAssembly works** — bundle the `.wasm` bytes with the handler (for example base64 in a module, decoded to a `Uint8Array`) and compile them with `new WebAssembly.Module(bytes)` + `new WebAssembly.Instance(module, imports)`, which work on every version. **2026.1.4+**: the async entry points (`WebAssembly.compile`, `instantiate`, and their streaming forms) settle at once too, so a library with an async init (wasm-bindgen's default export, Emscripten's `instantiate`) works unchanged; **below 2026.1.4 they never settle** and the handler hangs to its timeout (billed), so call the synchronous constructors. There is no outside network to fetch a `.wasm` from — `fetch()` reaches only whitelisted Informer paths, and a `.wasm` from one arrives as the base64 envelope above — and `instantiateStreaming` only takes a `Response` you built yourself. See `wasm-workers.md`

## Calling Server Routes from App Code

Server routes are accessed through the app's view API proxy at `/api/`:

```javascript
// GET /api/orders
const response = await fetch('/api/orders');
const orders = await response.json();

// POST /api/orders
const response = await fetch('/api/orders', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ customer: 'Acme Corp', total: 1500 })
});
const newOrder = await response.json();

// GET /api/orders/abc123
const response = await fetch('/api/orders/abc123');
const order = await response.json();

// POST /api/orders/abc123/approve
const response = await fetch('/api/orders/abc123/approve', {
    method: 'POST'
});
```

Server routes use the same authentication as the rest of the app's API proxy — the view token cookie is automatically included.

## Project Structure with Server Routes

```
my-app/
  migrations/
    001-create-orders.sql
    002-create-line-items.sql
  server/
    index.js              → GET /
    orders/
      index.js            → GET,POST /orders
      [id].js             → GET,PUT,DELETE /orders/:id
      [id]/
        approve.js        → POST /orders/:id/approve
        line-items.js     → GET,POST /orders/:id/line-items
    files/
      [...path].js        → GET /files/:path+   (2026.2.0+: the rest of the path)
  public/
    favicon.svg
  src/
    main.js
  informer.yaml
  index.html
  package.json
  .env
```

## Full Example: Orders API

**Migration:**
```sql
-- migrations/001-create-orders.sql
CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    customer TEXT NOT NULL,
    total NUMERIC(10,2) DEFAULT 0,
    status TEXT DEFAULT 'pending',
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

**Server handlers:**
```javascript
// server/orders/index.js

export async function GET({ query, request }) {
    const status = request.query.status;
    if (status) {
        return await query('SELECT * FROM orders WHERE status = $1 ORDER BY created_at DESC', [status]);
    }
    return await query('SELECT * FROM orders ORDER BY created_at DESC LIMIT 100');
}

export async function POST({ query, request }) {
    const { customer, total } = request.body;
    if (!customer) {
        return { status: 400, body: { error: 'Customer is required' } };
    }
    const [order] = await query(
        'INSERT INTO orders (customer, total) VALUES ($1, $2) RETURNING *',
        [customer, total || 0]
    );
    return { status: 201, body: order };
}
```

```javascript
// server/orders/[id].js

export async function GET({ query, request }) {
    const [order] = await query('SELECT * FROM orders WHERE id = $1', [request.params.id]);
    if (!order) return { status: 404, body: { error: 'Order not found' } };
    return order;
}

export async function PUT({ query, request }) {
    const { customer, total, status } = request.body;
    const [order] = await query(
        'UPDATE orders SET customer = COALESCE($1, customer), total = COALESCE($2, total), status = COALESCE($3, status) WHERE id = $4 RETURNING *',
        [customer, total, status, request.params.id]
    );
    if (!order) return { status: 404, body: { error: 'Order not found' } };
    return order;
}

export async function DELETE({ query, request }) {
    const [order] = await query('DELETE FROM orders WHERE id = $1 RETURNING id', [request.params.id]);
    if (!order) return { status: 404, body: { error: 'Order not found' } };
}
```

**Client code:**
```javascript
// src/main.js

async function loadOrders() {
    const response = await fetch('/api/orders');
    const orders = await response.json();
    renderTable(orders);
}

async function createOrder(customer, total) {
    const response = await fetch('/api/orders', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ customer, total })
    });
    if (!response.ok) {
        const err = await response.json();
        alert(err.error);
        return;
    }
    loadOrders();
}
```

## Local Development

Server routes run locally during `npm run dev` via Vite's `ssrLoadModule()`. The Vite plugin:
1. Detects a `server/` directory in your project
2. Mounts middleware at `/api` that loads and executes your handler files
3. Passes the dev workspace connection to `query()` and proxies `fetch()` to the Informer server
4. Supports HMR — editing a server handler file takes effect immediately without restarting

No extra configuration is needed beyond having `.env` set up with `INFORMER_URL` and credentials. If your handlers use `query()`, ensure `migrations/` exists so the workspace is auto-provisioned (see `persistence.md`).

**Catch-all routes in dev, and in the `openapi.json` a marketplace publish freezes,** need plugin **2.16.0+**, which maps them as the server does. Below it `npm run dev` treats `[...path].js` as a one-segment parameter named `...path`, so a deeper path is not handled locally and goes on through the `/api` proxy to the server, and `informer-publish` / `informer-ci` freeze the route with a literal `:...path` segment and no `path` parameter. A deploy is unaffected by the plugin version: the server derives the routes from the uploaded files.

**Not emulated in dev.** The dev handler bag carries `request`, `context`, `query`, `fetch`, `respond`, `emit`, `broadcast`, `notify`, `email`, `embed`, `crypto` (every method async, no `getRandomValues`, even with plugin 2.16.0), `markdown`, `uploads`, `downloads`, `log`, `env`, and `platform` — but not `transaction()`, `extractText()`, or the `base64*` helpers. A handler that uses one of those works only against a deployed app. With plugin 2.15.0+ the dev bag also carries `jwt` and (in `server/` handlers) `accounts`, whose methods all throw (`jwt_failed`, `accounts_unavailable`) with a message to deploy; with older plugins both are `undefined` in dev. `config.crossSite`, `public:` serving and allowed sites are not mirrored either (`platform.capabilities.publicAccess` / `accounts` / `embedding` are `false`) — see `app-standards.md`. `config.action` adds nothing to Informer's menus in dev, and `fetch()` there reads as the developer with no whitelist and no grant, so it reaches more than a deployed action can: a read that works in dev may answer `403` once deployed. Test actions against a deployed App. From plugin 2.11.0 the dev server also runs `channels/` handlers (`join` / `joined` / `leave` / event exports) and the page's `send()` — see `channels.md`.

**`column()` in dev** needs plugin **2.16.0+**, which reads the value from the dev workspace in slices and answers byte ranges as the server does. Below it `column` is `undefined` in the dev bag, so the `typeof column === 'function'` fallback above is what `npm run dev` takes. A deploy is unaffected by the plugin version.

`embed()` is present but throws: the dev mirror reports `platform.capabilities.embeddings === false` and the pump never runs locally, so an app sees in dev exactly what it sees on an install without the feature — a written explanation rather than a bare "embed is not a function". **Feature-detect on `platform?.capabilities?.embeddings`, not `typeof embed`**, which only distinguishes an older server (no `embed` at all) from a newer one; keep the optional chaining, since an older server has no `platform` either. See `embeddings.md`. **2026.1.4+**, plugin **2.12.0+**: `informer({ mock: { platform: { capabilities: { embeddings: true } } } })` binds the dev `embed()` to the deployed app's `_embed` route instead; what that needs, costs, and does not do is under Feature detection in `embeddings.md`.
