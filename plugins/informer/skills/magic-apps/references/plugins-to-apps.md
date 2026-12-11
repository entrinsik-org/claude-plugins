# Moving a Plugin's Screens to an App

> **Load this reference when:** someone has an Informer **server plugin** (a Node module the server loads at start, exporting `name` and `register(server, opts)`) whose AngularJS code added screens, actions or navigation to Informer, and wants it working on 2026.2.0: "migrate my plugin", "replace the plugin's page", "our plugin adds an action to Reports", `server.client('angularjs')`, `entityAction`, an Administration tile or a navigation entry with the plugin's icon. Covers which jobs become an App and which stay a plugin, what replaces each, `entityAction` → `config.action` field by field, and the steps.
>
> **Not in this file:** the action itself (`config.action`, `export const form`, the body, reading the items, the answer) — see `server-routes.md`, Actions on Informer's Items. Menu entries and deep pages (`contributes:`) — see `informer-yaml.md`. A plugin's engine work (datasource types, query languages, flow steps, forms the web client draws) — Informer's developer guide, [Migrating a Plugin's AngularJS UI](https://docs.entrinsik.com/developer/plugin-ui-migration) (published with the 2026.2.0 docs; until then, `packages-standalone/docs/docs/plugin-ui-migration.md` in the i5 repo).
>
> **Availability:** Informer **2026.2.0+** (I5-13672, I5-13673, I5-13689). There is no flag on the App side; on the plugin side, register 2026.2.0 drivers only when `server.methods.client?.flag` is a function (see What still connects them). Below 2026.2.0 the server ignores `config.action` and `contributes:`, so the route deploys as a plain `POST` and no menu shows it; the plugin's AngularJS screens still work there. Declare `requires: { informer: '>=2026.2.0' }` on the App that replaces them.

## The rule: build an App

From 2026.2.0 the web client is React and loads no client code from plugins. `server.client()` is a stub, so whatever a plugin's AngularJS code drew is gone until something replaces it. What replaces it depends on the job:

- **A plugin extends Informer's engine**, the part of the server an App can't reach: a datasource type and its connection form, a query language, a flow step, a job action or job type, an importer, a criteria predicate, a link type, a sign-in domain, a visual, sort options and a datasource's list columns and facets, a datasource feature and its settings, a dataset builder, a client flag. A plugin's own actions and administration page then serve only what that plugin adds. Informer's developer guide covers these: [Migrating a Plugin's AngularJS UI](https://docs.entrinsik.com/developer/plugin-ui-migration).
- **Everything else is an App's job**, and this skill's: an action on Informer's items, a page or a workflow of its own, entries in Informer's menus, and the server routes and data behind them.

| What the plugin did | What the App does | Reference |
|---|---|---|
| An action on Datasets, Reports, Ad Hoc Queries, Jobs, Libraries or Datasources it doesn't add (classic `actionsProvider`, or an `entityAction` driver) | A `server/` route with `config.action` | `server-routes.md`, Actions on Informer's Items |
| An entry in the top navigation, or an Administration tile for a page about anything but what the plugin adds, with its own icon (classic `navProvider.nav`). A page about what the plugin adds stays in it as an `adminPage` | Entries in the user menu, under the App's own icon, and in pages search (`contributes:`) | `informer-yaml.md`, `contributes:` |
| A screen or workflow of its own | The App's pages, opened at `/apps/{id}/<path>` | `SKILL.md`, HTML5 Client-Side Routing |
| Routes and tables for that screen's data | `server/` routes and the App's own database (`migrations/`) | `server-routes.md`, `persistence.md` |

A plugin's navigation entry needs no replacement icon: the App has its own, and its menu entries show under it. A superuser accepts each action and entry in Settings > Menus, where they can also rename, reorder or decline it, so the tenant decides what reaches its menus.

## An `entityAction` becomes `config.action`

| Plugin's `entityAction` | App's `config.action` |
|---|---|
| `entity` and `points` | `on`, each place in full: `dataset.page`, `report.bulk` |
| `id` | The route's path: `server/actions/flag.js` is `actions.flag`, linked as `app.<app id>.actions.flag` |
| `title`, an i18n key or words | `title`, words; a superuser may rename it |
| `group`, an i18n key or words: the plugin's actions that share it sit under one submenu entry | `group`, words: the App's actions that share it sit under one submenu entry |
| `permission`, required | `permission`, optional; `roles` limits it to people holding one of the App's roles |
| `form`, or `(req, entity) => form` | `export const form`, one form for every item |
| `isEligible(req, entity)` | None: every item the person may act on offers it. Leave out the items the route can't act on, and answer how many as `skipped` |
| `invoke` and `invokeAll`, given entities | One `POST`, given `{ kind, items: [{ id, name, kind }], values }`; read what you need of each item with `fetch()`, which may read a fixed set of each item's paths until the handler finishes (`server-routes.md`, Reading the items), beside what the App's `access:` allows |
| Live once the plugin loads | Shown once a superuser accepts the entry the App's deploy proposes |
| `open: { app }`, `{ url }` or `{ link, params }` | `open: { path }`, a page of the App itself, or `{ link, params }` (never resolving to the App itself) |

Classic's `reports.bulk` covered Reports and Ad Hoc Queries alike; an App names both, `report.bulk` and `query.bulk`.

## Steps

1. Write the route and the pages, `npm run deploy`, and accept the entries in Settings > Menus (or through `/api/app-entries`, sending the `proposal` you read: `informer-yaml.md`, `contributes:`). `npm run dev` proposes nothing, and its `fetch()` reaches more than a deployed action's: test actions and menu entries against a deployed App.
2. Try the action from an item's page, a row and a selection, as a person with the permission and as one without.
3. Remove the `entityAction` from the plugin, or the plugin itself when nothing else is left in it. Until then both actions show, the plugin's first.

## What still connects them

- A plugin can't install an App. The App is deployed, or installed from the Marketplace, on its own.
- An App's server routes reach Informer's API through `fetch()`, including routes a plugin adds, whitelisted in `access:` like any other Informer API.
- A plugin that must keep serving 2026.1 servers keeps its AngularJS code for them, and the App serves 2026.2.0 and later. Such a plugin registers its 2026.2.0 drivers (`entityAction`, `adminPage`) only where the web client draws them: a 2026.1 server throws `Invalid driver type` on them and doesn't start. Check `typeof server.methods.client?.flag === 'function'` first, as Informer's guide shows in [One release for older servers too](https://docs.entrinsik.com/developer/plugin-ui-migration#one-release-for-older-servers-too).
