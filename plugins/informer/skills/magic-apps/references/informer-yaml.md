# `informer.yaml` Deep Reference

> **Load this reference when:** writing or modernizing `informer.yaml` — declaring `dependencies:` slot fields (`target`, `runAs`, `options`, `defaultBinding`), wiring row-level security via `$user.*` variables, migrating a legacy `access:` block to typed slots, deciding when `access.apis:` / `access.libraries:` still apply, or binding SQL parameters in a datasource slot's `query()` (`$name`, `params`, `inputs`, `language`, never interpolating request input); declaring `keys:` or `embedding:`; an App-owned Integration with `authType: clientCredentials`, `clientAssertion` or `$env.KEY` addresses; who may set `env:` values (`app:manage`); proposing user-menu entries and search pages (`contributes:`), accepting them through `/api/app-entries`, and deep pages (`/apps/{id}/<path>`).
>
> **Not in this file:** how handler code calls the other slots (`context.<slot>.method()`) — see SKILL.md "Accessing Your Dependencies". Widget declarations (`widgets:` block) — see `widgets.md`. Agent declarations (`agents:` / `events:` blocks) — see `agents.md`. Custom role definitions (`roles:` block) — see SKILL.md "App Roles". The `channels:` relay block's shape is below; its runtime semantics (`broadcast()`, `channels/` handlers, the page API) — see `channels.md`. The `notifications:` opt-in declaration's shape is below; `notify()` and the page API — see `server-routes.md`. `target: interface`, `implements:`, public events and `automations:` started by `on` have their shapes below; the model and every rule — see `app-interfaces.md`. `automations:` with `runAs: user` has its shape below; asking each person and every rule — see `person-automations.md`. `keys:` and `embedding:` have their shapes below; `jwt`, the published key set, allowed sites, outside sign-ins and `config.crossSite` — see `app-standards.md`. Actions on Informer's items (`config.action`, accepted as these entries are) — see `server-routes.md`. The `meta:` block's shape is below; About this app and the links an App draws from it — see `docs-html.md`.
>
> **Availability:** `informer.yaml` ships in every App release (2026.1.0+), so there is nothing to detect for the file itself. Later additions carry their floor in their own section: `altBaseUris` on the Integration record **2026.1.1+**, SQL parameter binding **2026.1.3+** (`inputs`) and **2026.1.4+** (`params` alone), `requires:` and `channels:` **2026.1.4+**, the dataset row-filter rules (any-of matching, Default Value, fail-closed) **2026.1.5+**, and `notifications:`, `share:`, row filters on every search path, `target: interface`, `implements:` and public events, `runAs: user` automations, `keys:`, `embedding:`, `clientCredentials` / `clientAssertion` / `$env` Integration addresses, `env:` values needing `app:manage`, `contributes:`, `meta:`, and `env.<KEY>.relay` **2026.2.0+**. Below a floor, follow that section's fallback.

Apps are configured with an `informer.yaml` file in the project root. This single file declares the app's **data dependencies** (typed slots that get bound at install time), any **raw API allowlist** the app needs, **widgets**, **agents**, **live channel relays** (`channels:`), the **push notification opt-in** (`notifications:`), and **custom roles**. It's uploaded automatically on deploy.

```yaml
# informer.yaml

# Typed slots the installer binds at first deploy. Slot names are referenced
# from server-side handler code as `context.<slot>.<method>(args)` and from
# frontend code via runtime binding discovery — see SKILL.md "Accessing
# Your Dependencies" for the patterns.
dependencies:
  sales:
    target: dataset                                          # one of: dataset, query, datasource, integration, app
    description: Sales fact table
    defaultBinding: 7d5a9b1e-0c83-4bde-9e2a-3a4b5c6d7e8f     # UUID — pre-binds on first deploy. Look up via GET /api/datasets-list.
  customers:
    target: dataset
    defaultBinding: 1f2e3d4c-5b6a-7980-1234-56789abcdef0
  monthly_summary:
    target: query
    defaultBinding: 9a8b7c6d-5e4f-3a2b-1c0d-fedcba987654
  salesforce:
    target: integration

# Raw API allowlist for endpoints that don't fit the typed-slot model.
# Coexists with `dependencies:`; both are honored.
access:
  apis:
    - GET /api/apps-list

roles:
  - id: viewer
    name: Viewer
    description: Can view reports but not take actions
  - id: approver
    name: Approver
    description: Can approve or reject requests
```

## Rule of thumb (READ THIS BEFORE WRITING TO informer.yaml)

**For typed resources (dataset / query / datasource / integration): always use `dependencies:` slots. Never `access: datasets:`, `access: queries:`, `access: integrations:`, or `access: datasources:`.**

The legacy `access:` block for typed resources still works at runtime, but:

- It bypasses the install/rebind UI — every change forces a manifest edit + redeploy.
- It doesn't support the typed-proxy dispatch (`context.<slot>.search(...)`) — handlers would have to hand-build URLs.
- `npx informer-init`'s older scaffolds wrote empty `access: { datasets: [] }` blocks; if you find one in an existing `informer.yaml`, **replace it with `dependencies:`** — don't preserve the legacy shape "for consistency with the existing file."

`access:` keeps **one** legitimate use: the `apis:` sub-block for raw API paths that don't fit the typed-slot model (e.g. `GET /api/chat-models`, custom server routes). Everything else goes under `dependencies:`. The AI model routes (`_chat`, `_completion`, `_object`) need no entry: every App is granted them as the viewing user.

**Important:** Without either a populated `dependencies:` section or an `access:` declaration, ALL API access is blocked when the app runs in Informer.

## `dependencies:` slot fields

| Field | Required | Description |
|-------|----------|-------------|
| `target` | yes | `dataset`, `query`, `datasource`, `integration`, `app`, `pack`, or (**2026.2.0+**) `interface` |
| `interface` | `target: interface` only | **2026.2.0+** The interface majors the slot speaks, most preferred first, all of one interface: `tickets@1` or `[tickets@2, tickets@1]`. Author-owned, refreshed every deploy. See `app-interfaces.md` |
| `all` | no | **2026.2.0+** `target: interface` only. `true` reaches every App implementing the interface (`list()` / `get(id)`) instead of the tenant's default. See `app-interfaces.md` |
| `plugins` | no | **2026.2.0+** `target: interface` only, never with `all`. `true` reaches the Apps your App's managers add in Manage › Plugins, in their order (`list()` / `get(id)`, each handle with `views`), and lets your page frame their views. Its `description` leads the slot in Manage › Plugins and the install offer. See `app-interfaces.md` |
| `description` | no | Author-facing copy shown in the install/rebind UI |
| `runAs` | no | `user` (default) or `owner`. `owner` bypasses the viewing user's permissions — use sparingly |
| `options` | no | Per-target options (e.g. dataset filters), validated against the driver's schema |
| `defaultBinding` | no | A **UUID** the slot binds to automatically on first deploy. UUIDs (not configIds) so the binding survives a bundle export/import and isn't broken by users renaming the underlying resource. Look up the UUID from the resource's list endpoint (e.g. `GET /api/datasets-list`). **Never overwrites a binding the installer has already chosen** — re-deploys won't silently rewire a hand-bound slot. |

> **Legacy note:** You can also use a standalone `data-access.yaml` file (without the `access:` wrapper key). If both files exist, `informer.yaml` takes precedence. New apps should use `informer.yaml` with `dependencies:` since it supports typed slots, raw API allowlists, widgets, and roles in one file.

## `target: app` (app-to-app dependencies)

Bind another installed App to call its server routes. The slot exposes a single method:

- `request({ method, url, params, data })` — invoke one of the target App's `server/` routes (the same axios-shaped options as `integration`; returns the parsed body, a non-2xx upstream throws). **One hop only**: an App reached through a dependency can't then chain into a third (or back into the caller) — a second hop throws 508 with `errorCode: 'app_dependency_depth_exceeded'`. Dispatch goes through the target App's own gate: the slot's `runAs` identity must have read access to the target, the target route's `config.roles` apply, and compute is metered against the target.

App slots bind like every other target — read access to the target App is the bar (same as datasets/queries/datasources/integrations), and a `defaultBinding: <app-uuid>` pre-binds on first deploy (find the UUID via `GET /api/apps-list`). An App can't bind to itself (400, including a self-referencing `defaultBinding`). Unbound/broken slots throw the standard 422 `dependency_unbound` / `dependency_broken` contract.

Before writing calls against the slot, fetch the target's contract (`GET /api/apps/{owner}:{name}/openapi.json`) and set up typed dev bindings — see `references/app-api.md`. A marketplace-destined consumer should declare `target: pack` (pin by marketplace slug + semver range) instead of `target: app`; the pack form is covered in the **marketplace-publishing** skill.

**To run SQL over another App's data, don't use `target: app`.** Bind that App's **workspace datasource** through a `target: datasource` slot instead: every App has a first-class workspace Datasource, and binding it gives you the standard `query({ language, payload, params })` surface (see "Datasource slot queries") with the datasource's own ownership and access rules.

## `target: interface`, `implements:` and public events (Informer 2026.2.0+)

Shapes only; the model, the runtime surface, handoffs and every rule are in `app-interfaces.md`.

```yaml
dependencies:
  tickets:
    target: interface              # whichever App the tenant made its default for tickets
    interface: [tickets@2, tickets@1]
  courses:
    target: interface
    interface: course@1
    all: true                      # every App implementing course@1
  panels:
    target: interface
    interface: results-panel@1
    plugins: true                  # the Apps this App's managers add in Manage › Plugins
    description: Panels beside a query's results

implements:                        # the interfaces this App provides
  tickets@1:
    links: { create: /tickets/new, view: /tickets/:key }
    events: { created: ticket_created }
  results-panel@1:
    views: { panel: /panel }       # the page another App frames for the view; each :name is a whole segment, filled from params

events:
  ticket_created:
    public: true                   # delivered to Apps whose slot reaches this one, as <slot>.ticket_created

automations:
  ticket-filed:
    on: tickets.created            # an event starts the route (beside or instead of interval)
    route: /_server/tickets/heard
  brief:
    description: Writes your morning brief from yesterday's activity   # what each person reads when asked
    route: /_server/brief
    interval: "30 6 * * 1-5"      # the schedule each person is offered
    runAs: user                    # acts as each person who allows it; default owner
```

- A `target: interface` slot stores no binding: `defaultBinding` is rejected, and it reaches nothing until a superuser picks the tenant's default in Settings > Default apps, even with one implementer installed.
- A public event's name has no dot and is at most 64 characters. One bad declaration in `events:` (a dotted public name, a `public` that isn't a boolean, shorthand such as `status_changed: public`) voids the whole block, webhooks included. Below 2026.2.0 `public:` is stored and ignored: the event stays inside its App.
- Below 2026.2.0, `target: interface` fails the deploy, `implements:` is ignored, and an `automations:` entry with `on` and no `interval` is skipped.
- A plugins slot whose interface defines views deploys with the warning `interface_plugins_views_need_origin_mode` on a server without Apps on their own origins: its server-side calls work, its views never frame. A view's path starts with `/` and has no `#` or dot segments, takes each `:name` as a whole segment, has no empty segment, and isn't under Informer's own routes, or the deploy fails (see `app-interfaces.md` → Implementing a view); a view the interface defines with no page mapped, a mapped view it doesn't define, and a `:name` that isn't one of the view's required string params each deploy with a warning.
- `runAs: user` (**2026.2.0+**) needs `route` and `interval`, takes no `on`, and fires no more often than every 15 minutes; any `runAs` other than `owner` or `user` fails the deploy. The page asks each person with `__INFORMER__.automations.request(name)`. Below 2026.2.0 `runAs` is ignored and the entry fires as the owner on its `interval`; `requires:` refuses that deploy only on 2026.1.4+. Every rule — see `person-automations.md`.

## Migrating an old `access:` app to `dependencies:`

Older apps declared their data via `access:` blocks. The runtime still extracts those, but they don't surface in the install/rebind UI — every change requires editing the YAML and redeploying. Convert them to `dependencies:` slots so the install panel can re-bind without manifest edits.

**Safety net: a snapshot is taken automatically — but only when there's something to migrate.** When the server-side modernize route finds at least one entry to convert, it snapshots the live app (manifest, library files, workspace data) *before* rewriting anything. If the result is wrong, restore from the returned `snapshotId`. If nothing migratable is found, the route short-circuits with `unchanged: true` *before* snapshotting — no snapshot churn on no-op calls. You can also open a draft first if you'd rather review before applying — drafts still work but aren't required.

The recipe Claude follows when asked to modernize:

1. Read the current `informer.yaml` (or legacy `data-access.yaml`).
2. For each entry under `access.datasets` / `access.queries` / `access.datasources` / `access.integrations`, generate a `dependencies:` slot:
   - **Slot name** — derive from the resource's `naturalId` last segment, snake-cased. `admin:northwind-orders` → `northwind_orders`. Resolve clashes by appending the resource type or a number.
   - **`target`** — singular form of the parent section (`datasets` → `dataset`, etc.).
   - **`defaultBinding`** — the resource's **UUID** (resolve via the matching `*-list` endpoint, e.g. `GET /api/datasets-list`). UUIDs survive bundle round-trips and aren't broken by configId renames; configIds in `defaultBinding` will be rejected at deploy.
   - Carry `filter` / `headers` / `params` / `paths` (when present on a structured access entry) into `options:`.
3. Remove the migrated entries from `access:`. **Keep `access.apis`** — raw paths don't have a slot model. An entry for an AI model route (`POST /api/models/…/_chat`, `_completion`, `_object`) is optional, since every App is granted those as the viewing user; keep it only if it says `runAs: owner`.
4. Update any server-side handler code that referenced these resources by `naturalId` to use the slot name instead (`context.northwind_orders.search({...})` etc. — the slot name is a property of `context`, not nested under `context.dependencies`).
5. Deploy the draft. Auto-bind runs through `defaultBinding`. An unresolvable `defaultBinding` (target missing or unreadable on this instance) doesn't fail the deploy — it logs a warning, and a required slot surfaces a `default_binding_unresolved` warning telling the admin to bind it in Settings. Author errors (a non-UUID value like a configId, or a target type that doesn't support `defaultBinding`) are still fatal.
6. Review via the draft diff, then commit.

```yaml
# Before
access:
  datasets:
    - admin:northwind-orders
    - id: admin:orders
      filter:
        region: $user.custom.region
  queries:
    - admin:daily-summary
  apis:
    - GET /api/chat-models

# After — defaultBinding values are UUIDs resolved from each
# configId via the matching `*-list` endpoint at modernize time.
dependencies:
  northwind_orders:
    target: dataset
    defaultBinding: 7d5a9b1e-0c83-4bde-9e2a-3a4b5c6d7e8f
  orders:
    target: dataset
    defaultBinding: 1f2e3d4c-5b6a-7980-1234-56789abcdef0
    options:
      filter:
        region: $user.custom.region
  daily_summary:
    target: query
    defaultBinding: 9a8b7c6d-5e4f-3a2b-1c0d-fedcba987654
access:
  apis:
    - GET /api/chat-models   # raw API — stays in access
```

## `requires:` (platform floor; Informer 2026.1.4+ enforces it, older releases ignore the key)

```yaml
requires:
  informer: '>=2026.1.4'   # semver range against the Informer build version
```

Refuses the deploy on a server that does not satisfy the range, before
anything runs and from every entry point (CLI, builder, draft commit,
marketplace install), with a message naming both versions (`code:
apps_requirement_unmet`). Hotfix/RC builds count as their base version.
Unknown keys and non-semver ranges are refused. Use it only for an app that
cannot work without a newer platform feature: **older releases never read
this key**, so an app that should still install on them leaves it out and
feature-detects at runtime (`platform.capabilities`, see `server-routes.md`).
`@entrinsik/vite-plugin-informer` 2.10.0+ enforces the range itself at deploy,
so a declared floor is honoured even against a server that cannot read it —
except 2026.1.3. Plugin 2.10.0 through 2.12.0 take 2026.1.3 as the release that
enforces the range server-side, but 2026.1.3 shipped as a hotfix without it, so
against that release neither side checks the range.

## `env:` (environment variables)

Apps declare environment variable **keys** their handlers read at runtime.
Values are NOT stored in `informer.yaml` — they live encrypted in the app's
Environment, set per-tenant via the **Admin → Environment** tab.

```yaml
env:
  STRIPE_KEY:
    description: Stripe secret key for live API calls
  API_BASE_URL:
    description: Base URL of the upstream API the app talks to
  WEBHOOK_SECRET:
    description: HMAC secret for inbound webhook signature verification
```

**What deploy does with this:**

- For each declared key, the deploy seeds an **unset placeholder** row in the
  app's Environment (value `NULL`). The keys appear in the Admin → Environment
  tab as "Not set" so an installer knows exactly which secrets to fill in for
  their tenant.
- Reconciliation is **additive only** — re-deploys sync each row's
  `description` from the manifest but **never touch a value** the installer
  has set, and **never delete** a row whose key was removed from the manifest
  (env rows are user data, not deploy-derived projections).

**Accepted shapes** (all tolerated — pick what reads best in your manifest):

```yaml
env:
  STRIPE_KEY:                   # bare key, no description
  API_URL: Base URL of the API  # bare string is treated as the description
  GREETING:
    description: Friendly app greeting (not secret — safe demo value)
```

**Reading them in handlers** — the `env` bag is injected into every server
route, webhook, and agent tool:

```javascript
// server/charge.js
export async function POST({ env, fetch }) {
    const res = await fetch('https://api.stripe.com/v1/charges', {
        method: 'POST',
        headers: { Authorization: `Bearer ${env.STRIPE_KEY}` },
        // ...
    });
}
```

Only keys with a value present appear in `env` — declared-but-unset keys are
absent, so `env.STRIPE_KEY` is `undefined` until the installer fills it.
Values are **encrypted at rest** and **never returned** by any API; the
Environment tab shows masked previews only.

**Who sets a value — `app:manage`** (**2026.2.0+**). A value can decide where
the app's credentials or signed assertions go, or what its code trusts (an
LMS's key set, issuer, client id), so setting or deleting one
(`PUT` / `DELETE /api/apps/{id}/environment/{key}`) takes `app:manage`: on an
App, an Admin of the owning team with Apps: create; on a Magic Report, its
Designer. A Member+ gets `403` through the API, the CLI or MCP, and Setup lists
the keys to them without an editor; reading the list still takes `app:bind`.
Write the app's setup instructions (`docs.html`, its own setup screen) for
those managers, not for every member. On 2026.1.x setting a value takes
`app:bind` (Member+).

**A value the License Manager's relay fills — `relay:`** (**2026.2.0+**).
An env entry may carry `relay: { integration, events }`, both required: when
the named `oauth2`, `mode: shared` integration connects through a relayed
License Manager alias, the route secret lands in that key and the relay posts
to the `webhooks/` handler `events` names. See `webhooks.md`, "One URL for
every customer".

**Cross-tenant bundles:** when an app is exported and imported into another
tenant, keys + descriptions travel but **values do not** — the receiving
installer fills them per-tenant. (Encryption is tenant-scoped, so values
couldn't be re-used across tenants anyway.)

> **Legacy note:** earlier guidance told app authors to `PUT /api/apps/{id}`
> with `{ defn: { env: { … } } }`. That path is gone — it leaked secrets in
> plaintext through `GET` responses. Use the Environment tab (or declare keys
> in `env:`) instead.

## `channels:` (live channel relays; Informer 2026.1.4+, origin mode)

Maps a live channel to the app events it should carry. Every `emit()` of a
listed event still creates the durable app event (agents trigger as before)
**and** is also broadcast to the channel with the same event name and payload,
so open pages subscribed via `__INFORMER__.channel(name)` update with no
handler changes. Requires an origin-mode server; see `channels.md` for the
runtime side (`broadcast()`, `channels/` handlers, the page API, limits).

```yaml
channels:
  orders:
    description: Live order activity for the Order Desk dashboard
    on: [order_created, order_shipped]
  payments:
    on: payment_received          # a single string is fine
```

| Field | Required | Description |
|-------|----------|-------------|
| `description` | no | Author-facing note, ≤ 500 chars |
| `on` | **yes** | Event name or non-empty list of event names to relay into this channel. Persisted as an array on `app.defn.channels` |

**The block declares relays and nothing else.** It is not a channel registry
and not access control: a channel nobody relays into needs no entry (an
undeclared name is already subscribable — `broadcast()` to it from handlers),
and a gated channel needs a `channels/` file, not an entry. An entry without
`on` (a bare `presence:` key, description only, or `on: []`) **fails the
deploy** (`channels.presence: "on" is required — list the events to relay
into the channel; a channel with nothing to relay needs no declaration`).
Unreleased preview builds accepted such entries as inert declarations.

**Names.** Channel keys: segments of letters, digits, `_`, `.`, `-` joined by
`/` (`orders`, `orders/east`), ≤ 128 chars; a leading `@user/<username>`
segment is also legal. Event names: letters, digits, `_`, `.`, `-`, ≤ 64 chars;
`error` and `connected` are reserved. Anything else **fails the deploy** with
`400 Invalid channels: block in informer.yaml: …`, every problem reported at once
(a missing `on`, above, is reported on its own first).
A wildcard key (`rooms/*`) passes the deploy but never receives relays: `npm run dev`
flags it at boot, the server drops every relayed frame (`relay_dropped`).

**Rules.**

- A channel listed here has no gate: every viewer of the App can subscribe.
  Add a `channels/` handler file (`config.roles` / `join`) to restrict one.
- A relay the server cannot deliver (frame over 64 KiB, App over its
  broadcast rate) is logged and dropped; the `emit()` still succeeds.
- Only the App's own `emit()` calls are relayed — the platform's agent
  `onFailure` event is not.
- Removing the block and redeploying removes the relay.
- A path-mode server accepts the block but records a non-fatal
  `channels_require_origin_mode` deploy warning; a Magic Report (`type:
  report`) deploy that carries it is refused with `apps_license_required`.

## `notifications:` (push opt-in; Informer 2026.2.0+, origin mode)

Declares that the app sends push notifications with `notify()`, so the
platform helps users opt in: Informer GO shows a bell in the app's title bar
that walks them through installing the app, and the installed app shows a
"Get notifications from {app}?" banner (Turn on / Not now) each time it opens
while notifications are off. See `server-routes.md` → "Using `notify()`" for
delivery, `subscribed`, the page API and service workers.

```yaml
notifications: true
```

Or keep the Informer GO install offer and drop the banner, when the app
offers its own button:

```yaml
notifications:
  prompt: false
```

| Value | Meaning |
|-------|---------|
| `true`, `{ prompt: true }` or `{}` | The app notifies; the installed app shows the banner (stored as `{ prompt: true }`) |
| `{ prompt: false }` | The app notifies; no banner |
| `false`, `null` or absent | Nothing declared |

**Rules.**

- Anything else, including an unknown key inside the object, **fails the
  deploy** with a 400 that names the accepted shapes. Stored in
  `app.defn.notifications`.
- The declaration drives only the banner and the Informer GO install offer.
  `window.__INFORMER__.notifications` is served on the installed app either
  way, so an app's own `enable()` button works without it.
- **Migrating:** an App that already calls `notify()` for Informer GO phones
  stops reaching anyone when an origin-mode server moves to 2026.2.0, unless
  it declares this key or offers its own `enable()` button — see
  `server-routes.md` → "Using `notify()`".
- On a path-mode server the key deploys but does nothing: `notify()` reaches
  Informer GO phones there, which need no opt-in.
- Servers below 2026.2.0 ignore the key.

## `meta:` (About this app, Help & support and its key; Informer 2026.2.0+, origin mode)

Fills in the App's **About this app** page (`/_app`), `__INFORMER__.links()` and the installed app's shortcuts. What those are and how an App links to them from its own header — see `docs-html.md` → "About this app, Help & support and Manage".

```yaml
meta:
  docs: https://example.com/guide     # http(s): the Guide tab links here when the docs live elsewhere
  support: mailto:help@example.com    # http(s) or mailto: Help & support beside the name on /_app (on a Marketplace install, in place of its Support tab)
  hotkey: mod+shift+h                 # one to three modifiers and a letter or digit; false / off / none turns it off
```

**Rules.**

- A value of the wrong shape is dropped at deploy, which still succeeds: a bad `docs` or `support` leaves `/_app`'s own tabs, a bad `hotkey` the default (Alt+Shift+I). Stored in `app.defn.meta`.
- On a path-mode server the key deploys but does nothing: `/_app` exists only on an App's own origin.
- Servers below 2026.2.0 ignore the key.

## `contributes:` (menu entries and search pages; Informer 2026.2.0+)

Proposes entries in Informer GO's own menus that open a page of the App: in
the user menu (above **Sign out**), and among the pages search finds (under
**Apps**, by the entry's label or the App's name). Each deploy proposes them;
**none shows to anyone until a superuser accepts it in Settings > Menus**,
where it can also be renamed, ordered among every App's entries, or declined.
A superuser's Marketplace install (not an update) offers the same once it finishes. Tell the person
deploying to ask their superuser, or no one will see the entries. (Actions on
Informer's items are proposed the same way, from a route's `config.action`:
`server-routes.md` → "Actions on Informer's Items".)

```yaml
contributes:
  version: 1
  user:
    - id: my-keys
      label: My SSH keys
      path: /keys
  pages:
    - id: tunnels
      label: Tunnels
      path: /tunnels?status=open
      roles: [admin]               # a role from roles:; an entry whose roles are all undefined shows to no one
```

- `version`: required, `1`. Anything else fails the deploy.
- `id`: required, letters, digits, `-` and `_`, at most 100, once per list.
  **Keep it across versions**: a deploy matches an entry by its `id`, so a new
  `label` keeps it accepted.
- `label`: required, 1 to 200 characters. Accepting the entry keeps the label
  it has then; a later version's label waits in Settings > Menus, unless the
  superuser set the entry to follow the label the App proposes ("Use the
  app's name" there).
- `path`: required, the App's page from its root, with any query (`/keys`,
  `/runs?status=open`), at most 2,000 characters. No host, `#`, `\`, space, or
  `.`/`..` segment (raw or `%2e`).
- `roles`: optional, this App's roles from `roles:`; the entry shows only to
  people holding one. An accepted entry shows to everyone who can open the
  App otherwise.
- **Redeploys:** a new `label` keeps the entry's state and the superuser's
  name for it; a new `path` or `roles` puts it back to waiting; a dropped
  entry is removed. A draft proposes nothing.
- **Deploy errors:** a malformed block, or a list other than `user` and
  `pages`, fails with `400`, naming the key (`informer.yaml
  contributes.user[0].id must be letters, digits, - and _, such as my-keys`).
  Undefined `roles` are named under `partialFailures`; an entry whose `roles`
  are all undefined shows to no one.
- **Accepting** (superuser), for these entries and for actions' alike:
  `GET /api/app-entries` lists them with each one's `proposal`.
  `PUT /api/app-entries/{id}` takes `{ "state": "accepted", "proposal": … }`
  (or `"declined"`, or a `label`), and `POST /api/app-entries/_accept` takes
  `{ "appId": …, "entries": [{ "id": …, "proposal": … }] }` (without
  `entries`, every entry of the App still waiting). Send the `proposal` you
  read: a named entry a deploy changed since, one no longer waiting, or one
  not the App's answers `409` and nothing is accepted, instead of accepting
  what nobody saw. Accepting with no `label` fixes the
  label to the proposed one at that moment if the entry has none yet; one
  already named (renamed while it waited, or sent back to waiting by a new
  `path` or `roles`) keeps its name. `"label": null` follows the proposed one.
- `GET /api/app-contributions` answers the accepted entries the caller sees
  (`{ user, pages }`).
- Servers below 2026.2.0 ignore the key, and open a deep link at
  `/view/<path>`, which a router based on `<base href>` doesn't match. There
  is no capability flag: declare `requires: { informer: '>=2026.2.0' }`, or
  on older servers link only to the App's root.

**Deep pages.** Informer GO opens an App at `/apps/{id}`, and the rest of the
address names the App's page: `/apps/admin:acme/keys/7?sort=age` opens
`/keys/7?sort=age`. GO's address then follows the App: Informer's runtime in
the frame reports each History API change, and GO writes it into its address
in place, so a reload, a copied link and Back land where the person was. Code
needs nothing for this beyond routing with the History API and taking the
router's base from `<base href>` (SKILL.md → "HTML5 Client-Side Routing"); in
path mode GO opens the page under `/api/apps/{id}/view/-/`, and Informer's
runtime moves the frame's address onto the `<base href>` (which names the App
by its natural id) before the App's code runs. A hash router's pages aren't
reported. While a panel is open beside the App (`?panel=`), GO's address waits;
when GO's address moves to another page of the App, the frame opens there. GO
keeps `panel`, `tab`, `prompt` and `at` for itself: a page whose query uses one
is named in `?at=` instead. The App's path and query show in GO's address, its
history and copied links, so keep secrets out of a page's query.

## `share:` (row and column security for the app's database; Informer 2026.2.0+)

Declares who may read which rows and columns of the app's own workspace
tables when its Datasource is shared: `variables` (slots an admin fills),
`rules` (row rules), `columns` (masked columns, each tested by a flag from
`roles:`) and `roles` (starter data roles). The grammar, the deploy
failures and the traps are in `data-security.md`.

```yaml
share:
  variables:
    region: Sales region code
  rules:
    - { table: orders, column: region, variable: region }
  columns:
    - { table: customers, column: email, flag: pii, mask: email }
```

A malformed entry fails the deploy. Below 2026.2.0 nothing in it is
enforced.

## `keys:` and `embedding:` (Informer 2026.2.0+)

Shapes and deploy rules only; `jwt`, the published key set, allowed sites and
the worked LTI example are in `app-standards.md`.

```yaml
keys:                          # signing keys the app signs with but never sees
  lti:
    description: Signs what the App sends to a learning platform
    algorithm: RS256           # or ES256 (P-256); RS256 (2048-bit RSA) when omitted

embedding:                     # other sites the installer names may show the app in a frame
  description: Your learning platform's address, such as https://moodle.school.edu
```

- **`keys:`** — deploy makes a key pair per name; the private half is stored
  encrypted and never enters a handler (`jwt.sign(name, claims)` signs with
  it), and the public halves are published at `/.well-known/jwks.json` on
  the App's own origin. A name is a lowercase letter, then lowercase letters,
  digits, `-` or `_`, at most 64 characters; a malformed block fails the deploy
  naming the key. Dropping a key stops publishing and using it, and declaring
  the name again brings the same key back, so **rotate by renaming**
  (`lti` → `lti-2026`) and keep both declared while verifiers pick up the new
  key. A draft's deploy can add a key but retires none, and refuses a changed
  `algorithm` with a `400`. Magic Reports may declare keys.
- **`embedding:`** — `true` asks with no hint, `false` or no key asks nothing,
  any other shape fails the deploy; `description` is at most 500 characters.
  The App names no sites: the installer does, under Manage › Allowed sites,
  and those sites join `frame-ancestors` on everything the App's own origin
  answers. Removing the key stops every saved site at the next deploy and
  keeps the list. A Magic Report declaring it fails to deploy. Detect with
  `platform?.capabilities?.embedding`.

## `integrations:` (app-sourced integrations)

A `dependencies:` slot with `target: integration` **binds to** an Integration
that already exists in Informer (someone created it out of band; you supply its
UUID as `defaultBinding`). The `integrations:` block **declares one the app
owns**: deploy creates a real Informer Integration and, in the same pass, an
already-bound dependency slot of the same name. No admin has to pre-build a
connection, and no Integration UUID appears in the manifest.

```yaml
integrations:
  wake:
    name: Wake ABC
    apiBaseUri: https://wakeabc.com/
```

That one entry gives handler code `context.wake.request(...)` with nothing else
to wire up. Prefer `integrations:` over a `dependencies: { target: integration }`
slot whenever the app knows the service it needs (which is almost always) —
it's the difference between "the installer must go create a Salesforce
integration first" and "it just works on deploy."

**Rules that hold regardless of auth type:**

- The implicit slot is **deploy-managed**: it never shows as "needs binding" in
  the install panel and can't be rebound by hand. Change the manifest and
  redeploy to change it. (Converting an existing bound `dependencies:` slot to
  an owned `integrations:` entry of the same name re-points it automatically.)
- **Secrets are never literals.** The secret-bearing fields (`apiKey`,
  `clientSecret`) accept ONLY a `$env.KEY` reference, and every referenced key
  must be declared in [`env:`](#env-environment-variables) or the deploy fails.
  The value lives encrypted per-tenant; the installer fills it on the
  Admin → Environment tab.
- Removing an entry from the manifest **deletes** the owned Integration on the
  next deploy (its OAuth connections cascade away with it). Deploy owns the
  definition; every declared field is rewritten each deploy, so a field you
  stop declaring reverts to its default.
- Owned Integrations still go through the same secure proxy as bound ones (one
  auditable gate, host-locked base URL). They also appear in the tenant's
  Integrations admin list, badged with the owning app.

### Fields

| Field | Required | Description |
|-------|----------|-------------|
| `apiBaseUri` | yes | Base URL requests resolve against. `http`/`https` only — or, for `oauth2`, a `$connection.<field>` reference (see OAuth below). **2026.2.0+**: for any other auth type, a `$env.KEY` reference (see [Addresses only the installer knows](#addresses-only-the-installer-knows-env-addresses)). |
| `altBaseUris` | no | Up to 8 extra base URLs absolute request URLs may target, for multi-host APIs (see [Multi-host APIs](#multi-host-apis-altbaseuris)). Server 2026.1.1+ honors values on the Integration record; manifest declaration and `*.` host wildcards require the I5-12803 build. **2026.2.0+**: an entry may be a `$env.KEY` reference. |
| `name` | no | Display name (default: the entry key). Also drives the auto-matched service icon. |
| `description` | no | Author-facing copy for the install panel. |
| `authType` | no | `none` (default), `apiKey`, `basic`, `bearer`, `oauth2`, or (**2026.2.0+**) `clientCredentials` (see [Client credentials](#client-credentials-and-signing-in-with-an-app-key-clientassertion)). |
| `apiKey` | `apiKey`/`bearer` | `$env.KEY` reference to the key. |
| `apiKeyName` / `apiKeyLocation` | no | Key header/param name; `header` (default) or `query`. |
| `clientId` | `basic`/`oauth2` | Client id. May itself be a `$env.KEY` reference. |
| `clientSecret` | `basic` (opt. `oauth2`) | `$env.KEY` reference to the secret. A `clientCredentials` client declares exactly one of this and `clientAssertion`. |
| `clientAssertion` | no | **2026.2.0+**, `clientCredentials` only, in place of `clientSecret`: the name of one of the App's [`keys:`](#keys-and-embedding-informer-202620), or `{ key, audience }`, that signs each token request. |
| `authUri` / `tokenUri` / `scope` / `revocationUri` / `basicTokenAuth` | `oauth2` | Provider endpoints and scopes. `clientCredentials` requires `tokenUri` (**2026.2.0+**, may be a `$env.KEY` reference) and accepts `scope` and `basicTokenAuth`, not `authUri` or `revocationUri`. |
| `mode` | no | `per-user` (default) or `shared`. `oauth2` only. |
| `icon` | no | Absolute path/URL → used as-is; a library path (e.g. `icons/wake.svg`) → the file is copied onto the Integration; omitted → auto-matched to a well-known service by `name`. |
| `optional` | no | `true` if the app runs without it. Keeps the slot out of the install panel's "needs binding" count; runtime still throws the typed errors so you can feature-flag. |

### Auth types

```yaml
integrations:
  # Unauthed public host — still host-locked, still a single audited gate.
  wake:
    apiBaseUri: https://wakeabc.com/

  # API key from an $env secret (bearer/basic are the same shape).
  stripe:
    authType: apiKey
    apiBaseUri: https://api.stripe.com/v1
    apiKey: $env.STRIPE_KEY
    apiKeyName: Authorization        # optional; defaults to X-API-Key
    apiKeyLocation: header           # optional; header (default) | query

env:
  STRIPE_KEY:
    description: Stripe secret key
```

Per-authType requirements (deploy rejects violations with a slot-named 400):
`apiKey`/`bearer` need `apiKey`; `basic` needs `clientId` + `clientSecret`;
`none` must declare neither.

### OAuth 2.0

```yaml
integrations:
  sf:
    name: Salesforce
    authType: oauth2
    apiBaseUri: $connection.instance_url   # from the token response
    clientId: $env.SF_CONSUMER_KEY
    clientSecret: $env.SF_CONSUMER_SECRET
    authUri: https://login.salesforce.com/services/oauth2/authorize
    tokenUri: https://login.salesforce.com/services/oauth2/token
    scope: api refresh_token

env:
  SF_CONSUMER_KEY:
    description: Salesforce Connected App consumer key
  SF_CONSUMER_SECRET:
    description: Salesforce Connected App consumer secret
```

- **`$connection.<field>` base URLs.** Some providers return the account's own
  host in the token response (Salesforce returns `instance_url`). Setting
  `apiBaseUri: $connection.instance_url` makes each connection self-configure to
  whichever org its user authenticated against — installers never type an org
  URL. Valid only with `authType: oauth2`.
- **`mode`.** `per-user` (default): every viewer connects their own account and
  sees only what their provider permissions allow; the runtime slot dispatches
  as the viewer. `shared`: one connection, established once by the app owner,
  that every viewer rides; the slot dispatches as the owner.
- **Consent happens in-app.** Users connect from the app's Connections surface;
  you do not build the OAuth handshake. A handler that calls an unconnected
  oauth2 slot gets a typed `integration_not_connected` error to branch on.
- **Client-secret custody.** For a single institution, register your own
  provider app and hold its secret via `$env` (as above); the callback URL to
  register with the provider is your License Manager's `/integration/callback`.
  A `clientId` is required; `clientSecret` may be omitted when the id is an
  alias the License Manager holds the secret for (the marketplace path). Either
  way a plaintext secret can never sit in the manifest.

### Multi-host APIs (`altBaseUris`)

The request proxy pins every absolute URL to the integration's configured
bases — an SSRF guard that also stops a caller from steering the credential at
sibling paths. Some providers legitimately span hosts: Slack serves its API
from `slack.com/api` but file downloads from `files.slack.com`; Zoom serves
its API from `api.zoom.us` but cloud-recording/transcript downloads from
per-account hosts (`{account}.zoom.us`, `us0Xweb.zoom.us`). `altBaseUris`
declares those extra bases:

```yaml
integrations:
  zoom:
    authType: oauth2
    apiBaseUri: https://api.zoom.us/v2
    altBaseUris:
      - https://*.zoom.us        # `*.` host wildcard: apex + any subdomain
    clientId: $env.ZOOM_CLIENT_ID
    authUri: https://zoom.us/oauth/authorize
    tokenUri: https://zoom.us/oauth/token
```

Handler code then passes the provider's absolute download URL straight through
the same credentialed proxy:

```javascript
const rec = await context.zoom.request({
    method: 'GET',
    url: `/meetings/${zoomMeetingId}/recordings`,
    params: { include_fields: 'download_access_token' },
});
const vtt = (rec.recording_files || []).find(f => f.file_type === 'TRANSCRIPT');
const body = await context.zoom.request({
    method: 'GET',
    url: `${vtt.download_url}?access_token=${rec.download_access_token}`,  // absolute, alt host
});
```

Matching rules (each entry is a full base, not just a host):

- An **exact** entry admits only that origin (scheme + host + port), confined
  to the entry's path at a segment boundary — same semantics as `apiBaseUri`.
- A **leading `*.`** makes the host a wildcard: the apex and any subdomain
  match, at a dot boundary only (`evilzoom.us` and `zoom.us.evil.com` do not).
  Scheme and port still pin exactly; path confinement still applies. Only a
  leading `*.` is wildcard syntax — a mid-host asterisk is a literal that
  matches nothing.
- The list is owner-controlled config; a caller can never widen it.

**Version notes:**

- Server **2026.1.1+** honors exact-host `altBaseUris` set on the Integration
  record, but the deploy manifest doesn't accept the key yet. Interim: set it
  directly — `PUT /api/integrations/{id}` with
  `{ "altBaseUris": ["https://myaccount.zoom.us"] }`. Deploys don't manage the
  field on those builds, so the value survives redeploys; it is not one of the
  connection-invalidating columns, so existing OAuth connections survive too.
- Builds with **I5-12803** accept `altBaseUris` in the manifest (deploy-owned:
  dropping it revokes the extra hosts) and add the `*.` wildcard matching.
  Declaring it in the manifest on an older server fails deploy with an
  unknown-key error — comment it out until the server is upgraded.

### Client credentials and signing in with an App key (`clientAssertion`)

**2026.2.0+.** `authType: clientCredentials` is for machine-to-machine APIs:
no one signs in, and the app trades its client for an access token at
`tokenUri`. The connection is the tenant's (always `shared`). Informer
requests a token when the first call needs one and keeps it until a minute
before it expires; a `401` from the API gets a new token and one retry.

Some token endpoints take a signed assertion instead of a secret (LTI grade
and roster services, Okta `private_key_jwt`: providers that read a JWKS
address and the header's `kid`; not Microsoft Entra certificate credentials,
which need a certificate thumbprint in the header). Declare `clientAssertion` with one of the App's
[`keys:`](#keys-and-embedding-informer-202620) and no secret is ever shared:

```yaml
keys:
  lti: {}

env:
  CANVAS_CLIENT_ID:
    description: The developer key's client id

integrations:
  canvas:
    authType: clientCredentials
    apiBaseUri: https://school.instructure.com
    tokenUri: https://sso.canvaslms.com/login/oauth2/token
    clientId: $env.CANVAS_CLIENT_ID
    clientAssertion: lti                 # or clientSecret: $env.KEY, exactly one of the two
    scope: https://purl.imsglobal.org/spec/lti-ags/scope/score
```

- Each token request sends `client_id`, `client_assertion_type`
  (`urn:ietf:params:oauth:client-assertion-type:jwt-bearer`) and a fresh
  RFC 7523 `client_assertion`: a JWT the App signs, `iss` and `sub` the client
  id, `aud` the token URI, a new `jti`, five minutes to live. Register the
  App's `/.well-known/jwks.json` with the provider.
- A provider that wants another `aud`: `clientAssertion: { key: lti, audience: https://api.brightspace.com/auth/token }`
  (`audience` may be a `$env.KEY` reference).
- **Deploy checks it**: the key must be declared under `keys:`, the auth type
  must be `clientCredentials`, exactly one of `clientSecret` and
  `clientAssertion`, and no `basicTokenAuth` (the assertion travels in the
  form body).
- **Only the App's deploy owns it.** The Integration's addresses and
  `clientAssertion` change through the manifest and a deploy (or the App's
  Secrets, for a `$env` address); a hand edit of either is a `400`, so the
  App's key never signs for an address someone else chose.

| Failure | Answer |
|---|---|
| The token endpoint refuses the client | `422`, `errorCode: 'integration_token_refused'`, message carries the provider's reason |
| The token endpoint is unreachable, fails, or asks to retry later | `502`, `errorCode: 'integration_token_unavailable'` |
| The App can't sign (its `keys:` lacks the key, or the owning App is gone) | `422`, `errorCode: 'integration_assertion_unavailable'`; no token request sent |
| The server can't read the key right now | `503`, `errorCode: 'jwt_key_unreadable'` — retry |
| `tokenUri` isn't an `http`/`https` address (often a `$env` value without its scheme) | `422`, `errorCode: 'integration_token_uri_invalid'`; no token request sent |

In a handler, `context.<slot>.request(...)` throws with that status
(`err.output.statusCode`) and the message, but **not** the `errorCode`: a
call through the slot rebuilds the error from an allowlist that leaves it out,
so a third party can't spoof one. Three of these share `422`, so branch on
the status and show the message. Below 2026.2.0 neither `clientCredentials` nor
`clientAssertion` exists.

### Addresses only the installer knows (`$env` addresses)

**2026.2.0+.** When every customer's server is somewhere else (a school's own
LMS, a self-hosted system), an App-owned Integration takes its addresses from
the App's Secrets: `apiBaseUri`, `altBaseUris` entries, a `clientCredentials`
`tokenUri` and `clientAssertion.audience` each accept a `$env.KEY` reference,
with the key declared under [`env:`](#env-environment-variables).

```yaml
keys:
  lti: {}

env:
  LMS_API_URL:
    description: Your learning platform's address, such as https://moodle.school.edu
  LMS_TOKEN_URL:
    description: Its token endpoint
  LMS_CLIENT_ID:
    description: The client id your platform gave this App

integrations:
  lms:
    authType: clientCredentials
    apiBaseUri: $env.LMS_API_URL
    tokenUri: $env.LMS_TOKEN_URL
    clientId: $env.LMS_CLIENT_ID
    clientAssertion: lti
```

Requests go only to the addresses the installer set. Until a key has a value,
a call answers `422`, `errorCode: 'integration_env_unset'`, naming the key.
`authType: oauth2` takes no `$env` address (its consent flow reads its
addresses as written; deploy refuses it) — use `$connection.<field>` there.
Setting these values takes `app:manage` (see [`env:`](#env-environment-variables)).

### When to use which

- **`integrations:`** — the app owns the connection. Default for anything the
  app itself needs to reach.
- **`dependencies: { target: integration }`** — bind to a specific existing
  Integration the installer picks (or you pre-bind by UUID). Use when the app
  should reuse a connection the tenant already manages centrally.

## Basic Data Access Example

```yaml
# informer.yaml
# defaultBinding values are UUIDs from each resource's *-list endpoint
# (GET /api/datasets-list, /api/queries-list, /api/datasources-list,
# /api/integrations-list). configIds like `admin:sales-data` are
# rejected at deploy.
dependencies:
  sales:
    target: dataset
    defaultBinding: 7d5a9b1e-0c83-4bde-9e2a-3a4b5c6d7e8f
  customers:
    target: dataset
    defaultBinding: 1f2e3d4c-5b6a-7980-1234-56789abcdef0
  monthly_summary:
    target: query
    defaultBinding: 9a8b7c6d-5e4f-3a2b-1c0d-fedcba987654
  salesforce:
    target: integration                  # no defaultBinding — installer picks
```

## With Row-Level Security

Restrict data based on the viewing user's profile. Filters live under each slot's `options`. They narrow a Dataset the app reads; to decide who sees which rows and columns of the app's OWN tables, declare `share:` instead (`data-security.md`, **2026.2.0+**):

```yaml
# informer.yaml
requires:
  informer: '>=2026.1.5'                 # the list below and fail-closed matching need it
dependencies:
  orders:
    target: dataset
    defaultBinding: 1f2e3d4c-5b6a-7980-1234-56789abcdef0
    options:
      filter:
        region: $user.custom.region      # Users only see their region's data
  sales:
    target: dataset
    defaultBinding: 7d5a9b1e-0c83-4bde-9e2a-3a4b5c6d7e8f
    options:
      filter:
        sales_rep: $user.username        # Users only see their own records
        status: [open, pending]          # Either value matches; 2026.1.4 reads it as the one term "open,pending"
```

Each key is a dataset field and a row must match every key. How a key's value matches (**2026.1.5+**):

- **One value** → rows where the field equals it (`term`).
- **A multi-value user field** (stored as an array, e.g. `["Nursing","Pharmacy"]`) → rows equal to any element (`terms`). Text around the variable joins each element: `org-$user.custom.school` → `org-Nursing` or `org-Pharmacy`.
- **A YAML list** is the any-of syntax. Variable entries add every value they hold: `school: [Shared, $user.custom.school]`. An entry that resolves to nothing adds nothing. Don't write an ES `terms:` block as the value; a mapping is not a filter value.
- **An empty user field** (no value, `[]`, or `[null]` from a directory sync) falls back to the field's admin Default Value.
- **Where the values come from:** the organization's identity provider at sign-in, its directory sync, or SCIM, mapped to user fields by an identity admin. Only Informer users carry them; see `accounts-and-login.md`.
- **Fails closed.** A key left with nothing to match on (its variable is unset with no default, a missing variable embedded in text like `org-$user.custom.dept`, a variable with no signed-in viewer to read it from, an empty `''`/`[]` value, or only entries that are not text, a number or `true`/`false`, such as a mapping, which are ignored) injects `{ match_none: {} }`: the viewer gets zero rows from the slot, never everything the slot's `runAs` identity can read. A slot `filter:` that isn't a field map (including a bare `filter:` with nothing under it, which is YAML null) fails the deploy; in a legacy `access.datasets` entry it injects a single `match_none`. An explicit `filter: {}` has no keys and restricts nothing. `$env.*` is not resolved in dataset filters, so it always matches no rows. Make sure every user who opens the app has a value, or give the field a Default Value.

Where the filter holds: before 2026.2.0 a slot filter's clauses go into the `query` of that slot's `search()` only. A read of the same Dataset through `fetch()` or an `access.apis` route skips them, and a body part that reads outside the query (`global` aggregations, `suggest`, `knn`) answers from the whole index, so don't forward a viewer-built ES body to a filtered slot. **2026.2.0+** (I5-13289) applies the filter to every search the App runs (`search()`, `fields()`, `fetch()`, `access.apis`, snapshots), bounds a top-level `global` aggregation to the allowed rows, and answers `400` to a search part that would read past it (`suggest`, `knn`, `significant_terms`, `terms` with `min_doc_count` below 1, `explain`, `profile`, `runtime_mappings` that define a field). Through `fetch()` or `access.apis`, a filtered Dataset then answers only the routes that search it, each with the filter applied: `GET`/`POST .../_search`, `GET .../data`, `POST .../group`, `POST .../group-rows`, `POST .../_search-aggregates`, `GET`/`POST .../export/{exporter}`, and `GET .../fields` (whose `sample=true` values come from the allowed rows). Any other route of it answers `403`, the Dataset itself (its record count) included. A route that lists Datasets, such as `GET /api/datasets`, is outside the check: if the allowlist includes it, it still answers a filtered Dataset's total record count. When several filters name one Dataset (two slots bound to it, or a slot and an `access.datasets` entry), each slot's `search()` applies its own filter, while `fetch()` and `access.apis` apply all of them and read only rows every filter allows.

Older releases (2026.1.4 and earlier) ignore the Default Value. They drop a key only when its whole value expands to `''` (a bare unset variable, `''`, `[]`, `$env.*`), so that key restricts nothing; text around an unresolved variable stays as a literal term (`org-$user.custom.dept` → `org-`, which matches rows whose value is `org-`). They turn arrays and YAML lists into one comma-joined term (`"Nursing,Pharmacy"`, `"open,pending"`) that matches nothing, and they treat a `filter:` left null in `access.datasets` as no filter.

There is no capability flag. `requires: { informer: '>=2026.1.5' }` refuses the install on 2026.1.4, so floor the app with it if it relies on any rule above. It is no gate below that: releases before 2026.1.4 ignore `requires:` (see `requires:` above), so on 2026.1.0–2026.1.3 the app installs, and a viewer whose `$user.*` key expands to `''` sees every row the slot's `runAs` identity can read. If the app may land there, don't let a bare `$user.*` key be the only restriction:

- **A `$user.username` key:** read the Dataset only through a server route that adds the term itself from `request.user.username`, and keep the Dataset out of what the page can reach directly.
- **A custom user field:** a handler cannot read it (`request.user` carries only `username`, `displayName`, `email` and `timezone`), so every user who opens the app must have a value. Say so in the app's install notes.

## Integration with Credentials

Pass user-specific credentials to external APIs via the slot's `options`:

```yaml
# informer.yaml
dependencies:
  partner_api:
    target: integration
    defaultBinding: 5a6b7c8d-9e0f-1234-5678-9abcdef01234
    options:
      headers:
        Authorization: Bearer $user.custom.partnerToken
      params:
        client_id: $tenant.id
```

## Available Variables

| Variable | Description |
|----------|-------------|
| `$user.username` | Login name |
| `$user.email` | Email address |
| `$user.displayName` | Full name |
| `$user.custom.xxx` | Custom user field, or (**2026.1.5+**) its Default Value when the user has none |
| `$tenant.id` | Tenant ID |
| `$tenant.name` | Tenant display name |
| `$app.id` | App UUID |
| `$app.name` | App display name |
| `$app.naturalId` | App natural id (`owner:slug`) |
| `$app.owner` | App owner (principal id) |

Any other `$tenant.*` / `$app.*` path, or a `$user.<name>` that is neither built in nor a defined user field (bare `$user.<field>` is the same as `$user.custom.<field>`), doesn't resolve: it becomes `''` in a header or param and (**2026.1.5+**) matches no rows in a dataset filter; older releases drop the key when that variable is its whole value. `$report.*` is not a variable namespace at all and stays literal text; use `$app.*`.

## Resource Types

The typed-slot targets and what API surface each one's bound resource exposes (`target: pack` has `target: app`'s surface — see the **marketplace-publishing** skill):

| `target` | API surface | Slot methods |
|----------|-------------|--------------|
| `dataset` | `_search`, `fields` | `context.<slot>.search(esQuery)` / `.fields()` |
| `query` | `_execute` | `context.<slot>.execute(params)` |
| `datasource` | `_query` | `context.<slot>.query({ language, payload, params?, inputs?, limit? })` — see "Datasource slot queries" below |
| `integration` | `request` | `context.<slot>.request({ method, url, params, data })` (axios-shaped: `url` not `path`, `data` is the body) |
| `app` | `request` (the target's `server/` routes) | `context.<slot>.request({ method, url, params, data })` (request-only — no SQL surface; see "`target: app` (app-to-app dependencies)" above) |
| `interface` | **2026.2.0+** the tenant's default App for the interface: its operations and `api: 'public'` routes only | `context.<slot>.<operation>(args)`, `.request(opts)` (public routes only, else `403 interface_route_not_public`), `.url(path)`, `.major()`; with `all: true`, `.list()` / `.get(id)`; with `plugins: true`, `.list()` / `.get(id)` over the Apps added, each handle with `views` — see `app-interfaces.md` |

> **`libraries` is not a typed slot.** Library access lives only in the legacy `access.libraries:` whitelist block (`contents/*`) — there is no `target: library` slot model. Use `access.libraries:` if your app needs to read files from another library; everything else goes under `dependencies:`.

For raw API paths that don't fit the slot model (custom endpoints, `GET /api/chat-models`), use `access.apis:`. The AI model routes are granted automatically and need an entry only to run as the owner (`{ method: POST, url: /api/models/*/_object, runAs: owner }`, for sessions with no Informer user — `copilot.md`):

```yaml
# informer.yaml
access:
  apis:
    - POST /api/custom/endpoint
```

Matching rules:

- Patterns match the **path only** — a query string never affects matching.
  `GET /api/tasks` allows `tasks?appId=…`; you never need a `*` just to
  admit query params.
- `*` matches one path segment, `**` matches across segments
  (`GET /api/apps/*/contents/**`).
- A rejected call surfaces as a **403 naming the path** — if you see one,
  the fix is an `access.apis` entry, not a permissions change.

### Datasource slot queries

`query()` posts its argument as the body of `POST /api/datasources/<uuid>/_query` and returns the rows as a plain array of objects keyed by column name — no `records` / `meta` wrapper, no saved formatting.

```javascript
const rows = await context.postgres_main.query({
    language: 'sql',
    payload: 'SELECT id, total FROM orders WHERE status = $status AND region IN ($regions) ORDER BY id',
    params: { status: request.query.status, regions: ['East', 'West'] },
    inputs: { multiInput: { inputs: [
        { name: 'status', component: { mdInputBox: {} } },
        { name: 'regions', component: { mdInputBox: {} } }
    ] } },
    limit: 500
});
```

- **`language`** follows the datasource family: `'sql'` for relational stores (Postgres, MSSQL, MySQL, DB2, Oracle / JDBC, App and workspace datasources), `'u2'` for UniData / UniVerse, `'informer'` for jBASE and for Informer-native query syntax, `'web'` for URL-driven datasources. Match it to the datasource the slot binds. The datasource's `type` in `/api/datasources-list` names the family.
- **`$name` binds from `params`**, escaped by the driver. Never interpolate request input into `payload`.
  - **2026.1.3+** (I5-13058): each `$name` declared under `inputs` binds, typed by its component — `{ mdInputBox: {} }` for text, `{ mdInputBox: { type: 'number' } }` for a number. Once `inputs` are declared, only declared names bind.
  - **2026.1.4+** (I5-13071): `params` alone binds too, each type guessed from the value (number, boolean, else text). Declare `inputs` anyway for a date or timestamp, a default or a required check, which a guess can't express — or cast in SQL (`$day::date`).
  - **Below 2026.1.3**, binding through a slot isn't supported: keep request input out of one-off SQL. Put the statement in a saved query, bind it with `target: query`, and pass its inputs to `execute()`.
- Write `$name` even inside a template literal, never `${name}` — that's JavaScript interpolation and pastes the raw value into the SQL.
- `:name` and `$1` are not parameters; they stay in the SQL as written (and fail there).
- Never put `$name` inside a quoted string or a comment: it's replaced there too, and the value can break out. Put wildcards in the value — `title LIKE $q` with ``params: { q: `%${term}%` }``.
- `null`, `''` and `[]` bind `NULL`, so compare with `IS NULL`. An array binds one value per item, so match a list with `IN ($ids)`.
- On Postgres, MSSQL, MySQL, DB2, App and workspace datasources, write a literal `?` (the jsonb `?` operator, `'why?'`) as `\?` — `\\?` in a JavaScript string; a bare `?` counts as a placeholder once anything binds. On Oracle and generic JDBC, `\?` is not an escape.
- `limit` caps the rows; leave it out for all of them. A non-SQL `language` passes `params` through to its driver.
