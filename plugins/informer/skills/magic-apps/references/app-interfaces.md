# App Interfaces — public events, `implements:`, `target: interface`, handoffs

> **Load this reference when:** one App should react to another App's events ("when a ticket closes in Kanban, do X", `public: true` on an event, `on: <slot>.<event>`); an App should work with *whichever* App the tenant uses for a job instead of one named App ("file a ticket in their help desk, whatever it is"); implementing a shared interface such as `tickets@1` (`implements:` in informer.yaml, `config.implements` on a route, mapping links to pages); depending on one (`target: interface`, `interface: [tickets@2, tickets@1]`, `all: true`, `major()`, the `unset` / `gap` / `none` / `several` states, `interface_route_not_public`, `interface_operation_unsupported`); sending the person to the tenant's App pre-filled (`__INFORMER__.handoff()`, `returnTo`, `handoffReturn()`); other Apps on an App's pages chosen by its managers (`plugins: true`, Manage › Plugins, `__INFORMER__.plugins()`, `mountView()`, `view_consent_required`) and implementing a view (`views:` under `implements:`, `__INFORMER__.view`); starting a route from an event (`automations:` with `on`); Settings > Default apps and the `/api/app-defaults` and `/api/app-interfaces` routes; typed interface slots in dev.
>
> **Not in this file:** `target: app` / `target: pack` slots and fetching a target's `openapi.json` — see `app-api.md` and the **marketplace-publishing** skill. Agents themselves (`agents:`, `tools/`, `emit()`) — see `agents.md`. The handler bag (`query`, `emit`, `request`) — see `server-routes.md`. The `channels:` relay block — see `channels.md`. Embedding use cases' `on` — see `embeddings.md`. Publishing a pack that implements an interface, and publishing an interface of your own — see the **marketplace-publishing** skill.
>
> **Availability:** Informer **2026.2.0+** (I5-13119 public events, I5-13121 `implements:`, I5-13122 `target: interface` and Default apps, I5-13123 operations, I5-13124 handoffs, I5-13684 / I5-13686 / I5-13687 plugins and views; views also need Apps on their own origins). Detect it with `platform?.capabilities?.interfaceDependencies` (`true` on 2026.2.0+, `false` under `npm run dev`, absent below), state the floor with `requires: { informer: '>=2026.2.0' }`, and tooling can probe `GET /api/app-interfaces`, which older servers don't serve. Interface definitions come from the License Manager's catalog, so an installation that has never reached it (a new or unactivated one) has no catalog: deploy warns once and checks nothing, handoffs answer `503 interface_catalog_unavailable`, and Default apps says the catalog hasn't loaded. Typed interface slots and the dev `handoff()` stubs need `@entrinsik/vite-plugin-informer` **2.15.0+**; the dev server does not call interface slots at all (see Local development). Below 2026.2.0, see the last section.

## The model in one breath

An **app interface** is a published, versioned contract (`tickets@1`, a partner's `acme/expense@1`) of four things: **operations** (API calls with typed arguments and answers), **links** (pages a person comes to do something on, pre-filled), **views** (pages another App frames inside its own, **2026.2.0+**, see Plugins and views) and **events**. Informer copies the catalog of published interfaces from the License Manager. An App **implements** an interface by mapping each operation to one of its `server/` routes, each link to one of its pages, and each event to one of its public events. Another App **depends on** the interface with a `target: interface` slot, and reaches whichever App a **superuser made the tenant's default** for it in Settings > Default apps. Informer never picks a default: even a lone implementer answers nothing until someone chooses it, so installing a second help desk never changes what a slot reaches.

Public events stand on their own: any App can mark an event `public: true`, and any App whose `target: app`, `target: pack` or `target: interface` slot reaches it can listen as `<slot>.<event>`.

| You want | Declare | Section |
|---|---|---|
| Other Apps to react to your App's events | `events: <name>: { public: true }` | [Public events](#public-events) |
| To react to an App you depend on | `on: <slot>.<event>` (agent, automation, embedding, channel relay) | [Public events](#public-events) |
| Plain code (not a model) to run on an event | `automations: <name>: { on, route }` | [Automations that events start](#automations-that-events-start) |
| To be the tenant's App for an interface | `implements:` + `config.implements` on routes | [Implementing an interface](#implementing-an-interface) |
| To call whichever App the tenant uses | `target: interface` slot | [Depending on an interface](#depending-on-an-interface) |
| To work with every implementer at once | `target: interface` + `all: true` | [Reaching every implementer](#reaching-every-implementer-all-true) |
| To send the person to that App, pre-filled | `__INFORMER__.handoff({ link, params })` | [Handoffs](#handoffs) |
| Other Apps on your pages, chosen by your App's managers | `target: interface` + `plugins: true`, `__INFORMER__.mountView()` | [Plugins and views](#plugins-and-views) |
| Your page inside another App's (a panel, a tab) | `implements: { <ref>: { views: { <view>: <path> } } }`, `__INFORMER__.view` | [Implementing a view](#implementing-a-view) |

## Worked example: a help desk and a project planner

**Read the real definition first.** Interface definitions are published, not tenant data: any signed-in user can read them with `GET /api/app-interfaces` (`curl -H "Authorization: Bearer $TOKEN" "$INFORMER_URL/api/app-interfaces"`). Code against what it answers, never against the shapes below, which are illustrative.

`GET /api/app-interfaces` answers `{ available, interfaces: [...] }`, one entry per published major. `available: false`, with an empty list, means the catalog hasn't loaded: check it before reading the list. One entry (entries also carry `publishedAt`):

```json
{
  "id": "tickets", "major": 1, "ref": "tickets@1",
  "name": { "en": "Tickets" },
  "defaultApp": true,
  "links": {
    "create": { "params": { "subject": { "type": "string", "maxLength": 200 } } },
    "view":   { "params": { "key": { "type": "string", "required": true } } }
  },
  "api": {
    "search": { "method": "GET",  "query":  { "type": "object", "properties": { "text": { "type": "string" }, "status": { "type": "string" } } } },
    "get":    { "method": "GET",  "params": { "type": "object", "properties": { "key": { "type": "string" } }, "required": ["key"] } },
    "create": { "method": "POST", "body":   { "type": "object", "properties": { "subject": { "type": "string" } } } }
  },
  "events": { "created": { "payload": { "type": "object", "properties": { "key": { "type": "string" } } } } },
  "$defs": null
}
```

`api` types each operation as JSON Schema: `params`, `query` and `body` for what it takes, `response` for what it answers. `links` carries each link's parameters and, when it hands values back, `returns`. `events` carries each event's `payload`. `$defs` holds shapes the rest names with `$ref` (`#/$defs/Ticket`). Any of the four is `null` when the major doesn't define it. `defaultApp: false` marks an interface a tenant has many implementers of (such as `course`): it takes no default and is reached with `all: true`.

### The implementer: Help Desk

```yaml
# Help Desk's informer.yaml
implements:
  tickets@1:
    links:
      create: /tickets/new        # the page that files a ticket
      view: /tickets/:key         # :key takes the link's `key` parameter
    events:
      created: ticket_created     # only needed when your public event has another name

events:
  ticket_created:
    description: A ticket was filed
    public: true
```

```javascript
// server/tickets/search.js — tickets.search
export const config = { implements: 'tickets.search' };
export const schema = {
    query: { type: 'object', properties: { text: { type: 'string' }, status: { type: 'string' } } }
};

export async function GET({ request, query }) {
    return await query(
        `SELECT key, subject, status FROM tickets
         WHERE ($1::text IS NULL OR subject ILIKE '%' || $1 || '%')
           AND ($2::text IS NULL OR status = $2)
         ORDER BY created_at DESC LIMIT 50`,
        [request.query.text ?? null, request.query.status ?? null]
    );
}
```

```javascript
// server/tickets/[key].js — tickets.get (the [key] file name is the operation's path parameter)
export const config = { implements: 'tickets.get' };

export async function GET({ request, query }) {
    const [ticket] = await query('SELECT key, subject, status FROM tickets WHERE key = $1', [request.params.key]);
    return ticket ?? { status: 404, body: { error: 'No such ticket' } };
}
```

```javascript
// server/tickets/index.js — tickets.create
export const config = { implements: 'tickets.create' };

export async function POST({ request, query, emit }) {
    const [ticket] = await query(
        'INSERT INTO tickets (subject) VALUES ($1) RETURNING key, subject, status',
        [request.body.subject]
    );
    await emit('ticket_created', { key: ticket.key });   // identifiers, not content
    return { status: 201, body: ticket };
}
```

The page at `/tickets/new` opens with `?subject=…&interface=tickets@1&from=…` (plus `returnTo` when the link declares `returns`), fills in the form, and saves only when the person says so (see [Landing a handoff](#landing-a-handoff)).

### The dependent: Project Planner

```yaml
# Project Planner's informer.yaml
requires:
  informer: '>=2026.2.0'

dependencies:
  tickets:
    target: interface
    interface: tickets@1              # or [tickets@2, tickets@1], most preferred first
    description: Where planned work is filed

automations:
  ticket-filed:
    on: tickets.created               # <slot>.<event>, by the interface's event name
    route: /_server/tickets/heard
```

```javascript
// server/work.js — search whichever help desk the tenant chose
export async function GET({ context, request }) {
    try {
        return { ready: true, tickets: await context.tickets.search({ text: request.query.q, status: 'open' }) };
    } catch (err) {
        const data = err.output?.payload?.data;
        if (data?.errorCode === 'dependency_unbound') {
            return { ready: false, state: data.state };   // unset | gap | none | several
        }
        throw err;
    }
}
```

```javascript
// server/tickets/heard.js — called with the event as the body
export async function POST({ context, request, query }) {
    const { payload } = request.body;                     // a hint: read the facts through the slot
    const ticket = await context.tickets.get({ key: payload.key });
    await query('INSERT INTO linked_tickets (key, subject) VALUES ($1, $2) ON CONFLICT (key) DO NOTHING',
        [ticket.key, ticket.subject]);                    // safe to run twice
    return { ok: true };
}
```

```javascript
// src/FileTicket.jsx — hand the person to the help desk, pre-filled
async function fileTicket(subject) {
    try {
        await window.__INFORMER__.handoff({ link: 'tickets.create', params: { subject } });
    } catch (err) {
        // only inside Informer GO; standalone, the page navigates and a refusal shows on Informer's page
        if (err.data?.errorCode === 'handoff_unresolved') showNotice('No ticketing App is set up yet.');
        else throw err;
    }
}
```

Nothing in Project Planner names Help Desk. Swap help desks in Settings > Default apps and it follows.

## Public events

By default an event never leaves its App. `public: true` also delivers it to the Apps that depend on this one and listen for it:

```yaml
# Kanban's informer.yaml
events:
  status_changed:
    description: A ticket moved to another status
    public: true
```

```yaml
# The dashboard's informer.yaml
dependencies:
  kanban:
    target: pack
    pack: kanban
    requires: ">=2.0.0"

agents:
  follow-up:
    instructions: When a ticket closes, tell the customer who reported it.
    on: kanban.status_changed
```

The listener names its **own slot**, never the publisher, so it keeps working when the slot reaches a different App. Any listener works: an agent's `on`, an [automation's `on`](#automations-that-events-start), an embedding's `on`, or a `channels:` relay.

- **Who receives it:** each App in the tenant that has a `target: app`, `target: pack` or `target: interface` slot reaching the publisher (for a pack or interface slot, the App a call through it would reach), a listener for `<slot>.<event>`, and an owner who can read the publisher. Two slots reaching the publisher get one copy each, under each slot name listened for. Drafts receive none.
- **Through an interface slot:** only the interface's events, by the interface's names (`tickets.created`), even when the implementer emits one under its own name. That filter needs the catalog's definition of the agreed major: until the server has one, every public event the implementer emits is delivered under its own name. Through an `all: true` slot: every App it reaches that the listener's owner can read, all under one `<slot>.<event>` name; the delivered event's `sourceAppId` says which App sent it.
- **Names:** letters, digits, `_` and `-`, no dot, at most 64 characters. Slot names can contain dots, so the last dot separates slot from event. An automation, channel or embedding listener's full `<slot>.<event>` must also fit in 64, and an automation's or channel's that doesn't fails the deploy; an agent's `on` isn't checked.
- **One bad declaration voids the block.** A public name that breaks the rule, a `public` that isn't `true`/`false`, or shorthand such as `status_changed: public` fails the whole `events:` block: the App deploys with a warning, and **none** of its events is public, or subscribable as an outbound webhook, until it is fixed. Read the deploy's warnings after touching `events:`.
- **Payloads arrive exactly as emitted.** Emit identifiers, not content (`{ key, status }`), and let the listener read the details through its slot, which applies the usual access rules.
- **Order:** delivered to dependents after the publisher's own automations, agents and webhooks have handled it (an event held by a credit limit is delivered at once, before its own handling).
- **At least once:** a failed dispatch is retried, up to 5 attempts, so a listener can see the same event twice. Make it idempotent. A failed delivery to dependents retries on its own for up to a day, then is given up, and never reruns the publisher's handling.
- **Chains stop at 3.** Each App a public event reaches is one step. Everything a delivery causes keeps counting (the listener's own emits, an agent's `onFailure` event, routes it reaches through a slot, `fetch()` or `schedule()`, `load()` runs and their hooks, embedding use cases), so writing back to the publisher can't loop. Apps 3 steps out still receive the event; a public event emitted there goes no further. An event from a person's request, an inbound webhook, a schedule or a channel handler starts a new chain.
- Removing an event (or the block) takes effect on the next deploy.

## Automations that events start

When the work is plain code, not a model's judgment, listen with a route instead of an agent. An `automations:` entry takes `on` (one event or a list), `interval` (cron), or both:

```yaml
automations:
  course-progress:
    on: courses.progress_changed     # the App's own event, or <slot>.<event>
    route: /_server/progress-heard   # /_server/ prefix, as for every automation route
```

The route is called as the App's owner (for a team-owned App, an enabled member of the team at Publisher or above), whoever raised the event, through the App's own API like a scheduled run, with the event as the body (in place of `payload:`, which only a scheduled call sends; `query:` and `headers:` are sent either way):

```json
{ "event": "courses.progress_changed", "payload": { "learner": "ada", "unit": "u1" }, "sourceAppId": "<emitting App's id, or null for the App's own event>" }
```

- **`sourceAppId`** tells implementers apart behind an `all: true` slot, and is the id its `get()` takes: `await context.courses.get(request.body.sourceAppId)`.
- **Method:** `POST` (default), `PUT` or `PATCH`. Deploy refuses `on` with a method that takes no body, and an `on` naming something no event can be called. A `route` that matches no `server/` route deploys with a warning.
- **Treat the body as a hint.** Anyone who can call the route can post an event-shaped body; read the facts through the slot.
- **Failures:** routes are called before agents listening for the same event, and a failing route doesn't hold the agents up. A 4xx other than 402, 408 or 429 is permanent (logged, not retried). One of those three, a 5xx or a call that gets no answer retries the event for that route alone, up to 5 attempts; a route that answered isn't called again. A `route` no `server/` route serves answers `404`, so each event for it is dropped after one attempt: fix the deploy warning rather than waiting for it to heal. Its answer can still be lost on the way back, so make it safe to repeat.
- **Credit limits:** while the App's compute budget or the credit pool is spent, the routes wait with the event (35 days at most, then it is given up and logged).
- An automation only events start has no `interval` and no `nextRunAt`, and never reads as `stopped` for want of one. A `stopped` automation isn't called for events either. Its row in the automations API carries the events as `triggers.on`.
- An `on` is refused beside `runAs: user`: an event has no person to act as. Automations that act as each person who allows them — see `person-automations.md`.
- What the route emits counts toward the same 3-step chain, and records no person even when a person raised the event that started it, so the agents it starts act as the App's owner. Who an agent acts as — see `agents.md`.
- A route whose owner can't be resolved (a team with no enabled member at Publisher or above, a deleted or disabled owner) isn't called and isn't retried; the refusal goes to the App's log.

## Implementing an interface

```yaml
implements:
  - tickets@1               # list form: checks operations and events, maps no pages
```

```yaml
implements:
  tickets@1:                # map form: per-major link pages and event renames
    links:
      create: /tickets/new
      view: /tickets/:key
    events:
      created: ticket_created
```

Each entry is `name@major`, one per major you implement. Entrinsik's interfaces have bare names (`tickets`, `chat`); a partner's carries their publisher handle (`acme/expense@1`). A name is lowercase letters, digits and dashes, each segment starting with a letter, at most one slash, no dots; the major is a number with no leading zero. The whole block is checked for shape, and a bad shape **fails** the deploy (`400`): an entry with no major (`tickets`), a bare string (`implements: tickets@1`, not a list or map), a repeated entry, or a mapped page that doesn't start with `/` or contains `#` (a hash-router page such as `/#/tickets/:key` can't be mapped). Everything else **warns** and deploys:

- an interface the catalog doesn't publish;
- an interface event that isn't one of your public events;
- an interface link with no page mapped (and a handoff to it is refused, never sent to your front page);
- a mapped link the interface doesn't define, or a `:name` that isn't one of the link's required parameters;
- no catalog copy yet (one warning, nothing checked).

The deploy response lists what the App implements. These warnings land in its `partialFailures`.

**Being an implementer is not being the default.** Other Apps' `target: interface` slots reach yours only once a superuser makes it the tenant's default (Settings > Default apps, or the offer Informer GO shows after a Marketplace install). The exceptions: an `all: true` slot reaches yours whenever its identity can read your App, a `plugins: true` slot reaches yours once that App's managers add it in Manage › Plugins, and an interface with `defaultApp: false` takes no default at all, so only `all: true` slots reach it.

### Implementing operations

Mark the route that implements each operation in its `config` (the three Help Desk routes above):

- `'tickets.search'` serves every major of `tickets` you implement; `'tickets@2.search'` serves one major and wins over the unversioned marker for it. A partner's: `'acme/expense.submit'`. A route can list several markers (an array).
- **The implementing method becomes public API**, as if it declared `api: 'public'`. The file's other methods do not: a `GET` beside the `POST` that implements `tickets.create` stays private. In a file that serves several methods, each operation goes to the method the interface defines for it.
- **Exactly one route per operation**, with the interface's **method** and exactly its **path parameters** (`[key]` in the file name for `params.key`).
- **Types are checked where you declare `schema`.** The route must take every field the operation sends, at least as widely typed, and require nothing the interface leaves optional; it must answer every field the interface requires, typed no more widely (extra fields are fine). An undeclared part isn't checked, so declare `schema.response` to have your answers checked.
- A marker that isn't `name.operation` / `name@major.operation`, names an interface you don't implement, or an operation it doesn't define, warns.
- A wrong method, wrong path parameters, or two routes marking one operation warns and leaves the operation out of the map; callers then get `interface_operation_unsupported` for it. A **type gap only warns**: the route is still mapped and public, and callers reach it as it is, so fix the warning rather than assuming the operation is off.

A route meant only for other Apps checks **`request.callerApp`**: `{ id, name }` of the App whose dependency slot made the call (any `target: app`, `pack` or `interface` slot), else `null`. The server sets it; no header or parameter can. `request.user` is the identity the calling slot acts as.

```javascript
// server/course/progress.js
export const config = { implements: 'course.progress' };

export async function GET({ request, query }) {
    if (!request.callerApp) return { status: 403, body: { error: 'For other Apps only' } };
    return await query('SELECT learner, unit, earned, possible FROM progress WHERE learner = $1', [request.query.learner]);
}
```

### Implementing events

Each event the interface defines must be one of your public events, emitted under the interface's name or under a name of your own that the map form renames (`created: ticket_created`). A listener on a `tickets` interface slot hears `tickets.created` either way, and, once the catalog defines that major, none of your other public events through that slot.

### Landing a handoff

A handoff lands on the page you mapped, a `:name` in its path taking that parameter (`view` with `key=I5-1042` lands on `/tickets/I5-1042`). A page is a path in your App starting with `/`, with no `#`; map `/` for a link with no parameters that suits your home page. Every other parameter arrives in the query, already checked against the interface (required, lengths, enum values, `uri` as http(s)), plus `interface` (the major, `tickets@1`) and, when the caller sent them, `from` (the calling page, passed on only when it is a page of this Informer or its Apps) and, for a link that declares `returns`, `returnTo`.

- **Pre-fill, then let the person confirm.** Never act on a handoff alone: open the form filled in, save on their say-so.
- **`confirmed=1` is a hint, not a guarantee.** Informer GO sets it when the person already typed the text in its Ask box, but anyone can write it into a link. Show the review step either way.
- **`from` is a reference.** Show or link it; never fetch it or navigate to it on your own. `from` and `returnTo` arrive without sign-in keys (`session`, `token`, launch parameters).
- **Send them back** with `window.__INFORMER__.handoffReturn({ key: ticket.key })` once they've finished, naming the values the link `returns`. It goes only to the `returnTo` Informer checked when it served your page, never to one read from the address bar, and throws on a page served without one, so never navigate to `returnTo` yourself:

```javascript
async function onSaved(ticket) {
    try {
        window.__INFORMER__.handoffReturn({ key: ticket.key });   // navigates back to the caller
    } catch {
        navigate(`/tickets/${ticket.key}`);                      // opened directly, no return address
    }
}
```

## Depending on an interface

```yaml
dependencies:
  tickets:
    target: interface
    interface: [tickets@2, tickets@1]   # or just: tickets@1
    description: Where this App files its work items
```

List the majors your code speaks, most preferred first, all of one interface. The list is author-owned and refreshed on every deploy. The slot stores **no binding**: `defaultBinding` is rejected, Connections (in the App's Manage) shows the App it resolves to and offers nothing to bind, and `PUT`/`DELETE` on it through the dependencies API is a `409`. Magic Reports can't declare it (dataset, query and datasource only). The dev server's `devBindings` don't take it.

**Which App it reaches:** the tenant's default for the interface, and only that, while it implements one of the slot's majors. Never a fallback to another App, never the slot's own App. The **agreed major** is the slot's most preferred major the resolved App implements.

| `state` | Why the slot reaches nothing | Who fixes it |
|---|---|---|
| `unset` | Apps implement it; no default chosen | A superuser, in Settings > Default apps |
| `gap` | The default implements none of the slot's majors | A superuser picks another, or the default adds the major |
| `none` | No installed App implements the slot's majors | Someone installs one |
| `several` | The interface takes no default (`defaultApp: false`) and an implementer is installed (with none it reports `none`) | The author: declare the slot `all: true` (deploy warns `interface_dependency_needs_all` until then) |

Deploy **warns, never fails,** when the slot resolves to nothing or names a major the catalog doesn't publish; an `optional: true` slot deploys without the warning. These slot warnings (`interface_dependency_needs_all` and the `unset` / `gap` / `none` ones) come back in the deploy response's `refs.warnings`, not `partialFailures`.

### What the slot offers

| Member | Does |
|---|---|
| `context.<slot>.<operation>(args)` | Calls the route the resolved App marked for that operation at the agreed major, whatever it named its routes |
| `context.<slot>.request({ method, url, params, data })` | Reaches **only** the resolved App's routes marked `api: 'public'` (an operation's own method included). Anything else, a path no route serves and a platform API its `access:` grants included, is a `403 interface_route_not_public` with `method` and `url` |
| `context.<slot>.url(path)` | A link into that App's UI, as for `target: app` |
| `context.<slot>.major()` | The agreed major, or `null` when the slot doesn't resolve. Async |

**Operation arguments** are one object, split by the interface's definition: path-parameter fields fill the path, query fields go in the query string, body fields in the JSON body, and arguments the definition doesn't list are dropped (once the server has the catalog's definition of the agreed major; before that nothing is dropped). A path parameter is required and can't contain `/` (`400`). The answer comes back as from `request()`: the parsed body, a non-2xx throws. Identity, the one-hop limit (`508 app_dependency_depth_exceeded` on a second hop), the resolved App's `config.roles` and metering all apply, as for `target: app`. The App you call sees yours as `request.callerApp`.

**Speaking two majors:** branch on `major()` before relying on a newer major's operations:

```javascript
export async function GET({ context, request }) {
    const major = await context.tickets.major();
    if (major === null) return { status: 503, body: { error: 'No ticketing App is set up yet' } };
    return major >= 2
        ? await context.tickets.find({ text: request.query.q })     // a tickets@2 operation
        : await context.tickets.search({ text: request.query.q });
}
```

### Errors the slot throws

All boom-shaped; read `err.output.payload.data` (`dependencyName`, `resourceType: 'interface'` and `interface` on each).

| Status | `errorCode` | When | Extra fields |
|---|---|---|---|
| 422 | `dependency_unbound` | The slot doesn't resolve: every operation, `request()` and `url()` (`major()` answers `null` instead). An unresolved slot takes its operation names from the catalog copy, so with **no catalog copy** `context.tickets.search` is `undefined` and the call is a `TypeError`, not this: check `major()` first | `state`: `unset` / `gap` / `none` / `several`. The message names the remedy |
| 422 | `interface_operation_unsupported` | The resolved App didn't implement that operation | `operation`, `major` |
| 403 | `interface_route_not_public` | `request()` to a route the resolved App doesn't mark public | `method`, `url` |
| 404 | `interface_app_unreachable` | An `all: true` handle for an App the slot doesn't reach at call time | `appId` |
| 400 | — | Operation arguments that aren't an object, or a missing / `/`-containing path parameter | — |

### Telling the person why nothing answers

Pattern A (preferred): a route catches `dependency_unbound` and answers the `state` (the `server/work.js` example above), and the page explains it: `unset` / `gap` → "Ask an administrator to choose a default ticketing App in Settings > Default apps"; `none` → "Install a ticketing App"; `several` is the author's bug (declare `all: true`). Never fail silently.

Pattern B (no `server/`; allowlist `GET /api/apps/*/dependencies` as SKILL.md's Pattern B does): `GET /api/apps/{id}/dependencies` reports an interface slot with `targetId: null`, `userCanBind: false`, `bound: true` only when it resolves to an App the requester can read, and `interface: { slug, refs, state, major, appId }` (`state` is `default` when it resolves). The setup checklist (`GET /api/apps/{id}/setup`, which needs `GET /api/apps/*/setup` in `access.apis` too) lists it as `kind: 'interface'` with the same `state` while unmet.

## Reaching every implementer (`all: true`)

For an App that works with every implementer, not one: an LMS connector over every course App, a dashboard across every ticketing App.

```yaml
dependencies:
  courses:
    target: interface
    interface: course@1
    all: true
    runAs: owner
    description: The course Apps this connector publishes to the LMS
```

The slot has only `list()` (a handle per App it reaches, by name; `[]` when none) and `get(id)` (one handle, or `null`). A **handle** carries `id`, `name` and `major` (the agreed major), the interface's operations, `url(path)` and, when the major defines links, `link(name, params)`, the address of a handoff into that App with the parameters checked:

```javascript
export async function GET({ context }) {
    const courses = await context.courses.list();
    return await Promise.all(courses.map(async course => ({
        id: course.id,
        name: course.name,
        units: await course.catalog(),
        open: await course.link('open', { unit: 'u-3' })
    })));
}

export async function POST({ context, request }) {
    const course = await context.courses.get(request.body.course);   // a stored id, not a stored handle
    if (!course) return { status: 404, body: { error: 'That course App is not available' } };
    return await course.progress({ learner: request.body.learner });
}
```

- **Reach:** every live, published App implementing one of the slot's majors that the slot's `runAs` identity can read (the owner with `runAs: owner`, each viewer by default). The tenant default plays no part; never its own App.
- **Operations only.** No `request()` on the slot or a handle, so it reaches what the interface defines and nothing else.
- **Nothing to set up.** No binding, no default, no warning while nothing implements it; Default apps never reports it; Connections lists the Apps it reaches.
- **A handle belongs to the request that made it.** Store the `id`, call `get(id)` next time.
- **Events from all of them** under one `<slot>.<event>` name, `sourceAppId` naming the sender.

## Handoffs

A handoff sends the person to the page an interface's link maps to in the tenant's App, pre-filled, so an App can offer "File a ticket" without knowing which ticketing App is installed. From the page:

```javascript
// The tenant's Tickets App, a new ticket pre-filled
await window.__INFORMER__.handoff({ link: 'tickets.create', params: { subject: 'Printer out of toner' } });

// One ticket there
await window.__INFORMER__.handoff({ link: 'tickets.view', params: { key: 'I5-1042' } });

// One particular App, for an interface with many implementers (id from an all: true handle)
await window.__INFORMER__.handoff({ app: course.id, link: 'course.open', params: { unit: 'u-3' } });

// Pin a major, and ask to be sent back (only for a link that declares returns)
await window.__INFORMER__.handoff({ link: 'tickets@1.create', params: { subject: 'Paper jam', returnTo: location.href } });
```

`handoff({ link, app?, params? })`: `link` is `<interface>.<link>` (or `<interface>@<major>.<link>`), `app` an App's id or natural id, `params` the link's parameters. `from` (the page, without query or fragment) is added for you.

- **Standalone, or framed by another site** (an allowed site, `embedding:`): the page navigates to the handoff link and the promise resolves at once, so a refusal never reaches a `catch`. Only `handoff_unresolved` lands on Informer's own "This Tickets link can't be opened" page; every other refusal in the table below shows the browser a raw JSON error, so check a link's name and parameters in Informer GO, where the promise rejects with them.
- **Inside Informer GO:** GO opens the receiving App in place. The promise rejects with the link's error (`err.statusCode`, `err.data.errorCode`), so say so in your UI, and rejects with the `401` when the session has ended.
- **The receiving App** is the tenant's default for the interface (or the `app` you named, which must implement a major defining the link), and the signed-in person must be able to open it. The handoff is recorded in the receiving App's log.

| Status | `errorCode` | Cause |
|---|---|---|
| 409 | `handoff_unresolved` (with `state`) | No App can take it: `unset`, `gap`, `none`, `several` (name the `app`), `unreadable` (the person can't open the default), `unlinked` (the default, or the `app` you named, maps no page to the link) |
| 404 | `handoff_unknown` | No interface here defines the link |
| 404 | `handoff_unknown_app` | The named `app` doesn't exist, can't be opened, or is the calling App |
| 400 | `handoff_not_implemented` | The named `app` implements no major defining the link |
| 400 | — | A parameter the link refuses, a `returnTo` off this Informer or on a link without `returns`, a malformed `from` |
| 503 | `interface_catalog_unavailable` | No catalog copy yet |

Server-side, an `all: true` handle's `link(name, params)` builds the same link for a page to follow. The underlying route is `GET /_app/handoff/{interface}.{link}[/{app}]` on the calling App's origin (`/api/apps/{id}/view/_app/handoff/…` in path mode); a navigation redirects, `Accept: application/json` answers `{ appId, naturalId, path, query, url }`. `GET /api/app-handoffs/{interface}.{link}` (`inf:app-handoff`) also exists, for Informer GO; nothing in GO calls it yet.

## Plugins and views

**2026.2.0+** (I5-13684, I5-13686, I5-13687). An interface may define **views**: a page one App frames inside another's, with the `params` it takes, the `returns` it may send back, and a height range (`size`). A slot with `plugins: true` reaches no default: your App's managers choose the Apps it holds, and their order, in **Manage › Plugins**, from the installed Apps that implement one of its majors and that they can open. Installing such an App from the Marketplace also offers it to each slot it fits. Query Designer is the first host (`results-panel@1`, a tab per plugin beside a query's or Dataset's results), and the kitchen sink's Top values panel is the sample plugin.

```yaml
# informer.yaml
dependencies:
  panels:
    target: interface
    interface: results-panel@1
    plugins: true
    description: Panels beside a query's results   # shown in Manage › Plugins and the install offer
```

`plugins: true` and `all: true` never go together (the deploy refuses it). Server-side, the slot answers `list()` / `get(id)` as an `all: true` slot does, over the Apps added instead of every implementer, and each handle also carries `views`. The slot hears the interface's public events from every App added that your App's owner can read.

**Framing a view, on your page:**

```javascript
async function showPanel(element, id) {
    // [{ id, name, major, views }], in the managers' order; draw a place only for a view an App lists
    const apps = (await window.__INFORMER__.plugins('panels')).filter(app => app.views.includes('panel'));
    if (!apps.length) return;   // draw no place: always so in dev, without own origins, and until a manager adds an App
    const view = window.__INFORMER__.mountView(element, { slot: 'panels', app: apps[0].id, view: 'panel', params: { source: 'dataset', id } });
    view.on('ready', () => { /* drawn: hide your spinner */ });
    view.on('return', values => { /* already checked against the view's returns; an offer: act on it only from the person's click in your page */ });
    view.on('error', err => { /* { code, message, url? }: the mount ended; show it with a retry that mounts again */ });
    view.update({ params });   // throws view_params_invalid (err.problems) once mounted; before the server answers, the mount ends with it instead
    view.destroy();            // when your page stops showing it
}
```

- Theme and locale default to your page's. Pass `theme` (`{ mode, ...tokens }`) to share more of your look, and `size` (`{ minHeight, maxHeight }`) to narrow the view's height range (never widen it).
- Each direction is checked against the interface: params against the view's `params` before they are sent, returned values against its `returns` (a value that doesn't fit is dropped, with a console warning).
- The frame is as wide as `element`, borderless, and follows the view's height within its range. Draw it edge to edge: the view pads itself.
- The runtime draws no text of its own: what the person reads around the frame (loading, the error, Try again) is yours.

| `err.code` | Why |
|---|---|
| `origin_mode_required` | The server serves Apps without their own origins (see below) |
| `view_plugin_unreachable` | The App isn't added to the slot, is in Recently Deleted, implements none of its majors, or the viewer can't open it. Every mount in vite dev |
| `view_undefined` | The interface defines no such view, or the App maps no page to it |
| `view_params_invalid` | The params don't fit the view, or a param filling the page path is empty, isn't text, holds a `/`, or is `.` or `..`, or fills the page's first segment with one of Informer's own routes (`api`, `_app`, `_uploads`). `update()` throws it (with `err.problems`) once the view is mounted; params given before the server answered end the mount with it instead |
| `view_plugin_no_origin` | The plugin has no origin of its own to show the view from |
| `view_informer_user_required` | The viewer signed in with one of your App's own accounts: views show only to people signed in to Informer |
| `view_personal_session_required` | The viewer opened your page through a share link, while impersonating someone, or from your App's consent page: views show only to people signed in as themselves |
| `view_consent_required` | The viewer hasn't yet allowed the plugin's access to Informer, which is never asked inside a frame. `err.url` is the plugin's own page: offer to open it in a new tab, then mount again |
| `interface_catalog_unavailable` | The server has no copy of the interface catalog yet: offer a retry |
| `view_timeout` | The view's page didn't call `ready()` within 10 s |
| `view_error` | The view called `error(message)` |
| `request_failed` | The server refused without a code, such as for a viewer whose session ended |
| `view_slot_unknown` | Your App declares no such dependency |
| `view_slot_not_plugins` | The dependency isn't a plugins slot |
| `view_external_url_required` | The server's `externalUrl` isn't set, so there is no Informer address to open the plugin from |

The mount sends `params` as JSON in the frame's query string, at most 8000 characters: pass ids the view can look up, not a whole result set.

**Views need Apps on their own origins** (`app.appsBaseUrl`). On a server without them, `plugins()` still lists the Apps added but every `views` is `[]`, so a host that draws a place per listed view draws none; every mount ends with `origin_mode_required`, and deploy warns `interface_plugins_views_need_origin_mode`. Server-side calls through the slot work in either mode.

### Implementing a view

Map each view to the page it shows under `implements:`. Each `:name` is a whole segment (`/panel/:id`, never `/panel-:id`) and fills from the params. Deploy refuses a page under Informer's own routes (`/api`, `/_`, `/-`, `/_app`, `/_uploads`, `/_downloads`, `/_automations`):

```yaml
implements:
  results-panel@1:
    views:
      panel: /panel
```

```javascript
const view = window.__INFORMER__.view;
view.on('init', ({ params, theme, locale }) => { /* draw */ });   // each on() replays the latest value; init comes only after ready()
view.on('params', params => { /* the host's filter changed */ });
view.on('theme', theme => { /* theme.mode at least */ });
if (!view.ready()) { /* not framed: opened on its own */ }        // ready() asks the host for init and reports your height as it changes
valueButton.onclick = () => view.return({ addFilter: { field, values: [value] } });   // throws view_return_invalid when it doesn't fit returns, view_not_shown before init
view.error('This Dataset has no fields to profile');              // the host ends the mount
```

- Call `view.return()` from the person's click, never on a timer or in answer to `params`. A return is an offer the host shows: Query Designer shows a returned filter as an Add filter button above the view and adds it only when the person clicks that, a newer return replaces the offer, and it offers only a field of the results with at most 100 values.
- A view is drawn inside the host's page: fit the view's height range, follow the host's theme, and pad your page as you would a full one (the host draws the frame edge to edge).
- The frame can't navigate the top window, so open any other page in a new tab.
- `ready({ autoResize: false })` plus `view.resize(height)` for a page whose body is sized to the viewport (such a body never shrinks).
- Only the hosts that added your App, among those the viewer can open, may frame the page a view maps to; your other pages gain no new framers.
- `params` come from whichever host added your App, and the host draws the frame around your page: check them as you would any input, and keep a change the person can't undo behind a confirmation in your page, never a single click.
- The view's `params` and `returns` are checked against a subset of JSON Schema: `$ref`, `type`, `enum`, `format` (`date-time`, `date`, `uri`, `email`, `uuid`), `minimum`, `maximum`, `minLength`, `maxLength`, `minItems`, `maxItems`, `properties`, `required`, `additionalProperties`, `items`. A value that isn't plain JSON, or a rule outside the subset, doesn't fit.
- Opened on its own (no host), `ready()` answers `false`: draw a short note saying where the page shows instead.

## Default apps (what the administrator does)

A superuser chooses one default App per interface in **Settings > Default apps** (Informer GO), or in the offer after a Marketplace install ("Make Order Desk your default Tickets app?"). The page lists each interface's implementers and the dependent Apps it leaves without an answer, and warns when a default is stale (in Recently Deleted, or a new version dropped the interface). An interface with `defaultApp: false` has no row. Tell installers this in `docs.html`: the dependent App reaches nothing until the default is chosen, even with one implementer installed.

The routes behind it, superuser only, for scripted setup:

| Route | Does |
|---|---|
| `GET /api/app-defaults` (`inf:app-defaults`) | `{ available, lastError, items }`: `available: false` (with the License Manager's `lastError`) while the catalog hasn't loaded; `items` has one row per interface: `defaultAppId` (or `null`), `state` (`default` / `stale` / `unset` / `none`), `implementers`, `gaps` (dependent slots reaching nothing, each with its `state`) |
| `PUT /api/app-defaults/{interface}` (`inf:app-default`) | `{ "appId": "<uuid>" }`, a published App implementing it. A partner's name keeps its slash (`/api/app-defaults/acme/expense`). `400 interface_takes_no_default` for `defaultApp: false` |
| `DELETE /api/app-defaults/{interface}` | Clears it; slots go `unset`. `204` either way |
| `GET /api/app-interfaces` (`inf:app-interfaces`) | The catalog's definitions, one per published major. **Any signed-in user** |

## Local development

- **Typed interface slots** (`@entrinsik/vite-plugin-informer` **2.15.0+**). `npm run dev` reads `GET /api/app-interfaces` and writes `.informer/app-deps.d.ts` with a method per operation (argument and answer types, `$defs` shapes as named types) plus `request()`, `url()` and `major()`, from the slot's **most preferred major**. An `all: true` slot gets `list()` / `get(id)` answering a typed handle with `id`, `name`, `major`, the operations, `url()` and one `link()` overload per link; with plugin **2.16.0+** a `plugins: true` slot gets the same, each handle also carrying `readonly views: string[]`. Opt in with the same JSDoc as for app slots (`/** @param {import('../../.informer/app-deps').HandlerBag} bag */`, see `app-api.md`). No binding is needed. When the catalog hasn't loaded on that server, or can't be reached, the last-good file is kept; a server without `/api/app-interfaces` leaves interface slots untyped; a major the catalog doesn't publish is skipped with a warning.
- **Calls don't work in dev.** The dev server doesn't build interface slots: `context.<slot>` is `undefined` in a dev handler (so `context.tickets.search` throws a `TypeError`), and boot prints `informer.yaml: dependency "tickets": unknown target "interface"`. Deploy to try calls, events and handoffs end to end.
- **Handoffs only log.** In dev, `window.__INFORMER__.handoff()` logs the link and resolves `{ navigated: false, dev: true }`, and `handoffReturn()` logs: there are no default apps to hand off to (**2.15.0+**; on earlier plugins both are `undefined` in dev, so guard with `?.` if the page must load there).
- Public events from other Apps are delivered to deployed Apps, not to the dev server; trigger the listener by hand (call the automation route with an event-shaped body, or the agent's `_trigger`).
- **Plugins and views are seen deployed** (`@entrinsik/vite-plugin-informer` **2.16.0+**). In dev, `plugins()` resolves `[]`, a `mountView()` handle reports `view_plugin_unreachable`, and `view` stays quiet (except `view.return()`, which throws `view_not_shown`), each logging what a deployed page would do: dev shows a host's empty and error states, and a view page drawn standalone. On earlier plugins all three are `undefined` in dev, so guard with `?.`.

## Below 2026.2.0

- `target: interface` **fails the deploy** (`400 … target "interface" is not a registered entity type`).
- `public: true` on an event is stored and ignored: deploy keeps `events:` as written, and the event never leaves its App. The key is harmless on an App that must still deploy to older servers.
- An `automations:` entry with `on` and no `interval` is skipped (logged, never called); `implements:` and `config.implements` do nothing; `handoff()` / `handoffReturn()` don't exist on the page, nor do `plugins()`, `mountView()` and `view`.
- Fallback: a `target: app` or `target: pack` slot calling the other App's `api: 'public'` routes (`app-api.md`), and polling for changes from an `interval` automation instead of listening for events. In place of a view, link to the other App's page in a new tab: nothing frames it.

## Gotchas

- **"It's the only help desk installed, why does nothing answer?"** No default is chosen (`unset`). Informer never picks one; a superuser must.
- **A slot that reaches nothing never falls back.** `gap` stays `gap` until the default adds your major or a superuser picks another App. Listing an older major too (`[tickets@2, tickets@1]`) widens what can answer.
- **`request()` on an interface slot is not `target: app`'s.** It reaches public routes only; an internal route you could call through `target: app` is a `403` here.
- **Marking an operation makes it public API.** Breaking its shape is breaking a contract other Apps call; for a Marketplace pack, publishing checks it (the **marketplace-publishing** skill).
- **Listen by the interface's event name** (`tickets.created`), not the implementer's (`tickets.ticket_created`).
- **Events are hints and may repeat.** Read state through the slot; make listeners idempotent.
- **Don't store handles** from `all: true`; store ids.
- **"My plugin's tab never shows."** The server serves Apps on Informer's own origin (every `views` is `[]`), the viewer can't open the plugin App (it isn't shared with them), or nobody added it in Manage › Plugins.
- **A view that never calls `ready()` times out** after 10 s and the host removes the frame. Call it as soon as your `on()` listeners are added: the host sends `init` (params, theme, locale) only in answer to it.
- **A plugin that reads Informer asks each viewer to allow it once**, and never inside a frame: handle `view_consent_required` with a link to `err.url`, or every new viewer sees only an error.
