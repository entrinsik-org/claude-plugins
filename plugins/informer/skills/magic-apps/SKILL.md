---
name: magic-apps
description: Building Informer Apps with local Vite development. Covers the dev/publish workflow, dependency slots ("Accessing Your Dependencies"), and references for server routes (`server/` handlers, config.cache, ETag/304, web globals (URL, timers)), push notifications, webhooks (one URL for every customer, such as Slack's: `env.<KEY>.relay`), persistence, row and column security on an App's database, actions on Informer's items and menu entries (`config.action`, `contributes:`, Settings > Menus), moving a server plugin's screens to an App ("migrate my plugin", AngularJS), plugins and views (other Apps' pages framed in an App, `plugins: true` slots, `mountView()`, Manage › Plugins), app interfaces and public events (tickets@1, handoffs, Settings > Default apps), embedded AI copilots (replacing `openChat()`/`registerTool()`/`showCopilot()`), event-driven agents, per-person automations (`runAs: user`), MCP tools (`ask()`) and App skills, live WebSocket channels and channel actors (games, shared boards), framing by allowed sites, cross-site forms, JWT keys, outside sign-ins (`accounts.beginSignIn`), LTI 1.3, organization sign-in on the App's page (`accounts.tenant`, SSO, SCIM user fields), staged uploads/downloads, vector embeddings, widgets, `inf` CLI commands (`cli/`, `--watch`, terminal views), PDF export, informer.yaml schema (Dataset slot row filters), app-to-app API and openapi.json contracts, and the UI quality bar (mobile-first, no layout shift, TanStack Query freshness, icons).
---

# Informer App Development

## What is an Informer App?

An Informer App is a custom HTML/JS/CSS application that runs inside Informer. It can:
- Query Informer datasets (Elasticsearch-indexed data)
- Execute saved queries
- Make authenticated requests to external APIs via integrations (Salesforce, etc.)
- **Store and query its own data** in a dedicated Postgres workspace (with SQL migrations)
- **Run server-side JavaScript handlers** in sandboxed V8 isolates (with direct DB access)
- Add **actions to Informer's own menus**: a `server/` route that runs on Datasets, Reports, Jobs and other items from an item's page, a row's menu, or a selection, each its own entry or several under a `group` (`config.action`, 2026.2.0+)
- Propose **entries in Informer GO's user menu and search** that open one of its pages, shown once a superuser accepts them in Settings > Menus (`contributes:`, 2026.2.0+)
- **Take over a server plugin's screens**: its actions, its pages and its navigation entries, once AngularJS is gone (2026.2.0+)
- **Maintain vector embeddings** over its own data declaratively (platform embedding pump + pgvector) for semantic search (Informer 2026.1.4+)
- **Move files and large result sets** (CSV imports, attachments, big exports) without the bytes touching the app's sandbox — staged uploads/downloads (2026.1.4+)
- Render charts, tables, and interactive visualizations
- Build an **embedded AI copilot** into its own UI: a streaming chat that sees what the user is looking at and acts through the App's own routes
- Define **AI agents** that react to events, execute tools, and chain together for automated workflows
- Give people **commands in their terminal** (`cli/`, run with the Informer CLI `inf`), including ones that read and write files in a folder on their computer (2026.2.0+)
- Push **live updates** to every open page over a WebSocket Informer owns for it, and take messages back from the page over the same socket (channels — 2026.1.4+, origin-mode servers), with an optional **channel actor** that keeps one live, stateful sandbox per channel and a server-driven tick (games, shared boards)

Apps are stored in Informer libraries and served through the Informer UI. (You may see the term "Magic Report" in older documentation — Apps are the current name for the same concept.)

## Reference Index — when to load which file

This file is the orientation layer. Most topics have a dedicated reference under `references/` — load the reference into context the moment the user's request lands in that topic.

| User intent / signal | Load this file |
|---|---|
| Writing handlers under `server/`, working with `query` / `transaction` / `fetch` / `respond` / `notify` / `email` / `log` / `crypto` / `jwt` / `accounts` / base64 / markdown / `env` / `request` / `request.callerApp` / sandbox constraints; web globals in handlers — `URL`, `URLSearchParams`, `setTimeout`, `TextEncoder`, `structuredClone`, `AbortController`, `Headers`; serving a file stored in a `bytea` column to the page with a `column()` body — "serve the uploaded files", "show the stored image / PDF", "the video won't seek", "the file is too big to return", byte ranges; one handler for paths of any depth — "serve these files", "nested paths", "wildcard route", `[...path].js`; push notifications and their opt-in — "notify users", "push", "turn on notifications", `notifications:` in informer.yaml, `__INFORMER__.notifications`, an app service worker; an action on Informer's own items — "add a menu item to Datasets", "run it on the selected Reports", "a button on a Job's page", `config.action`, `export const form`, `/api/app-entries` | `references/server-routes.md` |
| Making a `GET` route cheaper or faster when it is read far more than its data changes — "cache", "ETag", "304", a polling dashboard, a catalog every page loads, a CDN in front of a public App; `config.cache` (`ttl` / `vary` / `tables` / `edge`), what invalidates it and what needs a `ttl` | `references/response-cache.md` |
| Receiving external callbacks (Stripe, GitHub, Slack, Gmail push) under `webhooks/`, HMAC verification, getting a webhook URL (minting/revoking webhook tokens, **Copy URL** in the admin panel, `401 Webhook token …` errors), a provider with one webhook URL for every customer (the License Manager's relay, `env.<KEY>.relay`) | `references/webhooks.md` |
| Storing app data — `migrations/`, dev-workspace lifecycle, `workspace:init` / `:migrate` / `:reset`, CRUD example | `references/persistence.md` |
| Declaring embedding use cases under `embeddings/`, vector search over workspace data, `embed(name, text)`, chunking profiles, pgvector columns in app migrations | `references/embeddings.md` |
| Building or polishing any screen — the mobile modes (inside Informer GO, home-screen tile, browser tab, widget card) and the screen-by-screen phone layout pass, dialogs that shift, skeletons, stale UI after an action (empty states, dropdowns, counts), TanStack Query, sortable tables / AG Grid, spacing and vertical rhythm, icon brightness and the home-screen/PWA icon set; also when to load the `frontend-design` plugin | `references/ui-quality.md` |
| Building a WAREHOUSE / ETL app — the sync-route pattern (one atomic entry point; per-table only when safe), the `load()` spec (replace/append/**upsert** with key + prune, multi-table `into` maps for atomic header/line publishes, scoped prune, targeted `deletes` for rows the source says were removed, `dryRun` validation, batch hooks, page walkers, `onComplete`/`onLoaded`/`emit`), load receipts, `automations:` schedules, the task-ledger/SSE surface, what the warehouse's own UI must cover | `references/warehouse-etl.md` |
| Declaring SEMANTICS for a workspace database — `semantics.yaml` (structure: types/units/enum values + quick-dev inline labels, `decimals`, computed `expr`, `bins`), `semantics.<locale>.yaml` strings-only overlays, categories and declared links, the `exposure` policy (open vs curated sources), description-vs-COMMENT channels, how customer overlays layer on top after install | `references/semantics.md` |
| Deciding WHO SEES WHICH ROWS AND COLUMNS of an app's own tables once its Datasource is shared — `share:` in informer.yaml (variables, row rules, column rules with flags and masks), hand-written row-security policies with the `inf_*` helpers, masked views, the views/matviews that leak, what an admin then does in Manage › Data access | `references/data-security.md` |
| Writing a walker against a SPECIFIC integration (QuickBooks, Salesforce, …) — per-connector traps: hidden inactive rows, pagination quirks, incremental watermark fields, deletion detection | `references/connector-gotchas.md` |
| Declaring `widgets:` in `informer.yaml`, building self-contained HTML cards under `public/widgets/`, iframe quirks | `references/widgets.md` |
| Building an AI copilot or chat into the App, any LLM call (`_chat` / `_completion` / `_object`), `useChat` / `DefaultChatTransport`, client tools and tool approvals, calling a model from a `server/` route, moving off `openChat()` / `registerTool()` / `showCopilot()`, an attached App's tool that asks the person (`elicitation`, `_answer`) | `references/copilot.md` |
| Declaring `agents:` in `informer.yaml`, writing `tools/*.js`, `emit()` chaining, cron, toolkits/assistants integration, who an agent acts as (`run.user`), agent REST API, the `loadSkill` tool when the App has skills | `references/agents.md` |
| Live updates to open pages and messages back from them — "real-time" / "push" / "stop polling" / presence / typing / chat / cursors; `broadcast(channel, event, payload, { replay })` from a handler, the `channels:` relay block (`on` required), gated channels under `channels/` (`join` / `joined` / `leave` / event exports, `config.roles`), `@user/<username>`, wildcards (`rooms/*`), `__INFORMER__.channel(name, { since }).on(event, fn)` / `.send(event, payload)`, `connected`, frame `seq` and replay after a reconnect, `replay_gap`, `platform.originMode`, `origin_mode_required` | `references/channels.md` |
| State kept between channel messages, or something on a clock — a multiplayer game loop, a shared whiteboard, a presence roster, an auction or countdown the server owns, "tick N times a second"; a `channels/` file with `config.actor`, `start` / `tick` / `stop` / `snapshot` exports, `restored`, `request.member`, calls one at a time, `unavailable`, `__INFORMER__.serverNow()`, `ACTOR` / `ACTOR_IDLE` billing, `platform.capabilities.channelActors` | `references/channel-actors.md` |
| Moving FILES or large result sets — CSV/Excel import into a workspace table, an attachment into a `bytea` column, a big CSV/JSON/JSONL export, "upload" / "download" / "save as" / "import"; `__INFORMER__.upload(file)` on the page, `uploads.get(id)` → `copyInto()` / bytea parameter / `text()`, `downloads.create()` → `fromQuery()` / `writeRows()` / `return dl` / `dl.url`, the 10 MB inline cap; watching a transfer (`onEvent`, `task.created`), `__INFORMER__.streams` list/status/discard, forwarding a staged file to an integration (`context.<slot>.request()` with a handle as `data` / in `form`, or `into`) | `references/streams.md` |
| Exposing tools to outside AI clients (Claude, ChatGPT, Claude Code, Cursor) — the `mcp/` folder, why the folder is the decision, writing for a caller with no context, the per-app endpoint, connecting (client metadata documents, dynamic registration, the tenant switch, "can't sign in here"), who a tool runs as, `export const needsApproval` for copilots that attach the App, tools that ask the person (`ask()` / `askUrl()`, elicitation), curl-testing MCP 2026-07-28 and 2025-era | `references/mcp.md` |
| Teaching an AI how the App's work is done — skills, `SKILL.md`, `mcp/skills/<name>/`, frontmatter rules, `metadata.roles`, deploy failures and warnings under `mcp/skills/`, how skills reach MCP clients, Informer's chat and the App's agents (`loadSkill`) | `references/skills.md` |
| Commands people run from a terminal or a script — "CLI", "`inf`", "add a command", "sync / import / back up a folder", "watch a folder", "a board / dashboard in the terminal", CI calling the app; the `cli/` folder, `export const cli` / `confirm` / `roles` / `complete` / `watch`, schema → arguments, `reply()` / `follow()`, `run.client` / `run.timeZone`, sessions with `client.files` / `prompt` / `progress` / `display` and folder `access: read \| write \| mirror`, interactive views (`render` / `actions` / `event` / `loaders`), output and `--json`, `inf install`, App API keys for CI, limits | `references/cli.md` |
| Deep `informer.yaml` work — `dependencies:` slot field reference, app-sourced `integrations:` (an app declares and owns an Integration — OAuth, `$env` secrets, icons), row filters on a Dataset slot via `$user.*` (multi-value / any-of matching, Default Value fallback, failing closed, every search path), modernizing a legacy `access:` block, `defaultBinding` lookup, declaring env-var keys with `env:`, the `notifications:` push opt-in; SQL parameters in a datasource slot's `query()` (`$name`, `params`, `inputs`, `language`); `keys:` / `embedding:` shapes, `clientCredentials` / `clientAssertion` / `$env` Integration addresses, `env:` values needing `app:manage`; the `target: interface` slot fields; menu entries and search pages — "add it to the user menu", "make search find this page", `contributes:`, Settings > Menus, `/api/app-contributions`, deep pages (`/apps/{id}/<path>`) and GO's address following the App | `references/informer-yaml.md` |
| App-to-app/pack APIs — fetching a target's contract (`openapi.json`), typed dev bindings (`.informer/app-deps.d.ts`), public-vs-internal routes, and making your own App integratable (`description`/`schema` exports, `config.api = 'public'`, root `API.md`) | `references/app-api.md` |
| One App reacting to another App's events, or working with whichever App the tenant uses for a job — "when a ticket closes in X, do Y", "file it in their help desk, whatever it is", `public: true` events, `on: <slot>.<event>`, `automations:` with `on`; implementing an interface (`implements:`, `config.implements`, mapping links to pages); `target: interface` (`interface: [tickets@2, tickets@1]`, `all: true`, `major()`, `unset` / `gap` / `none` / `several`, `interface_route_not_public`, `interface_operation_unsupported`), Settings > Default apps, `/api/app-defaults`, `/api/app-interfaces`; handoffs (`__INFORMER__.handoff()`, `returnTo`, `handoffReturn()`); `request.callerApp`; other Apps' pages inside yours chosen by its managers ("panels other apps add", `plugins: true`, Manage › Plugins, `__INFORMER__.plugins()` / `mountView()`, `view_consent_required`) and your page inside another App's (`views:` under `implements:`, `__INFORMER__.view`) | `references/app-interfaces.md` |
| Doing something for each person on a schedule with their own data — "email me a brief every morning", "check my orders hourly", a per-person digest; `runAs: user` on an `automations:` entry, `__INFORMER__.automations` (`request` / `list` / `stop`), the approval sheet or window and its reach list, **Acting as you**, `request()` codes (`popup_blocked`, `bad_interval`, `consent_required`, `limit_reached`, …), changing a schedule or turning a stopped one back on, the 15-minute floor and 5-per-person cap | `references/person-automations.md` |
| Moving a server plugin's AngularJS screens to 2026.2.0 — "migrate my plugin", "replace the plugin's page", a plugin's action on Reports or Datasets, its navigation entry or Administration tile, `server.client('angularjs')`, `entityAction` → `config.action`; which jobs stay a plugin (engine work) and which become an App | `references/plugins-to-apps.md` |
| In-gallery app docs (`docs.html`), in-app `?` help button, `README.md` fallback; Help, About or Manage links in the App's own header (`__INFORMER__.meta.open()` / `links()`, the `meta:` block) | `references/docs-html.md` |
| Looking up the raw API surface behind the typed-slot proxy (still useful when something fails) | `references/api-reference.md` |
| HTML/CSS/JS starter snippets, theme-variable patterns, CSS Modules for React | `references/app-templates.md` |
| People sign in with their organization's identity provider (Entra, Okta, Google, SSO) on the app's own page with no Informer screens — `accounts.tenant`, `/_auth/providers`, the app's Single sign-on section, Informer users vs app accounts; department, manager or location from the identity provider or SCIM (custom user fields, who may read them); public pages & anonymous API routes (`public: true`, `server/public/**`), the app's OWN sign-up/login (`accounts.issuers.local`, `/_auth/*`), password reset, OIDC/SSO (`/_auth/oidc/{name}`), Sign in with Apple names and emails (`responseMode: form_post`), "Sign in with Informer" (`/_auth/informer`), accepting other apps' users (`accounts.accept`), the unified `request.user`, notifying one of the app's own accounts; NOT outside sign-ins, `crossSite`, JWT or embedding (those are `app-standards.md`) | `references/accounts-and-login.md` |
| Another site shows the App in a frame — "embed in Canvas / Moodle / a portal", a blank iframe, `embedding:`, Manage › Allowed sites, `frame-ancestors`; signing a token someone else checks or checking one another party signed — "JWT", "JWKS", "verify an id_token", `keys:`, `jwt.sign` / `jwt.verify` / `jwt.decode`, `/.well-known/jwks.json`; a sign-in that leaves the App and comes back — `state` / `nonce`, `accounts.beginSignIn` / `finishSignIn`; a form another site posts — `config.crossSite`, `cross_site_not_accepted`; an Integration with `clientAssertion` or `$env.KEY` addresses; who may set Secrets and Allowed sites (`app:manage`); "LTI", an LMS gateway | `references/app-standards.md` |
| Running a WASM library or Web Worker in the sandbox (DuckDB-WASM, sql.js, ffmpeg.wasm, pdf.js, ONNX) — the blob-worker pattern, bundling wasm locally, `new Worker` failing with origin `'null'`, external extension fetches; WASM inside a server-side handler or channel actor (bundled bytes, `new WebAssembly.Module`, async `instantiate` settling only on 2026.1.4+) | `references/wasm-workers.md` |

The sections that **stay in this file** are the ones nearly every project touches: bootstrapping, local-dev essentials, the dep-access centerpiece, the small surfaces (App Context, HTML5 routing, App Roles, PDF Export). Everything else is one click away in `references/`.

## Feature floors — which Informer release has what

Customers run a spread of Informer versions, so every newer feature carries the release that first shipped it. Pin the target version before proposing anything (After bootstrap, step 1), then read this table against it. A feature whose row is newer than the target is unavailable there: say so, offer the fallback its reference names, and never emit the API hoping the server is newer.

| Feature | Since | Reference |
|---|---|---|
| Bare `/api/{path}` app routes; per-app origins (origin mode) | 2026.1.2 | `references/server-routes.md` |
| Datasource slot `query()` binding `$name` from `params` — with declared `inputs`; `params` alone | 2026.1.3 (I5-13058); 2026.1.4 (I5-13071) | `references/informer-yaml.md` |
| `platform` descriptor (`platform.version`, `platform.capabilities`) and the `requires:` manifest key | 2026.1.4 | `references/server-routes.md`, `references/informer-yaml.md` |
| `respond()` background work billed, capped (`app.routes.maxBackgroundPerApp`) and written to the Logs tab when it fails; `config.timeout` capped at `app.routes.maxTimeoutMs` | 2026.1.4 (I5-13088) | `references/server-routes.md` |
| Live broadcast channels (`broadcast()`, `channels:`, `channels/` with `join` / `leave`, `@user/`) | 2026.1.4 | `references/channels.md` |
| Channels phase 2: inbound `send()` + event exports, `joined`, wildcards, frame `seq` + replay, `connected`, `platform.originMode`, `on` required in `channels:` | 2026.1.4 (every released build; only unreleased previews carried phase 1 alone, with `platform.originMode` `undefined`) | `references/channels.md` |
| Channel actors (`config.actor`, `tick`, snapshots), `request.member`, `__INFORMER__.serverNow()`, `send()` as a socket message, the `unavailable` code | 2026.1.4 (I5-13088; detect `platform.capabilities.channelActors` — without it an actor file runs as an ordinary handler; dev needs plugin 2.13.0+) | `references/channel-actors.md` |
| Declarative embeddings (`embeddings/`, `embed()`, pgvector) | 2026.1.4 | `references/embeddings.md` |
| Async `WebAssembly.compile()` / `instantiate()` settling in server-side handlers (the synchronous constructors work on every version) | 2026.1.4 (I5-13088) | `references/wasm-workers.md`, `references/server-routes.md` |
| `_chat` `appIds` (other Apps' `mcp/` tools, run server-side), the tool-approval flow and `export const needsApproval` | 2026.1.4 (I5-12973; below it `_chat` drops `appIds` silently) | `references/copilot.md`, `references/mcp.md` |
| Staged uploads/downloads (`uploads`, `downloads`, `__INFORMER__.upload()`) | 2026.1.4 | `references/streams.md` |
| Streams phase 2 — transfer events (`onEvent`, `task.created`), `__INFORMER__.streams` list/status/discard, forwarding a stream to an integration (`data` / `form` / `into`) | 2026.1.4 (every released build; only unreleased previews carried phase 1 alone) | `references/streams.md` |
| Dataset row filters match any value of a multi-value user field or YAML list, apply the field's Default Value, and match no rows when a variable is unset (older releases drop an unset key's restriction and match nothing for arrays and lists); `$user.*` in integration headers and params also falls back to the Default Value | 2026.1.5 (I5-13285) | `references/informer-yaml.md` |
| Dataset row filters hold on every search path an App runs (`search()`, `fields()`, `fetch()`, `access.apis`, snapshots); a search part that reads past the filter answers `400`, and a non-search route of a filtered Dataset answers `403` | 2026.2.0 (I5-13289; below it the filter binds only the slot's own `search()` query) | `references/informer-yaml.md` |
| Warehouse loads (`load()`, the task ledger, `schedule()`, streaming ingest) | 2026.2.0 | `references/warehouse-etl.md` |
| `semantics.yaml` and the semantic registry | 2026.2.0 | `references/semantics.md` |
| Row and column security for an app's database (`share:` variables / rules / columns, `inf_*` policy helpers, masked views) | 2026.2.0 (masks and column rules need PostgreSQL 16+) | `references/data-security.md` |
| App accounts and public serving (`accounts:`, `public: true`, `/_auth/*`) | 2026.2.0 | `references/accounts-and-login.md` |
| The organization's sign-in on the App's own page (`accounts.tenant`, `/_auth/providers`, the Single sign-on section), as Informer users or app accounts | 2026.2.0 (I5-12661; origin mode) | `references/accounts-and-login.md` |
| An OIDC issuer answered by the provider's form post (`responseMode: form_post`, `POST /_auth/oidc/{name}/callback`), so Sign in with Apple brings a name and email | 2026.2.0 (I5-13810; https origin) | `references/accounts-and-login.md` |
| App CLI: `cli/` commands, sessions on the person's folders, `--watch`, `reply()`, `follow()`, `client.display`, interactive views, App API keys for CI | 2026.2.0 (I5-13206; detect `platform?.capabilities?.cli`; deploy needs plugin 2.14.0+, which uploads `cli/`; `npm run dev` does not run commands) | `references/cli.md` |
| Signing in with the Informer CLI (`inf login`) instead of a `.env` for `npm run dev` / `npm run deploy`; `inf deploy`; `informer-init` writes no `.env` | 2026.2.0 server + plugin 2.14.0 (I5-13206; the `cli` / `develop` sign-in scopes are new in 2026.2.0 — below it, copy `.env.example` to `.env` and fill it in) | this file, Development Mode |
| `GET /api/permissions?group=apps` answers `deploy`: whether the signed-in person can deploy an app of their own | 2026.2.0 (I5-13206) | this file, Deploying |
| Push notifications to the installed app (Web Push on origin-mode servers), `notifications:` opt-in, `__INFORMER__.notifications`, `notify()` → `subscribed` / `unsubscribed`, only users who can open the app receive them | 2026.2.0 (I5-13207; below it `notify()` reaches Informer GO phones only. On an origin-mode server at 2026.2.0, an App that calls `notify()` without `notifications:` or its own `enable()` button reaches nobody) | `references/server-routes.md`, `references/informer-yaml.md` |
| `notify()` recipients beyond a username — `request.user`, a saved id, `{ account: id }`, bulk `to` — and push notifications for the app's own accounts (`accounts:`) | 2026.2.0 (I5-13794; below it `notify()` takes a username string only, bulk items `username`, and there are no app accounts; `npm run dev` needs plugin 2.16.0+ for the new recipients) | `references/server-routes.md`, `references/accounts-and-login.md` |
| Response caching for `GET` routes (`config.cache`) | 2026.2.0 (I5-13259; older servers ignore the key and run the route uncached; the dev server and drafts never cache) | `references/response-cache.md` |
| Standard web globals in server handlers, webhooks, tools and channels: `URL`, `URLSearchParams`, timers that end with the run, `TextEncoder` / `TextDecoder`, `structuredClone`, `AbortController`, `Headers`, `Event`, synchronous `crypto.randomUUID()` / `getRandomValues()` | 2026.2.0 (I5-13277; no capability flag, so gate on the version. Below it each global is a `ReferenceError`, `crypto.randomUUID()` still returns a Promise (so `await` it) and `crypto.getRandomValues` is not a function: parse URLs with a regex and `encodeURIComponent`, and use `config.actor.tick` for a clock. Plugin 2.16.0+ warns in dev when a handler uses a global the isolate lacks) | `references/server-routes.md` |
| Stored-file responses: `column(sql, params)` as a route's or webhook's response `body` sends one `bytea` value from the workspace, with byte ranges, without the bytes entering the isolate | 2026.2.0 (I5-13806; below it `column` is `undefined` in the handler bag, with no capability flag, so check `typeof column === 'function'` and fall back to a base64 body, or declare `requires:`; `npm run dev` needs plugin 2.16.0) | `references/server-routes.md` |
| OAuth 2.0 client credentials Integrations (`authType: clientCredentials`) | 2026.2.0 (I5-13424) | `references/informer-yaml.md` |
| Public events between Apps (`public: true`, `on: <slot>.<event>` through a `target: app` / `pack` / `interface` slot) and automations that events start (`automations:` `on`) | 2026.2.0 (I5-13119; below it `public:` is stored and ignored, so the event stays inside its App, and an `on`-only automation is skipped) | `references/app-interfaces.md` |
| Agents an event starts act as the person who raised it, or the App's owner when no person did; `run.user` names who | 2026.2.0 (I5-13572; below it every event-started agent acts as the tenant's `admin` and `run.user` is `undefined`, so detect with `run?.user`) | `references/agents.md` |
| Automations that act as each person (`runAs: user`, `__INFORMER__.automations`, the approval sheet, **Acting as you**) | 2026.2.0 (I5-12988; detect `platform?.capabilities?.personAutomations`. **Below it `runAs` is ignored and the entry fires as the App's owner on the declared schedule**, so declare `requires:`, which 2026.1.4+ enforces and 2026.1.0–2026.1.3 never read; the dev stand-in needs plugin 2.16.0+) | `references/person-automations.md` |
| App interfaces: `implements:` and `config.implements`, `target: interface` (`all: true`), Settings > Default apps, handoffs (`__INFORMER__.handoff()` / `handoffReturn()`), `request.callerApp` | 2026.2.0 (I5-13121, I5-13122, I5-13123, I5-13124; detect `platform.capabilities.interfaceDependencies` and declare `requires:`; below it `target: interface` fails the deploy; typed interface slots and the dev handoff stubs need plugin 2.15.0+; `npm run dev` never calls interface slots) | `references/app-interfaces.md` |
| Plugins and views: `plugins: true` slots filled in Manage › Plugins, `__INFORMER__.plugins()` / `mountView()`, `views:` under `implements:`, `__INFORMER__.view` | 2026.2.0 (I5-13684, I5-13686, I5-13687; views also need origin mode, and off it every `views` is `[]`; the dev stand-in needs plugin 2.16.0+, and below it the three are `undefined` in dev) | `references/app-interfaces.md` |
| About this app (`/_app`) and its key, the `meta:` block (`docs`, `support`, `hotkey`), `__INFORMER__.links()` / `meta.open()` / `meta.hotkey()`; Help & support beside the App's name on `/_app` | 2026.2.0 (I5-13086, I5-13782; origin mode only, and not in a widget or `npm run dev`: detect `typeof window.__INFORMER__?.links === 'function'`; where it is false, or `links()` has no `docs` item (an App account, no session, nothing on `/_app`), the `?` button's `docs.html` modal) | `references/docs-html.md` |
| Standards an App builds on: allowed sites (`embedding:`), App keys (`keys:`, `jwt`, `/.well-known/jwks.json`), outside sign-ins (`accounts.beginSignIn` / `finishSignIn`), `config.crossSite`, `clientAssertion` and `$env` Integration addresses | 2026.2.0 (I5-13519; origin mode for all but `jwt.sign` / `verify`; detect `jwt` / `accounts` by presence and `platform?.capabilities?.embedding`; dev stubs need plugin 2.15.0+) | `references/app-standards.md`, `references/informer-yaml.md` |
| Setting an App's environment values (`PUT` / `DELETE /api/apps/{id}/environment/{key}`) and its allowed sites takes `app:manage` | 2026.2.0 (I5-13519; on 2026.1.x setting a value takes `app:bind`, Member+) | `references/informer-yaml.md`, `references/app-standards.md` |
| MCP 2026-07-28 on the app endpoint (`server/discover`, no `initialize`, cacheable `tools/list`); client metadata documents behind the same switch as dynamic registration; `iss` on authorization responses; loopback redirects on any port; `scope` on refresh | 2026.2.0 (I5-12847; older servers speak 2025-era MCP and take registration only) | `references/mcp.md` |
| Tools that ask the person: `ask()` / `askUrl()` in `mcp/` tools, `elicitation` on `_chat`, `POST /api/apps/{id}/tools/{name}/_answer` | 2026.2.0 (I5-13536; older bags have no `ask`, so check `typeof ask === 'function'`; older `_chat` strips `elicitation`) | `references/mcp.md`, `references/copilot.md` |
| App skills (`mcp/skills/<name>/SKILL.md`, `metadata.roles`, the MCP skills extension, chat topics, agents' `loadSkill`) | 2026.2.0 (I5-13536; detect `platform?.capabilities?.skills`; deploy works with plugin 2.14.0; `npm run dev` serves none) | `references/skills.md` |
| Catch-all route paths: a final `[...param]` segment in `server/` and `webhooks/` takes the rest of the path as one string | 2026.2.0 (I5-13805; below it the file deploys as a one-segment parameter named `...param`, with no capability flag, so declare `requires:` or keep one file per depth; `npm run dev` and the `openapi.json` that `informer-publish` / `informer-ci` freeze need plugin 2.16.0+) | `references/server-routes.md` |
| Actions on Informer's items (`config.action`, `export const form`, the entry a superuser accepts in `/api/app-entries`) | 2026.2.0 (I5-13672; below it both exports are ignored and the route stays an ordinary `POST`, so declare `requires:`; `npm run dev` adds no menu item) | `references/server-routes.md` |
| Menu entries and search pages (`contributes:`, accepted in Settings > Menus, `GET /api/app-contributions`); Informer GO's address following the App's page (`/apps/{id}/<path>`), opened under `/view/-/` in path mode | 2026.2.0 (I5-13673; no capability flag, so declare `requires:`; older servers ignore the block and open a deep link at `/view/<path>`, which a router based on `<base href>` doesn't match, so link only to the App's root there) | `references/informer-yaml.md` |
| A server plugin's AngularJS screens, actions and navigation entries rebuilt as an App (the web client loads no plugin client code) | 2026.2.0 (I5-13689; below it the plugin's AngularJS screens still load, and `config.action` and `contributes:` are ignored) | `references/plugins-to-apps.md` |
| The License Manager's relay filling an env key (`env.<KEY>.relay`: one provider webhook URL for every customer, such as Slack's Request URL) | 2026.2.0 (I5-13756; only with an `lmint_` alias Entrinsik staff have set a Relay on; below it nothing registers, and staff route the workspace by hand) | `references/webhooks.md` |
| A staged upload's or download's refusal that a route lets escape answers its own status (`413`, `422`, `429`, and `400` / `503` from an upload's `extractText()`; an escaped `404` or `409` from `uploads.get()` stays a `500`); `retryAfter` on the error of a file the server could not read in time; `extractText` reads `application/msexcel` workbooks | 2027.2.0 (I5-13870; below it the route answers `500` and the error has no `retryAfter`, so catch it and answer `err.statusCode` there) | `references/streams.md`, `references/server-routes.md` |

Features not listed have no floor recorded here; where a reference states one inline (the `openapi.json` endpoint needs 2026.1.1, for example), that line wins.

**Learning the target version.** `GET /api/about` on the target server reports its build version: unauthenticated, unchanged across releases, and what the Vite plugin itself probes at deploy. From 2026.1.4 the running app also sees it as `window.__INFORMER__.platform.version` on the page and `platform.version` in every handler bag, with `platform.capabilities` for feature flags and `platform.originMode` for whether apps serve from their own origins; below that `platform` is absent entirely, so feature-detect with optional chaining (`platform?.capabilities?.channels`). The Vite dev mock reports `version: 'dev'`, its own capability flags, and `originMode: true`. Record the answer as `requires: { informer: '>=<version>' }`: servers from 2026.1.4 refuse a deploy below it, and `@entrinsik/vite-plugin-informer` 2.10.0+ enforces it at deploy against older servers, which ignore the key themselves — except 2026.1.3, where neither side checks it (next paragraph).

**The Vite plugin's floors.** Deploy support for every 2026.1.4 feature (`channels/` and `embeddings/` upload, the `requires:` gate, the `platform` mock, the first streams emulation) arrived in `@entrinsik/vite-plugin-informer` **2.10.0**; 2.8.0 and 2.9.0 were never published, and 2.7.0 is the release before it. The rest of dev-server parity came per feature in 2.11.0, 2.12.0 and 2.13.0 (channel actors); each reference's Availability block names its own — `channels.md`, `channel-actors.md`, `embeddings.md`, `streams.md`. Install lines use `@latest`, which resolves to 2.13.0 or later. Against a server below 2026.1.3, 2.10.0+ leaves `channels/` and `embeddings/` on disk, because those releases would serve the folders as static files, and names every feature that would be inert, so a green deploy cannot pass for a working one. **2026.1.3 itself slips through:** 2.10.0 through 2.12.0 were cut while these features were slated for 2026.1.3 and still take it as their floor, but 2026.1.3 shipped as a hotfix without them. Against a 2026.1.3 server those releases upload both folders, which it serves as static files to anyone who can open the App (channel authorization and workspace SQL included), warn about nothing, and skip the `requires:` check the server does not perform either. Read `GET /api/about` first, and never deploy an app with `channels/` or `embeddings/` to 2026.1.3.

**Tagging inside a reference.** A whole feature states its floor in the reference's Availability block. A later addition to an existing feature carries the floor on its own row or sentence, bold, as `**2026.1.4+**`.

## Bootstrapping a New Project

When this skill is invoked in a directory that isn't already a Magic App project, drive the setup for the user — they shouldn't have to remember the command sequence. Detect the current state and run only the steps that are missing.

### Detection

Before running anything, inspect the working directory:

| State | Signal |
|---|---|
| **Empty** | No `package.json`, no `vite.config.{js,ts}`, no `informer.yaml` |
| **Vite project, no Informer** | `package.json` exists with `vite` in deps, no `informer.yaml` |
| **Already a Magic App** | `informer.yaml` exists and `@entrinsik/vite-plugin-informer` is in devDependencies |
| **Vite project, partial Informer** | `informer.yaml` missing but plugin is installed, OR vice versa |

### Recipe

For an **empty** directory, ask the user one question and then run the sequence:

> "What should we call this app? (e.g. 'Sales Dashboard'). I'll set up Vite + the Informer plugin + scaffold informer.yaml — should take ~30 seconds."

Then execute, in order (don't ask permission for each — run them all):

```bash
# 1. Scaffold a React Vite project into the current directory.
# --template react skips Vite's interactive framework prompt.
# Use --template react-ts if the user asked for TypeScript, or
# --template vanilla / vue / svelte / etc. if they named a different
# framework. Default to react when the user has no preference.
npm create vite@latest . -- --template react

# 2. Install dependencies including the Informer plugin.
npm install
npm install -D @entrinsik/vite-plugin-informer@latest

# 3. Run the Informer init — creates informer.yaml and .env.example,
#    updates vite.config.js to include informer(), updates .gitignore,
#    adds deploy + workspace:* scripts to package.json.
npx informer-init

# 4. Sign in once, if `inf auth token --json` doesn't already print a
#    sign-in for the right server. dev and deploy use it (plugin 2.14.0+,
#    2026.2.0+ server; below it, copy .env.example to .env and fill it in).
npm install -g @entrinsik/informer-cli
inf login acme.informer.cloud
```

`inf login` waits for the person to approve a code in their browser, so run it where they can see it: ask them to type it themselves (in Claude Code, `! inf login <server>`) rather than running it in the background.

If `npm create vite@latest .` refuses because the directory has stray files (a README from `git init`, a `.gitignore`, etc.), tell the user which files are in the way and either:
- Move them aside, run vite create, then move them back; or
- Scaffold to a subdirectory and `mv` files up.

For a **Vite project without Informer**, skip step 1 — start from step 2.

For an **already a Magic App** directory, skip the bootstrap entirely and go straight to whatever the user actually asked for (building a widget, adding a route handler, declaring a dependency slot, etc.).

### What `informer-init` produces

After `npx informer-init` you have:

```
my-app/
├── .env.example            # How to override the inf sign-in, all commented out
├── informer.yaml           # App configuration — dependencies, roles, agents, events, widgets
├── package.json            # informer section (name, description, id UUID) + deploy/workspace:* scripts
├── vite.config.js          # Includes informer() plugin
├── index.html              # Vite default — replace with your app shell
└── main.js                 # Vite default — replace with your entry
```

Init also:
- Prompts for an app name (used as the `informer.name` display name)
- **Generates a UUID for `informer.id`** and writes it to `package.json` immediately — used by `npm run deploy` to create or address the app on the server. Don't set it manually.
- Updates `.gitignore` to exclude `.env`

There is no `.env` to fill in: the person's `inf` sign-in is the credential, so the project folder holds no key and can be pushed as it is. **The `inf` sign-in needs a 2026.2.0+ server** (its `cli` / `develop` scopes are new there); below it, copy `.env.example` to `.env` and fill in `INFORMER_URL` plus a key or a password. A `.env` is still honored and wins when it sets `INFORMER_URL` with `INFORMER_API_KEY` (or `INFORMER_USER` / `INFORMER_PASS`) — for a server the person has no `inf` sign-in for, or CI. Plugin releases before 2.14.0 write a `.env` with a placeholder `http://localhost:3000` and have no sign-in fallback, so there the `.env` must be filled in before `npm run dev`.

> **`public/favicon.svg` is not created by init.** It's a recommended addition — 512×512, duotone — and gets deployed to the app's library root as the gallery/tab icon. Add it yourself or ask Claude to generate one.

### After bootstrap

Once the project is set up, the typical next moves are:

1. Pin the Informer version the app deploys to: `requires.informer` in an existing `informer.yaml`, else `GET /api/about` on the server the app deploys to (`INFORMER_URL` in `.env`, else the `url` that `inf auth token --json` prints), else ask. Write it back as `requires: { informer: '>=…' }`. Every step below is gated on it through the Feature floors table.
2. Ask the user what data the app needs (datasets/queries/datasources/integrations) and add `dependencies:` slots to `informer.yaml` — look up `defaultBinding` UUIDs via `GET /api/datasets-list` etc. against that server (with a sign-in, `curl -H "Authorization: Bearer $(inf auth token)"`). For an external service the app itself needs (a REST API, Salesforce, and so on), prefer declaring it in the `integrations:` block instead of binding to a pre-existing one — deploy creates the Integration and the slot for you, no UUID and no out-of-band setup. See `references/informer-yaml.md`.
3. Replace Vite's default `index.html` + `main.js` with the app shell — mobile-first, and with TanStack Query wired at the root for a React app (see the UI Quality Bar below).
4. If the app stores its own data, scaffold `migrations/` and add a first migration — load `references/persistence.md`.
   If the data is LOADED from sources on a cadence (a warehouse), load `references/warehouse-etl.md` instead (Informer 2026.2.0+) — it layers sync routes, `load()`, and `automations:` schedules on top of plain persistence.
   A warehouse meant for BI consumption should also ship semantics — load `references/semantics.md` when writing informer.yaml's siblings or authoring migrations that add tables/columns.
   If people outside the app will query its tables and not everyone should see every row or column, load `references/data-security.md` (Informer 2026.2.0+) before writing the migrations.
5. If the app exposes server-side routes, scaffold `server/` — load `references/server-routes.md`.
6. If the app needs semantic/vector search over its own data, scaffold `embeddings/` use cases (vector tables live in `migrations/`) — load `references/embeddings.md`.
7. If the app should be usable from an outside AI client (Claude Code/Desktop, Cursor), scaffold `mcp/` with tools written for a context-free caller — load `references/mcp.md`.
8. If open pages should update live when server code changes something (no polling), or send something back over the socket (typing, comments, cursors), add a `channels:` relay block and/or `channels/` handlers — load `references/channels.md` (needs an origin-mode server: read `platform.originMode`, or confirm with the user before building on it). When the channel needs state held between messages or a server clock (a game, a shared board), make its file a channel actor (2026.1.4+) — load `references/channel-actors.md` too.
9. If the app imports files or exports large result sets (CSV in, attachments, CSV/JSON out), stage them with `__INFORMER__.upload()` on the page and use the `uploads` / `downloads` handles in `server/` — load `references/streams.md`.
10. If people should drive the app from a terminal or a script (commands, bulk imports from a folder, backups to one, a folder kept in step with `--watch`, a board or dashboard to work from the keyboard, CI), scaffold `cli/` — load `references/cli.md` (2026.2.0+, plugin 2.14.0+).

## Local Development Workflow

### Vite Plugin

Install the Informer Vite plugin as a dev dependency (skip if `npx informer-init` was used — it's already there):

```bash
npm install -D @entrinsik/vite-plugin-informer@latest
```

### Code Splitting

Code splitting is supported. Use Vite's defaults — dynamic `import()` and route-level lazy loading work in published apps with no extra config. Don't override `build.rollupOptions.output`; the server injects an import map at serve time so chunk URLs carry the auth token, and custom chunk paths outside `dist/` will not be served.

### External Scripts & Resources (Approved Resources)

Informer blocks outside hosts by default via CSP. A tenant admin approves external origins under **Informer Admin → Approved Resources**, and the resource *type* decides which CSP directive opens — so match the type to **how the browser loads the thing**:

| You're loading… | how it loads | Approved Resource type | CSP directive |
|---|---|---|---|
| A JS library via `<script src>` | script tag | **Script** (check **ESM** for `.mjs`) | `script-src` |
| A stylesheet | link tag | **Style** | `style-src` |
| An image / font | `<img>` / `@font-face` | **Asset** (image / font) | `img-src` / `font-src` |
| **A `fetch()`/XHR target** (remote data, WASM extension packs, …) | `fetch`/XHR | **Asset, type `data`** | `connect-src` |

The last row is the common gotcha: anything an app *fetches* (not script-tag-loads) — e.g. a DuckDB extension pack pulled from `extensions.duckdb.org` — needs a **`data` asset**, not a Script. A Script entry only opens `script-src` and will **not** authorize the `fetch`. Use the `https://cdn.jsdelivr.net/npm/...` format for the standard CDN.

**Web Workers & WASM — bundle locally, do not point at a CDN.** CDN fetches are blocked by `connect-src` in every serving mode, so bundle the worker/wasm *with your app* (Vite `?url`). On deployments with **per-app origins** (App API v2, Informer 2026.1.2+) the app has a real origin and plain `new Worker(bundledUrl)` works — as do `localStorage`, IndexedDB, and service workers. On path-mode deployments the iframe's origin is opaque and the worker must be constructed from a **blob URL**; that blob recipe works in BOTH modes, making it the portable choice for marketplace apps. (Earlier guidance to point `workerSrc` at a CDN copy is superseded.) See **`references/wasm-workers.md`** for the full recipe (DuckDB-WASM, sql.js, ffmpeg.wasm, pdf.js, ONNX).

### Development Mode (`npm run dev`)

The Vite plugin proxies `/api/*` requests to your Informer server as you. This means:
- Your code makes fetch calls to `/api/...` (no host needed)
- The plugin adds authentication headers automatically
- You get hot reload while working against real Informer data

**Where the credential comes from (plugin 2.14.0+).** With nothing set in the environment or `.env`, the plugin asks the Informer CLI (`inf auth token --json`) for the signed-in server and a current token, and the dev server renews it as it runs — so a project needs no `.env` at all after `inf login <server>`. With several sign-ins, `INFORMER_URL` alone picks which one. Set `INFORMER_URL` with a key or a password and that wins instead:

```
INFORMER_URL=http://localhost:3000
INFORMER_API_KEY=your-api-key
```

Or basic auth:
```
INFORMER_URL=http://localhost:3000
INFORMER_USER=admin
INFORMER_PASS=yourpassword
```

Below plugin 2.14.0, or against a server below **2026.2.0** (it has no `cli` / `develop` sign-in scopes, so `inf login` cannot work there), there is no sign-in fallback: one of these `.env` blocks is required.

If your app uses persistence (see `references/persistence.md`), you'll also have:
```
INFORMER_DEV_WORKSPACE=<workspace-naturalId>     # e.g. admin:my-app-dev
```
This is set automatically by `npm run workspace:init`. When `--mode` is active, it lands in `.env.<mode>` instead of `.env`.

**Multi-environment support:** Use `--mode` to target different servers:
```bash
npm run dev -- --mode test        # loads .env.test
npm run deploy -- --mode production  # loads .env.production
```

Create mode-specific env files (e.g., `.env.test`, `.env.production`) with server-specific credentials. When a mode is active, workspace IDs are saved to the mode-specific file.

**Monorepo support:** The plugin walks up the directory tree to find parent `.env` files as fallback defaults. Place shared credentials in a parent `.env` and app-specific overrides (like `INFORMER_DEV_WORKSPACE`) in each app's local `.env`.

**Proxy options:** Pass `proxy` options to the plugin for SSL/cert issues:
```javascript
informer({ proxy: { secure: false } })
```

**Blank white page after concurrent edits?** Vite's HMR cache can wedge when two editors (or an editor and an AI agent) modify the same module graph at the same time. Symptoms: blank page, console errors about stale modules or `TypeError`s on previously-working imports. Fix: kill the dev server, `rm -rf node_modules/.vite`, restart. Not Informer-specific — it's a Vite quirk — but worth knowing because the symptom is silent.

### Deploying (`npm run deploy`)

Builds your project and uploads to Informer:
1. Creates/finds an App via the `/api/apps` endpoint (falls back to legacy `/api/reports` on older servers)
2. Snapshots the library for rollback
3. Clears existing files
4. Uploads all built assets from `dist/`
5. Uploads `informer.yaml`, `data-access.yaml`, `API.md`, and `README.md` from project root (whichever exist)
6. Uploads `migrations/` directory (if it exists)
7. Uploads `tools/` and `mcp/` directories (if they exist), and `cli/` — plugin 2.14.0+, servers 2026.2.0+; against an older server the plugin leaves `cli/` on disk and says why
8. Uploads `server/` directory (if it exists)
9. Uploads `webhooks/` directory (if it exists)
10. Uploads `channels/` directory (if it exists) — plugin 2.10.0+; 2.7.0 never uploads the folder
11. Uploads `embeddings/` directory (if it exists) — plugin 2.10.0+; 2.7.0 never uploads the folder
12. Uploads `lib/` and `shared/` directories (if they exist). Every source tree drops dotfiles, `node_modules`, and `*.test.js`
13. Runs deploy: pending SQL migrations + server-route scanning + webhook scanning + embedding use-case scanning + channel scanning (`channels/` handlers + the `channels:` relay block) + CLI command scanning (`cli/`) + handler bundling + tool bundling (`tools/` + `mcp/` + `cli/`) + skill scanning (`mcp/skills/`, **2026.2.0+**) + resource reference validation + agent upsert from `informer.yaml`
    - **Resource refs are validated**: all datasets, queries, datasources, integrations, and toolkits declared in `informer.yaml` must exist — deploy fails with a clear error if any are missing
    - **Channels need origin mode**: a `channels:` block or `channels/` directory on a path-mode server still deploys, with a non-fatal `channels_require_origin_mode` warning — see `references/channels.md`
    - **`channels:` entries need `on`**: an entry with nothing to relay fails the deploy; a `channels/` file may export `config`, `join`, `joined`, `leave`, and event-named inbound handlers, nothing else; a file with `config.actor` (2026.1.4+) adds `start` / `tick` / `stop` / `snapshot`, and a `config.actor` the scanner refuses (unknown key, a `tick` rate with no `tick` export, …) fails the deploy
14. App is viewable at `/api/apps/{owner}:{slug}/view`

**`inf deploy`** (plugin 2.14.0+, 2026.2.0 servers) is the same deploy, run from the app folder against the server `inf` is signed in to: it says where it will deploy and whether it updates an existing app, asks first (`--yes` in a script, and outside a terminal, which includes Claude Code's `!` commands), then builds and runs `informer-deploy`. `inf publish` deploys, then publishes to the marketplace from that server.

**Who can deploy.** A deploy creates a Magic App, which takes **Admin in a team**, and an `inf` sign-in reaches the API for deploys (the `develop` scope) only while the person may mint API keys — API Token Creation, or Publisher in a team, which a team Admin is. So a team Admin can do both, on a server licensed for Magic Apps. On 2026.2.0+ ask before building: `GET /api/permissions?group=apps` answers `deploy: true` when all of it holds. `inf whoami --json` (Informer CLI 2.0.0-beta.0+) says which server and user `inf` is signed in as and whether that sign-in carries `develop` (`canDeploy`); `inf status` checks the server, the sign-in, tab completion and PATH, exiting 1 on a problem. A sign-in without `develop` makes `inf login` say so and `inf deploy` refuse; after an administrator grants it, `inf login` again. After a deploy, `inf open <owner:slug>` opens an app that has `cli/` commands in the person's browser (it finds the app among those with commands, so any other answers "No app called … is shared with you"); any app opens at `/api/apps/{owner}:{slug}/view`.

### Package.json Configuration

The `informer` section in `package.json` controls deploy metadata:

```json
{
  "informer": {
    "name": "Sales Dashboard",
    "description": "Regional sales performance overview"
  }
}
```

| Field | Description |
|-------|-------------|
| `name` | Display name in Informer (falls back to package `name`) |
| `description` | App description |
| `id` | App UUID — **do not set manually**. `npx informer-init` generates the UUID and writes it to `package.json` at scaffold time. `npm run deploy` then uses that UUID to create the app on the server on first run. |

### App Icon (favicon.svg)

Place a `favicon.svg` in your `public/` directory. It is deployed to the app's library root and the platform derives every surface from it:
- **App gallery icon** — the app's tile in the desktop and Informer GO mobile galleries
- **Browser tab favicon** — injected when the app is viewed in a tab
- **Home-screen tile** — rasterized by the platform to a 180 px PNG for the standalone `/launch` page's `apple-touch-icon`
- **Marketplace listing icon** — read by `informer-publish` / `informer-ci`

**Style: bright and distinct.** A saturated mid-tone tile (or a two-stop gradient within one hue) with a white mark, or a light tile with a saturated mark. Not a deep, dark background with a muted mark — that reads as a placeholder, and every app ends up looking the same in the gallery.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512">
  <!-- Bright tile with rounded corners -->
  <rect width="512" height="512" rx="96" fill="#14b8a6"/>
  <!-- Secondary shapes: white at reduced opacity -->
  <rect x="96" y="240" width="64" height="152" rx="10" fill="#ffffff" opacity="0.55"/>
  <!-- Primary shapes: solid white -->
  <rect x="176" y="160" width="64" height="232" rx="10" fill="#ffffff"/>
</svg>
```

Guidelines:
- **512x512 viewBox**, square (1:1 aspect ratio)
- **Self-contained background** — bake the tile color into the SVG with rounded corners (`rx="96"`); the home-screen rasterizer flattens onto an opaque background, so a transparent SVG gets whatever it is given
- **One saturated hue** the sibling apps on the install don't already use, white or near-white marks; one accent pop allowed. Dark navy/forest tiles only for security and admin apps
- **Bold, simple shapes** that are recognizable at 16 px (tab) and 70 px (mobile tile); no thin strokes, no text beyond a single-letter monogram
- Design should visually represent the app's content (bars for dashboards, document for invoices, etc.)
- Apps that run on their own origin and want a real PWA install also ship a PNG set and `manifest.webmanifest` — the list is in `references/ui-quality.md`

## App Documentation (`docs.html`)

Apps can include a `docs.html` page in `public/` that opens from the app gallery's book-icon badge — and a `?` help button inside the app can open the same file in a modal (fetched into a `srcdoc` frame, since on an App's own origin a frame's page load returns the App itself). Full guidance — gallery integration, structure template, in-app help button code, the `README.md` fallback — lives in `references/docs-html.md`. Load that reference when adding or restyling docs. On origin mode the platform draws nothing on the App's page: its **About this app** page (`/_app`) is reached by a key, or by links the App draws from `__INFORMER__.meta.open()` / `links()` — same reference.

## UI Quality Bar — six non-negotiables

Every screen in every app meets these. A screen that breaks one is not done; treat it as a bug, not a polish item. Details, techniques, and the test for each are in `references/ui-quality.md` — load it before building or reshaping any page. Before the first screen, also load the **`frontend-design` skill** (Anthropic's plugin from the official Claude Code marketplace, `/frontend-design:frontend-design`) for the aesthetic direction — palette, type, layout that fit the app's subject instead of a templated default; the quality bar below is the engineering floor under that direction.

1. **Every page works on a phone, designed screen by screen.** Apps run inside Informer GO on phones and tablets (an iframe under GO's bars, frame shrunk when the keyboard opens), as chrome-less home-screen tiles (`/launch`, where `window.__INFORMER__.standalone` is true and safe areas are yours), as half-width widget cards, and in a browser tab. Walk every screen in each mode it will be seen in and choose its phone layout deliberately: list → cards, table → cards or pinned-column scroll, form → full-screen sheet, board → one column at a time. Design at 360 px first; wide content scrolls in its own box, dialogs go full-screen on narrow viewports, touch targets are 44 px.
2. **No pop-in.** Reserve space before content arrives: skeletons in the content's exact shape, `min-height` on dialogs and cards, fixed dimensions on images and charts. A dialog never changes size after the user starts interacting with it.
3. **Every action shows up immediately, everywhere.** The first create must clear the empty state; dropdowns, counts, and other panels that list the same things must refresh. React apps use TanStack Query for all server state, with every mutation invalidating every key that can show its result — consistently, never mixed with ad-hoc `fetch` + `useState`.
4. **Table headers sort.** Every column, with an indicator and `aria-sort`. Data grids use AG Grid Community (`ag-grid-community` + `ag-grid-react`, pinned), where sorting is on by default.
5. **Vertical rhythm and breathing room.** One 4 px spacing scale, groups tighter inside than between (about 2:1), headings attach downward, nothing flush against an edge, and no padding-everything either.
6. **Icons are bright, distinct, and present on every surface** — see App Icon above and the asset list in the reference.

## Accessing Your Dependencies

This is the most important section of this skill. Read it before writing any code that touches a dataset, query, datasource, integration, or another App's data. The single biggest source of broken Magic Apps is code that hardcodes resource IDs in the frontend.

### The runtime model

An Informer App has **two** JavaScript runtimes, and they access dependencies differently:

| Runtime | Where it runs | How it talks to deps |
|---|---|---|
| **Server handler** | V8 isolate inside the Informer server (files in `server/`, `tools/`, `webhooks/`, `channels/`, or `agents:`) | `context.<slot>.<method>(args)` — typed proxy, no UUIDs in code |
| **Frontend** | Browser (your `main.js` / React components / etc.) | Has to make HTTP calls. **Does NOT have `context`.** |

`context` is a property the V8 isolate runtime injects into the handler argument. It does not exist in the browser. Trying to use `context.<slot>` in a React component will throw `ReferenceError: context is not defined`.

### The three patterns, ranked

Every dep access uses one of three patterns. Pick the highest-numbered one you can:

1. **Pattern A — Frontend → your server handler → `context.<slot>`** (preferred for any app touching deps)
2. **Pattern B — Frontend with runtime binding discovery** (acceptable for SPAs without server handlers)
3. **Pattern C — Hardcoded UUIDs in frontend code** (forbidden — breaks the slot's value)

The ranking matters: **default to Pattern A.** Pattern B is acceptable when the app has no server-side surface at all. Pattern C looks like it works during dev and silently breaks when the installer rebinds a slot, the underlying resource is renamed, or the bundle is imported into another tenant.

### Pattern A — Server handler with `context.<slot>`

The handler receives a `context` object where each `dependencies:` slot is a property named after the slot. Methods depend on the slot's `target`:

| target | Methods | What they hit |
|---|---|---|
| `dataset` | `search(esQuery)` / `fields()` | `POST /api/datasets/<uuid>/_search` / `GET /api/datasets/<uuid>/fields` |
| `query` | `execute(params)` | `POST /api/queries/<uuid>/_execute` |
| `datasource` | `query({ language, payload, params?, inputs?, limit? })` | `POST /api/datasources/<uuid>/_query` |
| `integration` | `request({ method, url, params, data })` | `POST /api/integrations/<uuid>/request` |
| `app` | `request({ method, url, params, data })` | `<method> /api/apps/<uuid>/view/_/<url>` |
| `pack` | `request({ method, url, params, data })` / `url(path)` | The pinned pack's installed App, as `app` |
| `interface` | the interface's operations (`search(args)` …), `request(opts)` (public routes only), `url(path)`, `major()`; with `all: true`, `list()` / `get(id)`; with `plugins: true`, `list()` / `get(id)` over the Apps added in Manage › Plugins, each handle with `views` | The tenant's default App for the interface (**2026.2.0+**, `references/app-interfaces.md`) |

`target: app` binds another installed App and exposes only `request()` — it invokes one of the target App's `server/` routes (one hop, no chaining), with the same axios-shaped options as `integration`. It binds like every other target (read access to the target App, optional `defaultBinding: <app-uuid>`). **Before writing `request()` calls, fetch the target's contract** — `GET /api/apps/{owner}:{name}/openapi.json` documents its routes, params, roles, and public surface, and `devBindings` turns it into typed calls in dev (see `references/app-api.md`; a marketplace-destined consumer declares `target: pack` instead — same file). **To run SQL over another App's data, don't use `target: app` — bind that App's workspace datasource via a `target: datasource` slot** (see `references/informer-yaml.md`).

**2026.2.0+** When any App that does the job will do (the tenant's help desk, whichever it is), declare `target: interface` with `interface: tickets@1` instead: no binding and no `defaultBinding`, calls reach the App a superuser made the tenant's default in Settings > Default apps (nothing until one is chosen, even with one implementer installed), and `request()` reaches only that App's `api: 'public'` routes. The unresolved 422 carries `state` (`unset` / `gap` / `none` / `several`) beside `errorCode: 'dependency_unbound'`. See `references/app-interfaces.md`.

A worked example covering the four data target types:

```yaml
# informer.yaml
dependencies:
  orders:
    target: dataset
    defaultBinding: 7d5a9b1e-0c83-4bde-9e2a-3a4b5c6d7e8f
  monthly_summary:
    target: query
    defaultBinding: 9a8b7c6d-5e4f-3a2b-1c0d-fedcba987654
  analytics:
    target: datasource
    defaultBinding: 3e4f5a6b-7c8d-9e0f-1234-567890abcdef
  salesforce:
    target: integration
    defaultBinding: 5a6b7c8d-9e0f-1234-5678-9abcdef01234
  kanban:
    target: app                          # another installed App; defaultBinding optional
```

```javascript
// server/dashboard.js
export async function GET({ context, request }) {
    // dataset → search returns Elasticsearch hits envelope
    const hits = await context.orders.search({
        query: { range: { total: { gte: 100 } } },
        size: 50,
        aggs: { revenue: { sum: { field: 'total' } } }
    });

    // dataset → fields returns the index field metadata
    const fields = await context.orders.fields();

    // query → execute runs the saved query with optional parameters
    const summary = await context.monthly_summary.execute({ month: '2026-05' });

    // datasource → query runs one statement on the bound datasource and
    // returns an array of row objects. The argument is the body of
    // POST /api/datasources/<uuid>/_query; `language` follows the datasource
    // ('sql', 'u2', 'informer' for jBASE, 'web'). In SQL, `$name` binds from
    // `params` and is escaped; `:name` and `$1` are not parameters. Never
    // interpolate request input into `payload` — write `$name`, not `${name}`,
    // even in a template literal. Declared `inputs` bind from 2026.1.3,
    // `params` alone from 2026.1.4: references/informer-yaml.md → "Datasource
    // slot queries" has the rules and the fallback for older servers.
    const events = await context.analytics.query({
        language: 'sql',
        payload: 'SELECT type, COUNT(*) AS n FROM events WHERE day = $day::date GROUP BY type',
        params: { day: request.query.day }
    });

    // integration → request proxies to the external service. The options are
    // axios-shaped: `url` (the path — NOT `path`), `method`, `params` for the
    // query string, `data` for the request body (POST/PUT/PATCH), `headers`.
    // It returns the parsed upstream body DIRECTLY (not a { status, body }
    // wrapper); a non-2xx upstream throws (see Error handling below).
    // `url` may also be ABSOLUTE, but only to the integration's configured
    // bases (apiBaseUri + altBaseUris) — anything else is rejected as SSRF.
    // Multi-host providers (Zoom download hosts, files.slack.com) need
    // altBaseUris: see references/informer-yaml.md → "Multi-host APIs".
    const accounts = await context.salesforce.request({
        method: 'GET',
        url: '/services/data/v59.0/query',
        params: { q: "SELECT Id, Name FROM Account WHERE Industry = 'Banking'" }
    });

    // app → request invokes the target App's own server/ routes.
    // request() is the ONLY surface — there is no cross-app SQL.
    const stats = await context.kanban.request({ method: 'GET', url: '/stats/summary' });

    return { hits, fields, summary, events, accounts, stats };
}
```

**`target: app` rules.**
- **Binds like every other target — read access, `defaultBinding` supported.** Whoever binds the slot needs read access to the target App (the same bar as datasets/queries/datasources/integrations), and the manifest may pre-bind with `defaultBinding: <app-uuid>` (look it up via `GET /api/apps-list`). An unresolvable `defaultBinding` doesn't fail the deploy — it logs a warning, and a required slot surfaces a `default_binding_unresolved` warning telling the admin the app won't run until it's bound in Settings. Author errors (a non-UUID value, a target type that doesn't support `defaultBinding`) are still fatal.
- **`request()` is the only surface — there is no cross-app SQL.** To run SQL over another App's data, bind that App's workspace datasource through a `target: datasource` slot.
- **`request()` is limited to ONE hop** (A→B ok; B cannot then call C or back into A — a second hop throws 508 `app_dependency_depth_exceeded`), and it runs through the target App's own read access, `config.roles`, and compute budget under the slot's `runAs` identity.
- **An App can never bind to itself** (rejected with a 400 — including a self-referencing `defaultBinding` at deploy).

**Error handling.** If the installer hasn't bound a slot yet, or the bound target was deleted, the proxy throws a structured boom 422:

```javascript
export async function GET({ context }) {
    try {
        return await context.orders.search({ query: { match_all: {} } });
    } catch (err) {
        // err.output.statusCode === 422
        // err.output.payload.data carries:
        //   { errorCode, dependencyName, resourceType }
        // errorCode is one of:
        //   'dependency_unbound' — installer hasn't picked a target
        //   'dependency_broken'  — bound target was deleted
        const code = err.output?.payload?.data?.errorCode;
        if (code === 'dependency_unbound') {
            return { status: 503, body: { error: 'This app needs setup — open the install panel and bind the orders dataset.' } };
        }
        if (code === 'dependency_broken') {
            return { status: 503, body: { error: 'The orders dataset was deleted. Rebind via the install panel.' } };
        }
        throw err;
    }
}
```

**Frontend calls the handler:**

```jsx
// src/App.jsx
function Dashboard() {
    const [data, setData] = useState(null);
    useEffect(() => {
        fetch('/api/dashboard')
            .then(r => r.json())
            .then(setData);
    }, []);
    return data ? <Charts {...data} /> : <Spinner />;
}
```

The frontend never sees a single UUID. Installer rebinds, resource renames, bundle export/import — none of it touches your frontend code. The slot does its job.

See `references/server-routes.md` for the full file-convention and handler shape.

### Pattern B — Frontend with runtime binding discovery

If you really want a pure SPA (no `server/` directory), the frontend can discover bindings at runtime by hitting the app's own `/dependencies` endpoint, then use the resolved UUIDs for subsequent calls.

**This requires whitelisting the discovery endpoint** in `informer.yaml`:

```yaml
# informer.yaml
dependencies:
  orders:
    target: dataset
    defaultBinding: 7d5a9b1e-0c83-4bde-9e2a-3a4b5c6d7e8f

access:
  apis:
    # Required for Pattern B — frontend reads bindings at startup
    - GET /api/apps/*/dependencies
```

Frontend code:

```jsx
// src/App.jsx — pure SPA, no server handlers
import { useEffect, useState } from 'react';

function useDependencyBindings() {
    const [bindings, setBindings] = useState(null);
    const [error, setError] = useState(null);

    useEffect(() => {
        const appId = window.__INFORMER__?.report?.id;
        if (!appId) return;
        fetch(`/api/apps/${appId}/dependencies`)
            .then(r => r.json())
            .then(({ items }) => {
                // items: [{ name, target, targetId, targetName, bound, ... }]
                // Reshape to { slotName: targetUuid } for easy lookup.
                const map = Object.fromEntries(items.map(i => [i.name, i.targetId]));
                setBindings(map);
            })
            .catch(setError);
    }, []);

    return { bindings, error };
}

function Dashboard() {
    const { bindings } = useDependencyBindings();
    const [hits, setHits] = useState(null);

    useEffect(() => {
        if (!bindings?.orders) return;
        fetch(`/api/datasets/${bindings.orders}/_search`, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ query: { match_all: {} }, size: 50 })
        })
            .then(r => r.json())
            .then(setHits);
    }, [bindings?.orders]);

    if (bindings && !bindings.orders) {
        return <p>This app needs setup — bind the orders dataset.</p>;
    }
    return hits ? <Table hits={hits} /> : <Spinner />;
}
```

The whitelist check passes because the slot's bound UUID was materialized into the app's allowed paths at deploy time.

**Trade-offs vs Pattern A:**

- ✓ No server-side directory needed
- ✗ Extra round trip on every cold load
- ✗ Frontend must handle the "binding not yet loaded" state in every dep-using component
- ✗ Local-dev mocks are harder — the dev plugin doesn't have real bindings to return
- ✗ The discovery endpoint has to be in `access.apis` — one more thing to remember

If you're at this point, consider whether adding a single `server/<route>.js` handler that wraps the dep call wouldn't be cleaner. Usually it is.

### Pattern C (forbidden) — Hardcoded UUIDs in frontend code

```jsx
// DON'T do this — even if the UUID matches the manifest's defaultBinding
const hits = await fetch('/api/datasets/7d5a9b1e-0c83-4bde-9e2a-3a4b5c6d7e8f/_search', {...});

// And don't do this — configIds in URL paths get rejected once the
// installer rebinds, and even before that the configId can be renamed.
const hits = await fetch('/api/datasets/admin:northwind-orders/_search', {...});
```

The whole point of declaring a slot was to make the binding an **installation choice**, not a hardcoded value. Hardcoded UUIDs/configIds:

- Break silently when the installer rebinds the slot to a different resource — new UUID is in the whitelist, your hardcoded one isn't, request gets 403'd
- Break on bundle export/import to a different tenant — UUIDs survive, but if the manifest is re-deployed against a different resource (likely if the publisher updates the app) you're still pointing at the old one
- Break when the underlying resource is renamed (configIds) or deleted

**If Claude finds itself writing `/api/datasets/<some-id>/_search` in frontend code, stop and pick Pattern A or B.**

### Decision tree

```
Does the app have (or could it have) a server/ directory?
├── Yes  → Pattern A (server handler with context.<slot>)
└── No
    └── Is the dep access happening from a widget HTML file,
        or a frontend component, or both?
        ├── Either   → Pattern B (runtime binding discovery)
        │             Add the dependencies endpoint to access.apis.
        └── Neither  → You don't have a dep access; this section
                       doesn't apply.
```

For most apps, Pattern A is the right answer. If the user asks for "a quick SPA dashboard" with no server-side code, gently push toward adding a single server route — the future-you who has to debug a 403 after an installer rebind will thank present-you.

### Author lookup endpoints (for filling in `defaultBinding`)

These are the endpoints **app authors** hit (via curl or Claude with `.env` configured) to find UUIDs to drop into `defaultBinding`. They are NOT the right way to access deps at runtime — that's what the patterns above are for.

| Endpoint | Returns | Use when filling in |
|---|---|---|
| `GET /api/datasets-list` | `[{ id (UUID), name, configId, ... }]` | `target: dataset` slots |
| `GET /api/queries-list` | `[{ id (UUID), name, configId, ... }]` | `target: query` slots |
| `GET /api/datasources-list` | `[{ id (UUID), name, configId, ... }]` | `target: datasource` slots |
| `GET /api/integrations-list` | `[{ id (UUID), name, slug, ... }]` | `target: integration` slots |
| `GET /api/apps-list` | `[{ id (UUID), name, naturalId, ... }]` | `target: app` slots |
| `GET /api/apps/{owner}:{name}/openapi.json` | The App's API contract (routes, params, roles, public surface) | Writing `context.<slot>.request()` calls against an `app`/`pack` slot (see `references/app-api.md`) |

(`GET /api/apps-list` is how you find the target App's UUID for a `target: app` slot's `defaultBinding`, and how the installer finds the App when binding through the app's dependency setup.)

Example: ask Claude to "find the UUID for the northwind-orders dataset" — Claude curls `$INFORMER_URL/api/datasets-list` against the configured `.env` credentials, finds the matching `configId`, and copies the `id` into `defaultBinding`.

### Common ES query patterns (for `context.<dataset>.search()`)

These shapes go into the `esQuery` argument of `context.<slot>.search()`:

```javascript
// Filter by exact value
{ query: { bool: { filter: [{ term: { status: 'active' } }] } } }

// Filter by range
{ query: { bool: { filter: [{ range: { amount: { gte: 1000 } } }] } } }

// Date range
{ query: { bool: { filter: [{ range: { date: { gte: '2026-01-01', lte: '2026-12-31' } } }] } } }

// Multiple filters (AND)
{ query: { bool: { filter: [
    { term: { region: 'North' } },
    { range: { amount: { gte: 1000 } } }
] } } }

// Sum / avg / min / max
{ aggs: { total: { sum: { field: 'amount' } } } }

// Group by field
{ aggs: { by_region: { terms: { field: 'region', size: 50 } } } }

// Group with nested metric
{ aggs: {
    by_region: {
        terms: { field: 'region', size: 50 },
        aggs: { total: { sum: { field: 'amount' } } }
    }
} }

// Date histogram
{ aggs: {
    by_month: {
        date_histogram: { field: 'date', calendar_interval: 'month' },
        aggs: { total: { sum: { field: 'amount' } } }
    }
} }
```

Returned shape:
- `result.hits.total` — total matching records
- `result.hits.hits` — array of `{ _source: { field1, field2, ... } }`
- `result.aggregations` — aggregation results (if requested)

## App Configuration (`informer.yaml`) — rule of thumb

Apps are configured with an `informer.yaml` file in the project root. It declares the app's **data dependencies** (typed slots bound at install time), any **raw API allowlist**, **widgets**, **agents**, **live channel relays** (`channels:`), and **custom roles**. It's uploaded automatically on deploy.

**Rule of thumb — read this before writing to informer.yaml:**

> **For typed resources (dataset / query / datasource / integration): always use `dependencies:` slots. Never `access: datasets:`, `access: queries:`, `access: integrations:`, or `access: datasources:`.**

The legacy `access:` block for typed resources still works at runtime, but it bypasses the install/rebind UI, doesn't support the typed-proxy dispatch (`context.<slot>.search(...)`), and silently breaks the install flow. `access:` keeps one legitimate use: the `apis:` sub-block for raw API paths that don't fit the typed-slot model (e.g. `GET /api/chat-models`; the AI model routes are granted automatically).

**Without either a populated `dependencies:` section or an `access:` declaration, ALL API access is blocked when the app runs in Informer.**

Minimal shape:

```yaml
# informer.yaml
dependencies:
  sales:
    target: dataset
    defaultBinding: 7d5a9b1e-0c83-4bde-9e2a-3a4b5c6d7e8f
  monthly_summary:
    target: query
    defaultBinding: 9a8b7c6d-5e4f-3a2b-1c0d-fedcba987654

access:
  apis:
    - GET /api/apps-list

roles:
  - id: viewer
    name: Viewer
```

For the full schema — slot field reference (`target` / `runAs` / `options` / `defaultBinding`), row filters on a Dataset slot with `$user.*` variables (any-of matching on multi-value fields and YAML lists, failing closed on an unset variable, which routes honor them), the modernization recipe for converting a legacy `access:` block to `dependencies:`, integration credential injection, the `libraries:` legacy carve-out, declaring env-var keys with `env:` (encrypted per-tenant values configured in Admin → Environment), and binding SQL parameters in a datasource slot's `query()` — load `references/informer-yaml.md`.

## Widgets — overview

Apps can expose **widgets**: small, self-contained HTML cards (declared in `informer.yaml`, served from `public/widgets/`) that render inside Informer's widget gallery as iframes at fixed grid sizes. Good for at-a-glance KPIs, sparklines, status indicators.

```yaml
# informer.yaml — widget declaration
widgets:
  cash-balance:
    entry: widgets/cash-balance.html
    label: Cash Balance
    size: { w: 2, h: 1 }
    refresh: 300
```

Widgets are **frontend code** — they access deps via the same three patterns as the main app, and Pattern A (server handler with `context.<slot>`) is strongly preferred because widgets reload on every refresh and the extra Pattern B round-trip shows up visibly.

Load `references/widgets.md` for: full widget HTML template (with theme, loading/error/ready states), SVG charts without libraries (Catmull-Rom spline), iframe constraints (no tooltip overflow, no external stylesheets), hover/filter patterns, project structure example.

## Persistence (App Workspace) — overview

Apps can opt into a **dedicated Postgres schema** by adding a `migrations/` directory with numbered `.sql` files. Informer provisions the schema lazily, isolates it per tenant, and drops it when the app is deleted. All app data access goes through server-side route handlers (`query()` callback) — published apps don't query the workspace from the browser.

```
my-app/
  migrations/
    001-create-orders.sql
    002-add-line-items.sql
```

In dev mode, the Vite plugin auto-provisions a `{slug}-dev` workspace and runs migrations on first start. Manual lifecycle via `npm run workspace:migrate` / `:reset`.

Load `references/persistence.md` for: migration file rules (append-only, alphabetic order, exact-once via `_migrations` table), dev workspace flow, `INFORMER_DEV_WORKSPACE` mechanics, full CRUD example.

The workspace is also a Datasource an admin can share with Teams and Users. **2026.2.0+**: the app declares which rows and columns each of those readers sees (`share:` in informer.yaml, policies and masked views in migrations) — load `references/data-security.md`. Handlers always read raw rows.

## Server-Side Routes — overview

Apps can include **server-side handler files** under `server/` that run in sandboxed V8 isolates on the Informer server. File-convention routing (Next.js-style) maps `server/orders/[id].js` to `/api/orders/:id`. **2026.2.0+**: a final `[...path].js` takes the rest of the path as one string, so one handler serves a tree of any depth.

`/api/{path}` is one namespace with manifest-driven precedence: an Informer platform API declared on your `access:`/`dependencies:` surface **occupies** its path (that method+path always proxies to the platform); every other path dispatches your app's own routes. Occupation is per-method — a `GET /api/tags` declaration leaves `POST /api/tags` to your routes. Don't name a route after a declared platform API: the declaration wins and the route becomes unreachable at that spelling (deploy warns about the collision).

> **Older servers (before Informer 2026.1.2):** app routes answer only at `/api/_server/{path}`. That legacy spelling remains routable on every version, but new apps should write the bare form.

```javascript
// server/orders/index.js
export async function GET({ query, context, request }) {
    const orders = await query('SELECT * FROM orders ORDER BY created_at DESC LIMIT 50');
    return orders;
}

export async function POST({ query, request }) {
    const { customer, total } = request.body;
    const [order] = await query(
        'INSERT INTO orders (customer, total) VALUES ($1, $2) RETURNING *',
        [customer, total]
    );
    return { status: 201, body: order };
}
```

Handlers receive a single argument with the sandbox helpers (`query`, `transaction`, `fetch`, `context`, `respond`, `emit`, `broadcast`, `notify`, `email`, `log`, `crypto`, `markdown`, `extractText`, `env`, `request`); `markdown` and `extractText` are also callable by name. `base64Encode` / `base64Decode` / `base64UrlEncode` / `base64UrlDecode` and `atob` / `btoa` are globals only: call them by name, since destructuring one from the argument binds `undefined`.

Sandbox constraints: no Node APIs, no filesystem, no direct network — all I/O is through the injected callbacks. **2026.2.0+** the standard web globals are there (`URL`, `URLSearchParams`, timers that end with the run, `TextEncoder`, `structuredClone`, `AbortController`, `Headers`); below it, none. 128 MB memory, 30s default wall-clock timeout (configurable via `config.timeout`).

Load `references/server-routes.md` for: full file-convention routing rules, every sandbox helper's calling shape and edge cases, return-value semantics, serving a file stored in a `bytea` column with a `column()` body (**2026.2.0+**: any size, byte ranges, the bytes never enter the isolate), `respond()` early-ack pattern, `log()` levels and behavior, `notify()` / `email()` (single + bulk; **2026.2.0+** on origin-mode servers `notify()` reaches the user's installed copy of the app, the `notifications:` declaration plus `__INFORMER__.notifications` drive the opt-in, and `notify(request.user, …)` or a value saved from `request.user` reaches an Informer user or one of the app's own accounts without the code telling them apart), `config.timeout` / `config.roles`, the full orders-API worked example.

A `GET` route read far more often than its data changes can declare `export const config = { cache: true }` (2026.2.0+): repeat requests get `304 Not Modified` without the handler running, until a workspace write, deploy or env change. Load `references/response-cache.md` before declaring it: reads through `fetch()` / `context` slots need a `ttl`, and `tables` must list every table the handler reads.

## Webhooks — overview

Apps can expose **token-gated external endpoints** under `webhooks/` for receiving callbacks from external services (Stripe, GitHub, Slack, Gmail push). Each URL carries a revocable webhook token as `?token=` — unguessable, not anonymous. Deploy issues no token: mint one per external service with `POST /api/apps/{id}/webhook-tokens` (the signed JWT is the response's `key`), or on **2026.1.4+** use **Copy URL** on the App admin panel's **Webhooks** tab, then hand out `…/api/apps/{naturalId}/_hook/{path}?token=<key>`. Handlers run as the app owner.

```javascript
// webhooks/github.js
export async function POST({ crypto, request, env, query }) {
    // GitHub sends `x-hub-signature-256: sha256=<hex>`
    const signature = (request.headers['x-hub-signature-256'] || '').replace(/^sha256=/, '');
    // verifyHmac computes the HMAC and constant-time-compares — no `===` timing leak
    const ok = await crypto.verifyHmac('sha256', env.GITHUB_WEBHOOK_SECRET, request.rawBody, signature);
    if (!ok) {
        return { status: 401, body: { error: 'Invalid signature' } };
    }
    // ...process the event
}
```

Webhook handlers receive the **same bag as server routes** — `query`, `transaction`, `fetch`, `context`, `respond`, `emit`, `broadcast`, `notify`, `email`, `crypto`, `markdown`, `log`, `env`, plus the base64 globals and `request.rawBody` (for HMAC verification). `notify()` and `email()` **are** available (handlers run as the app owner). The only differences are inbound identity: `request.user` is the **App owner** (a team App's first admin), never the caller, and `request.roles` is `[]` — the handler *runs as* the owner, so `fetch()`, `notify()`, and `email()` use owner credentials. Don't test `request.user` to detect a webhook call or identify who sent it.

**A provider with one webhook URL for every customer** (Slack's Request URL): on **2026.2.0+**, `env.<KEY>.relay: { integration, events }` has the License Manager forward the deliveries it carries to a `webhooks/` handler and fill `<KEY>` with the install's route secret. Only with an `lmint_` alias Entrinsik staff have set a Relay on, a `mode: shared` oauth2 integration, and a required `events` path; relayed events arrive unsigned, and only a connect registers.

Load `references/webhooks.md` for: file-convention routing, getting a webhook URL (minting, revoking and rotating webhook tokens, and what each `401` means), full HMAC verification examples (GitHub, Stripe, shared-secret), reading per-app secrets via the `env` bag (configured in **Admin → Environment** or declared as keys in `informer.yaml` `env:`), and the License Manager's relay.

## Embeddings — overview

Apps can maintain **vector embeddings over their own data** declaratively (Informer **2026.1.4+**). Ship an `embeddings/` folder with one file per use case — `GET` and `POST` handlers plus an optional `config` — and the platform runs an **embedding pump**: it asks your `GET` what's pending, chunks and embeds the content in billed batches, and hands the vectors to your `POST` to store in your own workspace tables. The platform holds no copy of the corpus and no progress ledger — your `GET`'s anti-join against your own vector table is the watermark.

```javascript
// embeddings/tickets.js — both halves required; deploy scans the folder like server/
export const config = { chunking: 'none', on: ['ticket.created'], revision: 1 };
export async function GET({ query, batch })  { /* SELECT pending rows → [{ id, content }] */ }
export async function POST({ query, batch }) { /* store batch.docs[].chunks[].embedding */ }
```

pgvector is provisioned in the workspace, so migrations can declare `vector(1536)` columns and search is plain SQL in `server/` handlers — every handler bag gains `embed(name, text)` for query-time vectors. It returns **`{ embedding, revision }`**, and the revision is not decoration: filter on it as well as ordering by distance, or a repointed embedding model silently returns near-random neighbours. Triggers (deploy backfill, `on:` events, cron, manual `_run` route) coalesce under a single-flight lease. The App admin panel's **Embeddings** tab shows per-use-case pump status (never run / up to date / indexed with gaps / queued / running / retry scheduled / last run failed, last run, last error, skipped docs) with a **Run now** action — the usual dev loop. Pump handlers are never reachable through the app's own API or webhooks and never appear in `openapi.json`. Full `app` type only, not legacy Magic Reports.

Load `references/embeddings.md` for: the use-case file contract (`config` strictness, `GET`/`POST` batch shapes), revision semantics (author bump + platform model repoint both surface as re-embed work), failure tombstones (`skipped: true` re-reporting), chunking profiles, pgvector migration + search examples, the status and `_run` routes, deploy behavior and gotchas.

## Channels — overview

Informer **2026.1.4+**, origin-mode servers only. Apps can push **live updates to every open page** over a WebSocket Informer owns for them, and take messages back from the page over the same socket. Name a channel (a relay of events you already `emit()`, or a gated one under `channels/`), subscribe on the page, and `broadcast()` from any server-side handler — no socket code, no credentials, no Redis in the App. **Requires an origin-mode server** (`app.appsBaseUrl`); read `window.__INFORMER__.platform.originMode` before the first `channel()` call and fall back to polling when it is not `true`. On a path-mode server the deploy warns (`channels_require_origin_mode`) and `__INFORMER__.channel()` throws `origin_mode_required`.

```yaml
# informer.yaml — every emit('order_created') is also broadcast to `orders` (`on` is required; the block declares relays only)
channels:
  orders:
    description: Live order activity
    on: [order_created, order_shipped]
```

```javascript
// server/orders/[id]/approve.js — broadcast is in every handler bag (routes, webhooks, tools, channel handlers)
export async function POST({ query, request, broadcast }) {
    const [order] = await query(`UPDATE orders SET status = 'approved' WHERE id = $1 RETURNING *`, [request.params.id]);
    await broadcast(`orders/${order.region}`, 'approved', order);   // fire-and-forget, { ok, seq }, kept briefly for reconnecting pages
    return order;
}
```

```javascript
// channels/rooms/[room].js — decide in join, announce in joined, hear the page in an event export
export async function join({ channel, request }) { return request.roles.includes('member'); }   // exactly true admits
export async function joined({ channel, request }) { await channel.broadcast('presence', { joined: request.user.username }); }
export async function typing({ channel, request }) { await channel.broadcast('typing', { user: request.user.username }, { replay: false }); }
```

```javascript
// on the page — lazy: nothing connects until the first on(); a wildcard hears every room
const room = __INFORMER__.channel('rooms/east');
room.on('approved', (order, frame) => refreshRow(order));      // frame.seq numbers frames per channel
room.on('connected', ({ replayed }) => setLive(true));         // after every (re)subscribe, missed frames replayed
room.on('error', err => { if (err.code === 'replay_gap') refetch(); });
await room.send('typing');                                     // runs the `typing` export above, as the viewer
__INFORMER__.channel('rooms/*').on('presence', (p, frame) => note(frame.channel, p));
```

Rule of thumb: **if you'd be upset it was lost, `emit`; if it'd be stale in a second anyway, `broadcast` (and `{ replay: false }`).** A channel with no `channels/` file is open to every viewer of the App and cannot receive `send()`; `@user/<username>` is private to that user with no file needed. You never see your own join from `join` — that is what `joined` is for. A dropped socket reconnects and replays on its own; refetch only on `replay_gap`.

**Channel actors** (2026.1.4+, `platform.capabilities.channelActors`): a `channels/` file that declares `config.actor` gets one long-lived sandbox per concrete channel instead of one per message — module variables are the channel's state, calls run one at a time, and `config.actor.tick` has the server call `tick({ dt, frame })` at a fixed rate. That is the tool for games, shared boards and presence rosters; without the capability the same file runs per message and never ticks. Load `references/channel-actors.md`.

```javascript
// channels/match/[id].js — one actor per match; the page sends inputs, the tick streams state
export const config = { actor: { tick: 30 } };
let state;
export function start({ channel, restored }) { state = restored ?? { id: channel.params.id, players: {} }; }
export function input({ payload, request }) { state.players[request.member] = payload; }   // request.member: this tab
export async function tick({ channel }) { await channel.broadcast('state', state, { replay: false }); }
export function snapshot() { return state; }                                               // survives a redeploy
```

Load `references/channels.md` for: the harness/App ownership model and the origin-mode requirement (`platform.originMode`), the `channels:` field reference and relay rules (`on` required), `channels/` handlers (`config.roles`, `join` must return exactly `true`, `joined` after admission, `leave` never throws, event exports for `send()`, the bag carries `channel` + `payload` + `request` and no `respond`), the inbound refusal table and per-user `inboundRate`, the `broadcast()` error table and the replay opt-out, wildcards and their fail-closed gating, the full client API (`since`, `connected`, `send()`, error codes `join_refused` / `rate_limited` / `budget_exhausted` / `handler_failed` / `disconnected` / `replay_gap` / `send_refused` / `origin_mode_required` / `unavailable`, auto-reconnect with replay, `request.member`, `serverNow()`), the React hook + store pattern, limits, what dev mode does and doesn't enforce (plugin 2.11.0+, server parity from 2.12.0), and the gotchas.

## Streams — overview

Files and large result sets move through **staged byte streams** — the bytes never enter the isolate. The page stages an upload with `__INFORMER__.upload(file)` and hands your route only the id; the route gets a **handle** whose methods ask the host to move bytes (`COPY FROM STDIN` into a table, bind as a `bytea` parameter). Exports go the other way: `downloads.create()` → `fromQuery(sql)` streams Postgres → browser, and returning the handle makes it the response.

```javascript
// server/import.js — a 100k-row CSV lands in about half a second; the handler never holds a row
export async function POST({ request, uploads, query }) {
    const upload = await uploads.get(request.body.uploadId);
    await query('CREATE TEMP TABLE staging (LIKE orders INCLUDING ALL)');
    await upload.copyInto('staging', { header: true });
    await query('INSERT INTO orders SELECT * FROM staging ON CONFLICT (id) DO UPDATE SET total = EXCLUDED.total');
    await upload.discard();
}

// server/export.js — return the handle: Content-Disposition: attachment; filename="orders.csv"
export async function GET({ downloads }) {
    const dl = await downloads.create({ filename: 'orders.csv' });
    await dl.fromQuery('SELECT id, customer, total FROM orders ORDER BY id');
    return dl;
}
```

Rule of thumb: **into a table → `copyInto()`; into a column → the handle as a parameter; into the isolate → only under 10 MB (`text()` / `json()` / `extractText()`).** Informer 2026.1.4+; older servers have no `uploads` / `downloads` in the bag, so feature-detect rather than assume.

Load `references/streams.md` for: the page helper's options (chunking, concurrency, retry, abort, resume + the fingerprint rule), the `_uploads` / `_downloads` route protocol and the six limits, `copyInto` options and identifier rules, `writeRows` / `write` / `end` / `dl.url` and the three delivery shapes, single-use downloads and `?keep`, the inline cap, what a refusal a route lets escape answers (and `retryAfter`), the error table, which handler surfaces have streams (not channel handlers), the phase 2 surface (`onEvent` and `task.created`, the `412` resend, `__INFORMER__.streams`, the listing/discard routes, forwarding to an integration with a handle as `data` / `form` or `into` — header ownership and what a failure leaves behind), and the dev-server emulation gaps.

## App Context

When running inside Informer (not dev mode), the app receives context:

```javascript
const appId = window.__INFORMER__?.report?.id;
const appName = window.__INFORMER__?.report?.name;
const theme = window.__INFORMER__?.theme; // 'light' or 'dark'
const roles = window.__INFORMER__?.roles; // string[] of assigned role IDs
const user = window.__INFORMER__?.user;   // { username, displayName } of the signed-in viewer
```

`user` is present on every render (main app and widgets). Its main job is naming the viewer's private channel — `` `@user/${__INFORMER__.user.username}` `` — see `references/channels.md`. `platform.originMode` says whether live channels can work at all on this server; read it before the first `channel()` call.

When the page is rendering a **widget entry** (not the main app), the context object also carries widget metadata:

```javascript
const widget = window.__INFORMER__?.widget; // { id, label } when rendering a widget; undefined otherwise
```

Use this to branch behavior between the main app surface and a widget render (different fetch URLs, different DOM layout, etc.).

In dev mode, the Vite plugin mocks this with placeholder values (theme defaults to `'light'`, roles defaults to `[]`, user defaults to `{ username: 'dev', displayName: 'Local Developer' }` — override with `mock.user` — no widget context).

### Responding to theme

Use the theme value to adapt your app's appearance:

```javascript
const theme = window.__INFORMER__?.theme || 'light';
document.documentElement.setAttribute('data-theme', theme);
```

```css
:root { --bg: #ffffff; --text: #1a1a1a; }
[data-theme="dark"] { --bg: #1e1e1e; --text: #e0e0e0; }
body { background: var(--bg); color: var(--text); }
```

To override the theme in dev mode, pass `mock.theme` in `vite.config.js`:

```javascript
import informer from '@entrinsik/vite-plugin-informer';

export default {
    plugins: [informer({ mock: { theme: 'dark' } })]
};
```

## HTML5 Client-Side Routing

Apps can use client-side routers (React Router, Vue Router, vanilla `history.pushState`) with HTML5 history mode. Use HTML5 routing — not hash routing — for cleaner URLs and shareable deep links. Hash routing also works but offers no benefit since the server fully supports history routing.

**How it works:** The server injects `<base href="/api/apps/{naturalId}/view/-/">` on every render, so all of your relative URLs (assets, router routes, anchor `href`s) resolve under `/-/`. The `/-/{path*}` route serves a real library file when one matches, and otherwise — for top-level HTML navigations (`Accept: text/html`) — falls through to the host `index.html`. That fall-through is what lets a hard refresh of `/-/orders/123` come back with the SPA shell instead of a 404. Asset requests (`<script src>`, `<link href>`, JSON `fetch()`) keep getting real 404s when their file is missing, so broken-asset bugs aren't masked.

**Best practices:**

- **Use relative paths everywhere.** Because the server sets `<base href>`, write `<a href="orders/123">` and `pushState({}, '', 'orders/123')` — never hard-code `/api/apps/...`. The same code works in dev (where there is no `<base>`) and production.
- **Derive the router `basename` from the `<base>` tag.** This makes it work in both prod (where the base is the full app-view path) and dev (where there is no `<base>` tag and routes live at the root).
- **Set explicit `Accept` on programmatic fetches that expect non-HTML responses.** The server uses `Accept: text/html` to choose between a real 404 and the SPA fallback, so an explicit `Accept: application/json` is the safest signal that you want a 404 if the file is missing.

### Setup with React Router

```jsx
import { createBrowserRouter, RouterProvider } from 'react-router-dom';

// In production, <base href> is set to /api/apps/{naturalId}/view/-/
// In dev mode (vite), there's no <base> tag — fall back to '/'.
const baseEl = document.querySelector('base');
const basename = baseEl ? new URL(baseEl.href).pathname : '/';

const router = createBrowserRouter(
    [
        { path: '/', element: <Home /> },
        { path: '/settings', element: <Settings /> },
        { path: '/dashboard/:id', element: <Dashboard /> }
    ],
    { basename }
);

function App() {
    return <RouterProvider router={router} />;
}
```

### Setup with Vue Router

```javascript
import { createRouter, createWebHistory } from 'vue-router';

const baseEl = document.querySelector('base');
const basename = baseEl ? new URL(baseEl.href).pathname : '/';

const router = createRouter({
    history: createWebHistory(basename),
    routes: [
        { path: '/', component: Home },
        { path: '/settings', component: Settings },
        { path: '/dashboard/:id', component: Dashboard }
    ]
});
```

### Vanilla `history.pushState`

```javascript
function getBase() {
    const baseEl = document.querySelector('base');
    return baseEl ? new URL(baseEl.href).pathname : '/';
}

// Navigate — pass a path relative to the base href.
function navigate(path) {
    history.pushState({}, '', getBase() + path.replace(/^\/+/, ''));
    render();
}

window.addEventListener('popstate', render);
```

### Dev Mode

In local development, Vite's dev server handles HTML5 fallback automatically — no extra configuration needed. Because the basename derivation above checks for the `<base>` tag (which Vite does not inject), routes resolve at the root in dev and under `/api/apps/{naturalId}/view/-/` in production with no environment-specific code.

### Important Notes

- **Asset 404s still fire when expected.** A `<script src="missing.js">` or `fetch('data.json')` for a file that isn't in the library returns a real 404 — the SPA fallback only triggers on `Accept: text/html` requests.
- **API routes are unaffected.** Requests to `/view/api/...` still proxy to the Informer API.
- **Empty path lands on the SPA root.** A request to `/api/apps/{id}/view/-/` (no path) serves the host page, so `<a href="">` or programmatic navigation to the base href works as expected.
- **Informer GO's address follows the router (2026.2.0+).** Each History API change is reported to GO, which writes it into its address (`/apps/{id}/orders/123`), so a reload, a copied link and Back reopen that page. Nothing to code beyond the basename above; a hash router's pages aren't reported. See `references/informer-yaml.md` → `contributes:`.

## App Roles

Apps can define custom roles that publishers assign when sharing. This enables role-based UIs — showing or hiding features based on the viewer's role.

### Defining Roles

Add a `roles:` section to your `informer.yaml`:

```yaml
# informer.yaml
roles:
  - id: viewer
    name: Viewer
    description: Can view reports but not take actions
  - id: approver
    name: Approver
    description: Can approve or reject requests
  - id: manager
    name: Manager
    description: Full management access
```

Each role has:
- `id` (required) — string identifier used in code
- `name` (required) — display name shown in share dialogs
- `description` (optional) — help text shown in share dialogs

### Reading Roles in App Code

```javascript
const roles = window.__INFORMER__?.roles || [];

if (roles.includes('approver')) {
    showApprovalPanel();
}

if (roles.includes('manager')) {
    showAdminSettings();
}
```

`roles` is a flat `string[]` of role IDs. It's always an array (empty if no roles are defined or assigned).

### How Role Assignment Works

- **Internal shares** — when a Publisher shares the app with a team/user, they can select which roles to assign via checkboxes in the share dialog
- **External links** — when creating an external share link, the Publisher selects roles in the Configure step; those roles are baked into the token
- **Publisher+ on the owning team** — automatically receives all defined roles (admin override)
- **No `roles:` section** — if `informer.yaml` has no `roles:` key, `window.__INFORMER__.roles` is `[]` (binary access, no role-based features)
- **Removed roles** — if a role is removed from `informer.yaml`, it silently disappears from users' role arrays; existing shares retain the stale role ID but it's filtered out at view time

### Mock Roles in Dev Mode

Configure mock roles in `vite.config.js`:

```javascript
import informer from '@entrinsik/vite-plugin-informer';

export default {
    plugins: [informer({ mock: { roles: ['approver', 'manager'] } })]
};
```

## App Accounts & Public Serving — overview

Informer **2026.2.0+**, origin-mode servers only. On deployments with per-app origins, an app can face the WORLD, not just
Informer users: `public: true` serves the page + assets anonymously,
`server/public/**` handlers dispatch with no session (`/api/public/...`,
`request.user = null`), and `accounts.issuers` gives the app its OWN
sign-up/login (`/_auth/signup|login|logout|reset`) with platform-held
credentials — plus OIDC (`/_auth/oidc/{name}`), a ready-made
"Sign in with Informer" link (`/_auth/informer`), and acceptance of other
apps' users (`accounts.accept`). For an organization's own people, `accounts: { tenant: {} }` lets an admin connect the tenant's identity provider in the app's Single sign-on section (Manage), and its button signs them in as **Informer users** (one sign-in for every shared app, platform APIs as them, custom user fields from the provider and SCIM) or as app accounts. Every door yields one unified
`request.user` (`{ id, issuer, subject, email, name, claims }`; Informer
viewers also keep `username`/`displayName`, and have `id` only on the app's
own pages in origin mode, so a stored key is `username ?? id`), and `request.roles` combines
the issuer's default with Users-tab grants. Account sessions can never call
platform APIs — the app's own routes are their surface.

**2026.2.0+** A few standards need more than the App's own doors: another site showing the App in a frame (`embedding:` + the installer's Allowed sites), keys the App signs with but never sees (`keys:`, `jwt.sign`, a JWKS on its origin) and `jwt.verify` for tokens others sign, an outside sign-in's `state`/`nonce` bound to the browser (`accounts.beginSignIn` / `finishSignIn`, which sign nobody in), and forms another site posts (`config.crossSite`, always signed out). An LMS gateway App does LTI 1.3 on these alone — load `references/app-standards.md`.

Load `references/accounts-and-login.md` for the full route table, manifest
shapes, and limits before building any of this.

## Embedded copilots — overview

An App's copilot is a chat it builds into its **own UI**: it streams from `POST /api/models/{model}/_chat` (granted to every App automatically, no `access.apis` entry needed), sends a static `system` prompt plus a per-turn `dynamicSystem` describing what the user is looking at, and acts through **client tools** that call the App's own routes. It works in a browser tab, on the App's own origin, as an installed PWA and inside Informer GO.

```tsx
const transport = useMemo(() => new DefaultChatTransport({
    api: '/api/models/go_everyday/_chat',
    prepareSendMessagesRequest: async ({ messages, id, trigger, messageId }) => ({
        body: { id, messages, trigger, messageId, system: SYSTEM, dynamicSystem: await currentContext(), tools: CLIENT_TOOLS }   // currentContext: your own route
    })
}), []);   // built once, so read anything that changes between turns through a ref (copilot.md)
// sendAutomaticallyWhen continues after tool calls, capped at 6 per user turn; the full hook is in copilot.md
const chat = useChat({ transport, experimental_throttle: 50, sendAutomaticallyWhen, onToolCall });   // a bare `throttle` is ignored
```

**Legacy:** `__INFORMER__.openChat()`, `showCopilot()` and `registerTool()` still drive Informer GO's docked copilot sidebar through 2026.2.0. Don't add new uses; replace them with an embedded copilot (copilot.md maps each call).

Three endpoints, all granted to every App: `_chat` (UI message stream, client and server tools), `_completion` (stream, one-shot text; no `outputSize`), `_object` (JSON, structured output; the one to call from `server/` routes). `appProxyStreaming` is off by default, so replies arrive whole through the App proxy: always pace the reveal.

Load `references/copilot.md` for: moving off the GO sidebar calls, the `useChat` transport and body, client tools with the continuation ceiling, server tools and approvals, streaming-markdown rendering rules, errors and session loss, persisting UIMessages, the server-route `_object` recipe, the model list, the vanilla stream reader, and defensive `_object` parsing.

## Agents — overview

Apps can declare **agents** in `informer.yaml` — AI-powered workflows that listen for events, execute tools defined in `tools/*.js`, and chain together to automate complex tasks. Two trigger paths: event-driven (via `emit()`) and cron-scheduled. Declare `onFailure: <event>` on an agent to emit an error event when a run terminally fails, so the workflow branches to a handler instead of stalling.

```yaml
# informer.yaml
agents:
  validate-order:
    description: "Validates new orders and checks inventory"
    instructions: |
      When an order_created event arrives, use check_inventory for each item.
      If all in stock, use update_status to confirm. Otherwise mark backordered.
    tools:
      - check_inventory
      - update_status
    on: order_created

  daily-digest:
    description: "Daily activity summary"
    instructions: |
      Query today's orders and send a notification.
    tools:
      - send_notification
    cron: "0 8 * * 1-5"
```

Tools live in `tools/` and share the same V8 sandbox as server route handlers. A tool exports a named `handler` that receives a **single bag** with the same service surface as routes/webhooks — `context` (typed deps), `query`, `transaction`, `fetch`, `emit`, `broadcast`, `notify`, `email`, `crypto`, `markdown`, `log`, `env` — plus `args` (the AI tool input) and `run` (`{ appId, agentId, runId, trigger }`):

```javascript
// tools/notifications/send_email.js
export const description = 'Email a user';
export const schema = { properties: { to: { type: 'string' } }, required: ['to'] };
export async function handler({ args, email }) {
    return await email(args.to, { subject: 'Hi', html: '<p>Hello</p>' });
}
```

Tool names mirror the file path with underscores: `tools/notifications/send_email.js` → `notifications_send_email`.

Load `references/agents.md` for: full `agents:` field reference (`tools` / `toolkits` / `assistants` / `on` / `cron` / `webSearch` / `onFailure` / `model`), tool file structure, event emission (server routes + agent chaining via `emit()`), the `onFailure` error-transition pattern (emit-on-terminal-failure with envelope + loop guard), toolkit integration (system-level + deploy validation), assistant prompt merging, cron lifecycle (separate `app_automation` table, bypasses event queue), who an agent acts as (the person who raised the event, the App's owner, `run.user`, refusal when the person can no longer act), agent REST API, local dev with `/api/_agent/{name}/_trigger`, full order-processing pipeline example.

## App Interfaces & Public Events — overview

**2026.2.0+.** Four ways Apps work together without naming each other:

- **Public events.** `public: true` on an `events:` entry delivers it to every App whose `target: app` / `pack` / `interface` slot reaches yours; they listen by their own slot name, `on: <slot>.<event>` (an agent, an `automations:` entry with `on` and a `route`, an embedding, a channel relay). At least once, identifiers only, chains stop 3 Apps out.
- **App interfaces.** A published contract (`tickets@1`) of operations, links, views and events. An App declares `implements:` and marks routes `config.implements: 'tickets.search'`; another depends with `target: interface` and calls `context.tickets.search({ text })`, reaching **only the tenant's default App**, which a superuser picks in Settings > Default apps — never implicitly, even with one implementer installed. Unresolved calls throw `422 dependency_unbound` with a `state` (`unset` / `gap` / `none` / `several`): surface it to the person. `all: true` reaches every implementer instead.
- **Handoffs.** `window.__INFORMER__.handoff({ link: 'tickets.create', params })` opens the tenant's App on its mapped page, pre-filled; the receiver confirms before acting and sends the person back with `handoffReturn()`.
- **Plugins and views.** An interface may define views, pages one App frames inside another's. A `target: interface` slot with `plugins: true` reaches the Apps your App's managers add in Manage › Plugins, in their order; your page frames each one's view with `__INFORMER__.mountView()`, and an implementer maps the view to a page under `implements:` and draws it through `__INFORMER__.view`. Views need origin mode, and a viewer allows a plugin that reads Informer once, outside the frame (`view_consent_required`).

Interface slots have no binding, no `defaultBinding`, and their `request()` reaches only `api: 'public'` routes. `npm run dev` types them but does not build them (boot logs `unknown target "interface"` and `context.<slot>` is `undefined`): deploy to try. Load `references/app-interfaces.md` for the worked example, every rule and error code, Default apps, and the below-2026.2.0 fallback.

## MCP server — overview

An app with an **`mcp/` directory** is an MCP server: outside AI clients (Claude, ChatGPT, Claude Code, Cursor) connect to a per-app endpoint, the user signs in through Informer, and the client can call the app's exposed tools. Deploy scans `mcp/` alongside `tools/`, so `npm run deploy` is the whole setup — **the folder is the declaration**, no manifest block or flag.

`mcp/` and `tools/` share the file contract (`description`, `schema`, `handler`), the sandbox, and the service bag. The only difference is who may call them, and it is load-bearing:

- **`tools/`** — the app's own agents call these. An agent tool is safe *because* its `instructions` (which you wrote) decide when it fires and with what.
- **`mcp/`** — any MCP client the app is shared with can call these, and so can the app's agents. A stranger's model picks the moment and the arguments, from your `description` and `schema` alone.

So a tool goes in `mcp/` only when it was **written knowing a stranger's LLM will call it**: narrow, self-describing, no assumption of surrounding context. Don't move an agent tool into `mcp/` to reuse it without re-reading it that way. Names live in one namespace across both folders (a duplicate fails the deploy); agents may reference `mcp/` tools, never the reverse.

```javascript
// mcp/find_order.js — the description IS the API doc; the calling model
// sees nothing else. Runs as the signed-in user (run.user / run.roles),
// run.trigger === 'mcp'.
export const description = 'Look up an order by customer name or number, with its shipment if it has one';
export const schema = {
    type: 'object',
    properties: { customer: { type: 'string' }, id: { type: 'integer' } },
    additionalProperties: false,
};
export async function handler({ args, query, run }) {
    const orders = await query('SELECT * FROM orders WHERE customer ILIKE $1 LIMIT 20', [`%${args.customer}%`]);
    return { found: orders.length, orders };
}
```

Connect by pasting the endpoint into Claude or ChatGPT, or with `claude mcp add --transport http my-app <endpoint>` (the endpoint is the `inf:app-mcp` rel and the admin panel's **MCP** tab; never hand-build it). The client introduces itself (a client metadata document, **2026.2.0+**, or dynamic registration), the person signs in, and the token is bound to that one app. Both introductions sit behind one tenant switch a Superuser turns on; while it's off, clients connect with an API-token header instead.

**2026.2.0+:** a tool can stop and ask the person for input with `await ask({ message, schema })` / `askUrl({ message, url })`; the call starts over with the answers, so ask before any write. `mcp/skills/<name>/SKILL.md` folders are the app's **skills**, instructions served over MCP, in Informer's chat and to its agents — `references/skills.md`.

Load `references/mcp.md` for: the `mcp/` vs `tools/` decision in depth (including the `emit()`-tool trap), writing tools for a context-free caller (descriptions as API docs, self-describing returns, no guessing), the identity model (`runAs` slots, `run.user`/`run.roles`, and why the app's own workspace is not per-caller so **the tool is the access control**), `export const needsApproval` (whether a copilot asks before a tool runs), tools that ask (who can answer, the restart model, the wire shape), the connect flow (client metadata documents, registration, the switch and its location per release, refusal reasons), curl-testing MCP 2026-07-28 and 2025-era, observability, and gotchas.

## CLI commands — overview

An app with a **`cli/` directory** has commands people run from their terminal with the Informer CLI (`inf`), as themselves (2026.2.0+; plugin 2.14.0+ deploys the folder; `npm run dev` doesn't run them). The file contract is the `mcp/` one — `description`, `schema`, `handler` — plus `export const cli` for positional arguments and listing; the path is the command (`cli/retro/add.js` → `inf my-app retro add`), and the schema becomes typed flags. **Only the CLI checks arguments against the schema**; a call from `curl` or a script reaches the handler as sent, so the handler checks what it relies on.

```javascript
// cli/move.js — inf my-app move I5-12 Done
export const description = 'Move an issue to another column';
export const schema = {
    type: 'object',
    properties: { key: { type: 'string' }, column: { type: 'string', enum: ['Todo', 'Doing', 'Done'] } },
    required: ['key', 'column'],
};
export const cli = { positional: ['key', 'column'] };

export async function handler({ args, query, reply }) {
    const [issue] = await query('UPDATE issues SET col = $2 WHERE key = $1 RETURNING key, col', [args.key, args.column]);
    if (!issue) throw new Error(`No issue ${args.key}`);
    return reply(`Moved ${issue.key} to ${issue.col}.`, issue);   // a terminal sees the sentence, a pipe the JSON
}
```

Load `references/cli.md` for: the five shapes of command and how to choose (plain, follow, a **session** whose `client` works in the person's folders, `--watch`, and a **view** — a board or dashboard the person drives with keys), the full file contract and its deploy warnings, schema → arguments, the CLI-only bag (`run.client`, `run.timeZone`, `reply()`, `follow()`, `client`), the building blocks a terminal draws, output and `--json`, who a command runs as (`inf login`, `inf install`, App API keys for CI), limits and billing, choosing between `cli/`, `mcp/` and `server/`, and the three lines to give people.

## PDF Export

Apps can be exported to PDF via `POST /api/apps/{id}/_print`.

### How it works

1. Informer opens your app in a headless browser (Puppeteer)
2. Waits for network requests to complete
3. Waits for `window.informerReady !== false` — undefined / null / unset all pass immediately; only an explicit `false` blocks until timeout. Set it to `false` early in your app shell, then to `true` once data is loaded.
4. Adds `.print` class to `<html>`
5. Captures the page as PDF using print media

### Signal when ready

Set `window.informerReady` to signal when your app is fully rendered:

```javascript
// Start of app
window.informerReady = false;

// After all charts/content rendered
window.informerReady = true;
```

### Rendering details

- **Print media is used** - Standard `@media print` CSS rules apply
- **`.print` class added** - Informer adds a `.print` class to `<html>` for additional targeting
- **Viewport is 1200px** by default (configurable via `viewportWidth` option)
- **Box shadows are removed** - They render as grey boxes in PDFs
- **Colors are preserved** - `print-color-adjust: exact` is applied automatically

### Print CSS

Use standard `@media print` rules or the `.print` class:

```css
/* Standard print media query */
@media print {
    body {
        background: white;
        color: black;
    }

    .no-print {
        display: none;
    }
}

/* Or use the .print class (added by Informer) */
.print .no-print {
    display: none;
}

/* Avoid page breaks inside elements */
.chart-container {
    break-inside: avoid;
}
```

### Print API options

```javascript
await fetch(`/api/apps/${appId}/_print`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
        format: 'Letter',        // Letter, Legal, Tabloid, A3, A4, A5
        landscape: false,
        viewportWidth: 1200,     // 400-2400, affects responsive layouts
        waitForReady: true,      // Wait for window.informerReady
        save: false              // true = save to downloads, false = return PDF
    })
});
```

## Reference Files

The orientation above points to each file; this is the canonical list of what's available under `references/`:

| File | Covers |
|---|---|
| `references/server-routes.md` | `server/` handlers, file-convention routing with `[param]` and `[...param]` catch-all paths, full sandbox-helper reference (`query`, `transaction`, `fetch`, `respond`, `notify`, `email`, `log`, `crypto`, `jwt`, `accounts`, base64/markdown globals), the web globals (`URL`, timers, `TextEncoder`, `Headers`, … **2026.2.0+**), `fetch()` binary envelopes, stored-file responses with `column()`, `request.app`, `request.callerApp`, `config.timeout` / `config.roles` / `config.crossSite` / `config.implements` / `config.action` (actions on Informer's items), worked CRUD example, push notifications and their opt-in (`notifications:`, `__INFORMER__.notifications`, `importScripts('/_app/push-sw.js')`) |
| `references/response-cache.md` | `config.cache` on `GET` routes — options (`ttl` / `vary` / `tables` / `edge`), what changes the `ETag` and what needs a `ttl`, never-tagged responses, the public-route store and overload relief (stale or unstored, never refused), CDN cache-key rules and `Vary`, verifying from `X-Informer-Cache`, the per-App switch and Clear, the deploy partial failures (bad declaration, non-plain `tables`, materialized views and foreign tables), `app.responseCache` / `app.heldFiles` server settings |
| `references/webhooks.md` | `webhooks/` handlers, getting a webhook URL (`POST /webhook-tokens`, **Copy URL**, revoke, rotate, the 401s), HMAC verification (`crypto.verifyHmac`), how webhooks differ from server routes (inbound identity only — same handler bag), the License Manager's relay (`env.<KEY>.relay`) |
| `references/persistence.md` | `migrations/`, dev workspace lifecycle, CRUD worked example |
| `references/embeddings.md` | The `embeddings/` folder — declarative vector embeddings via the platform pump (`config` + `GET`/`POST` contract), revision/re-embed semantics, tombstoned failures, pgvector columns + `embed(name, text)` search, status/`_run` routes |
| `references/ui-quality.md` | The six UI non-negotiables in depth — mobile-first layout, layout-shift prevention (skeletons, reserved dimensions, stable dialogs), TanStack Query freshness rules, sortable tables / AG Grid Community, spacing and vertical rhythm, icon brightness and where each icon surface comes from (gallery, tab, home-screen tile, marketplace, PWA manifest) |
| `references/widgets.md` | `widgets:` declaration, self-contained HTML template, iframe constraints, SVG charts without libraries |
| `references/copilot.md` | Embedded copilots on `_chat` — `useChat` transport, client tools and approvals, rendering, persistence, server-route `_object` calls, endpoint reference, moving off the GO sidebar calls (`openChat` / `registerTool` / `showCopilot`), attached tools that ask (`elicitation`, `_answer`) |
| `references/agents.md` | `agents:` declaration, `tools/*.js`, event chaining via `emit()`, cron lifecycle, toolkits/assistants, who an agent acts as, agent REST API, events from other Apps, `loadSkill` |
| `references/app-interfaces.md` | Public events (`public: true`, `<slot>.<event>`, delivery rules and the 3-step chain), automations that events start (`on`, the event body, retries), implementing an interface (`implements:` forms, `config.implements` and its deploy checks, interface events, mapping links and landing a handoff, `handoffReturn()`), depending on one (`target: interface`, resolution to the tenant default, the four states, the slot surface, `major()`, error table, `all: true` handles), handoffs from the page, plugins and views (`plugins: true`, `mountView()` and its error codes, implementing a view, origin mode), Default apps and its routes, `request.callerApp`, dev typings and what dev doesn't emulate, below 2026.2.0 |
| `references/person-automations.md` | Automations that act as each person — `runAs: user` declaration and its deploy checks, `__INFORMER__.automations` (`request` / `list` / `stop`) and every `request()` code, asking again to change a schedule or restart a stopped one, what the sheet or window shows and how the reach list is built from the manifest, the floor and per-person cap, who the route acts as, every way one stops, the dev stand-in |
| `references/channels.md` | Live broadcast to open pages and `send()` back — origin-mode requirement and `platform.originMode`, `channels:` relay block (`on` required), `channels/` handlers (`config` / `join` / `joined` / `leave` / event exports, the channel bag), `broadcast()` + error table + `{ replay: false }`, `@user/<username>`, wildcards, the `__INFORMER__.channel()` client API (`since`, `connected`, `send()`, error codes, reconnect + replay, `replay_gap`), `broadcast()` vs `emit()`, limits (`inboundRate`, `replay`), dev-mode coverage (plugin 2.11.0+, server parity from 2.12.0) |
| `references/channel-actors.md` | Channel actors — when to use one, `config.actor` (`tick` / `idleMs` / `memoryMb` / `snapshotMs`) and its deploy checks, the exports and call order (one at a time, the queue, skipped ticks), `request.member`, the actor bag (no `fetch` / typed `context`), own-channel broadcasts, why an actor stops, snapshots across redeploys and dead servers, the cluster and `unavailable`, `ACTOR` / `ACTOR_IDLE` billing, the `app.channels.actors` limits, `serverNow()`, dev emulation (plugin 2.13.0+) |
| `references/streams.md` | Staged uploads/downloads — `__INFORMER__.upload()` on the page, `uploads.get(id)` → `copyInto()` / bytea parameter / inline reads under the 10 MB cap, `downloads.create()` → `fromQuery()` / `writeRows()` / `return dl` / `dl.url`, the six limits, transfer events and `__INFORMER__.streams`, forwarding to an integration (`data` / `form` / `into`), what an escaped refusal answers and `retryAfter`, error table, dev-server emulation gaps |
| `references/mcp.md` | The `mcp/` folder, `mcp/` vs `tools/` split, writing tools for a context-free caller, identity (`runAs` / `run.user` / `run.roles`, workspace-not-per-caller), `needsApproval` in chat, tools that ask (`ask` / `askUrl`, elicitation, `requestState`), the per-app endpoint (MCP 2026-07-28 and 2025-era), connecting (RFC 9728 discovery, client metadata documents, dynamic registration, the tenant switch, `iss`, loopback ports, refresh `scope`), curl testing, observability |
| `references/skills.md` | App skills — the `mcp/skills/<name>/` folder and `SKILL.md` frontmatter, `metadata.roles`, deploy failures and warnings, the snapshot, how skills reach MCP clients (`skills/list`), Informer's chat (`getInstructions`) and agents (`loadSkill`), dev and older-server behavior |
| `references/cli.md` | The `cli/` folder — the five shapes of command, command file contract (`cli`, `confirm`, `roles`, `complete`, `watch` + `added` / `changed` / `removed`), schema → arguments, the CLI-only bag (`run.client`, `run.timeZone`, `reply()`, `follow()`, `client`), sessions and folder access (`read` / `write` / `mirror`), `--watch`, building blocks and `client.display`, interactive views (`render`, `init`, `actions`, `event`, `loaders`, `view.follow`), output and `--json`, identity, `inf install`, App API keys for CI, limits and billing, `cli/` vs `mcp/` vs `server/` |
| `references/informer-yaml.md` | Full `informer.yaml` schema deep dive — slot fields, `$user.*` variables and Dataset row filters (any-of, fail-closed, every search path), modernizing legacy `access:` blocks, declaring env-var keys with `env:`, datasource slot query parameters, the `notifications:` push opt-in, `target: interface` slot fields, `keys:` / `embedding:`, `clientCredentials` / `clientAssertion` / `$env` Integration addresses, `env:` values and `app:manage`, `contributes:` menu entries and deep pages, the `meta:` block (About this app's docs link, Help & support, its key) |
| `references/docs-html.md` | In-gallery `docs.html` page, in-app `?` help button, `README.md` fallback, links to About this app / Help & support / Manage (`meta:`, `__INFORMER__.links()`, `meta.open()`) |
| `references/api-reference.md` | Raw API surface behind the typed-slot proxy (useful for diagnostics) |
| `references/app-templates.md` | HTML/CSS/JS starter snippets — charts, layouts |
| `references/wasm-workers.md` | Running WASM / Web-Worker libs in the sandbox — why `new Worker(url)` fails on the opaque origin, the local-bundle + blob-worker pattern, handing wasm to the worker as a blob URL, external fetch targets as `data` Approved Resources, loading Informer data into the engine, WASM in server-side handlers (synchronous constructors everywhere, async entry points on 2026.1.4+) |
| `references/warehouse-etl.md` | Warehouse / ETL apps — the sync-route pattern, `load()` forms (replace / append / upsert with key + prune, targeted `deletes`, multi-table `into`, `dryRun`, batch hooks), streaming ingest, `schedule()`, `automations:`, the task ledger and its SSE surface, what the warehouse UI must cover |
| `references/connector-gotchas.md` | Per-connector traps for source walkers (QuickBooks, Salesforce, …) — hidden inactive rows, pagination quirks, incremental watermark fields, deletion detection |
| `references/data-security.md` | Who sees which rows and columns of an app's own database once its Datasource is shared — `share.variables` / `share.rules` / `share.columns` in informer.yaml, hand-written policies with `inf_unrestricted()` / `inf_vars()` / `inf_role()`, masked views (`inf_mask_view`), the traps (open tables, owner-rights views, matviews), what the admin does in Manage › Data access |
| `references/semantics.md` | `semantics.yaml` grammar (types / units / enum values, `decimals`, computed `expr`, `bins`), locale overlays, categories and links, the `exposure` policy, the resolved layers (tenant over vendor over scan) |
| `references/accounts-and-login.md` | The organization's sign-in (`accounts.tenant`, `/_auth/providers`, the Single sign-on section, Informer users vs app accounts), custom user fields from the provider and SCIM, public serving (`public: true`, `server/public/**`), the app's own accounts (`accounts.issuers`, `/_auth/*`), OIDC (with Sign in with Apple's `responseMode: form_post`) and "Sign in with Informer", `request.user` / `request.roles`, notifying an account, limits |
| `references/app-standards.md` | Allowed sites (`embedding:`, Manage › Allowed sites, `frame-ancestors`, the API with `If-Match`), App keys (`keys:`, `jwt.sign`, `/.well-known/jwks.json`, rotation), `jwt.verify` / `jwt.decode` and every `jwt_*` code, outside sign-ins (`accounts.beginSignIn` / `finishSignIn`, browser binding, `accounts_*` codes), `config.crossSite` (signed out, raw form, refusals), Integrations signed with an App key at `$env` addresses, `app:manage` for Secrets and Allowed sites, the LMS gateway (LTI 1.3) worked example, dev-server stubs, below 2026.2.0 |
| `references/plugins-to-apps.md` | Moving a server plugin's screens to an App — the rule (an App, unless it extends the engine), each plugin job and what replaces it, `entityAction` → `config.action` field by field, why a navigation entry needs no icon of its own, the steps, below 2026.2.0 |

## Terminology Note

Informer Apps were previously called "Magic Reports". The underlying technology is the same — the rename reflects their broader role as full applications, not just static reports. The deploy tool automatically detects which API your server supports (`/api/apps` or the legacy `/api/reports`) and uses the correct one.
