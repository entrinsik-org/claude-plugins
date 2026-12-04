# Automations That Act as Each Person (`runAs: user`)

> **Load this reference when:** an App should do something for each person on a schedule with that person's own data, such as "email me a brief every morning", "check my open orders each hour", or "a weekly digest of what I can see"; the user mentions `runAs: user` on an `automations:` entry, `__INFORMER__.automations` (`request` / `list` / `stop`), the approval sheet or window, **Acting as you**, or a `request()` rejection code (`popup_blocked`, `busy`, `not_offered`, `bad_interval`, `consent_required`, `limit_reached`, `impersonating`, `sign_in_required`, `unavailable`); or a person wants to change their schedule or turn a stopped one back on. Covers declaring one, asking from the page (and asking again), what the person sees, the limits, who the route acts as when it fires, every way it stops, and the dev-server stand-in.
>
> **Not in this file:** ordinary automations that act as the App's owner (`interval` alone) — see `warehouse-etl.md` (schedules) and `informer-yaml.md` (shape). Automations that events start (`on`) — see `app-interfaces.md`. Agents' `cron` — see `agents.md`. The rest of the handler bag the route receives — see `server-routes.md`.
>
> **Availability:** Informer **2026.2.0+** (I5-12988). Detect it on the page with `__INFORMER__.platform?.capabilities?.personAutomations`; below it `__INFORMER__.automations` is absent and a `runAs` key is ignored, so the entry deploys as an ordinary automation: it fires as the App's owner on the declared schedule, once per interval rather than once per person, drawing on the owner's access. **Declare `requires: { informer: '>=2026.2.0' }`** for an App that depends on it; 2026.1.4 and later then refuse the deploy. It is no gate below that: releases before **2026.1.4** never read `requires:` (see `informer-yaml.md`), so on 2026.1.0–2026.1.3 the entry still deploys and fires as the owner. If the App may land there, keep the route to work for `request.user` alone, so a firing there does the owner's own work and nobody else's. The dev-server stand-in needs `@entrinsik/vite-plugin-informer` **2.16.0+**: 2.15.x has no `__INFORMER__.automations`.

An ordinary automation calls a route on a schedule as the App's owner. An entry with `runAs: user` calls the route as **each person who allows it**, on the schedule they allowed, in their time zone, with only what they can see. The App asks; Informer draws the question (never the App's own UI); only the person can say yes; and they can stop it at any time from their account.

Pick it when the work is per-person and reads data: written as the owner, every result would draw on the owner's access, and the App would need its own rules to hide what each reader may not see. Written as the reader, sharing and row security apply exactly as they do everywhere else in Informer.

## Declaring one

```yaml
automations:
  brief:
    description: Writes your morning brief from yesterday's activity
    route: /_server/brief
    interval: "30 6 * * 1-5"       # the default the person is offered
    runAs: user
```

- **`runAs: user`** makes the entry something people allow, one at a time. `owner`, or no `runAs`, keeps the ordinary automation. Any other value fails the deploy: a misspelled `users` is refused, not read as the owner.
- **`route` and `interval` are required; `on` is not allowed.** An event has no person to act as. Deploy refuses a `runAs: user` entry without a `route` or `interval`, with an `on`, or with an `interval` that isn't a 5-field cron, has a field out of range (an hour of 25, which an owner automation is left alone for), or fires more often than the floor (below). It warns when no server route answers the `route`.
- **Names can't contain `:user:`.** Informer names each person's own automation `<name>:user:<username>`, so deploy refuses any automation, whatever its `runAs`, whose name contains that mark or matches one a person already holds.
- **`description` is what the person reads** when asked. Write it in their words, about what the App will do in their name: "Writes your morning brief from yesterday's activity", not "Runs the brief job".
- **Everything else** (`method`, `payload`, `params`, `query`, `headers`) works as for any automation, and `route` takes the `/_server/` prefix like every automation route.

The declaration itself never fires. Each person who allows it gets an automation of their own that follows the declaration on every deploy (route, payload, description and the rest), except its schedule, which stays the one the person allowed.

## Asking from the page

Call `request()` **from a click**. Outside Informer GO the question opens in a new window, and browsers block a window no click opened (`popup_blocked`).

```javascript
const answer = await __INFORMER__.automations.request('brief');
if (answer.approved) showScheduled(answer.automation);   // { name, interval, status, nextRunAt }

// propose another schedule, e.g. one the person picked in the App's settings
await __INFORMER__.automations.request('brief', { interval: '0 7 * * *' });
```

| Call | Answers |
|---|---|
| `request(name, { interval? })` | `{ approved: true, automation }` once they allow it; `{ approved: false }` when they choose **Not now** or close the window without trying **Allow** |
| `list()` | Each `runAs: user` automation the App offers: `{ name, description, interval, approved, automation }`, where `automation` is the person's own or `null`. `approved` is `true` only while it acts as them; one Informer stopped has `approved: false`, and its `automation` has `status: 'stopped'` and a `stoppedReason` already in the person's language |
| `stop(name)` | Resolves once the person's own is removed; rejects with status `404` when they have none |

**Asking again is how a person changes their schedule or turns one back on.** A person holds at most one automation per declaration, and there is no update call. `request()` for one they already hold asks them again; once they allow it, its schedule is replaced with the one asked for, it restarts if Informer had stopped it, and it doesn't count against the cap. Pass the `interval` they hold (from `list()`) to keep it: without one the schedule goes back to the declared default.

**`list()` and `stop()` answer only the person's own sign-in.** In an App opened through a share link, or while an administrator is signed in as the person, both reject with an `Error` whose `status` is `403` (no `code`). Catch it and hide the setting.

`request()` rejects with an `Error` carrying a `code` (and Informer's reason as `message`) when the person could not be asked, or chose **Allow** and Informer refused it:

| `code` | Why | What the App does |
|---|---|---|
| `popup_blocked` | The browser blocked the window | Call `request()` inside the click handler, before any slow `await` (it opens the window synchronously) |
| `busy` | Another request is already waiting for the person's answer | Disable the button while one is open |
| `not_offered` | No `runAs: user` entry by that name, or the person can no longer open the App | Check the name against informer.yaml |
| `bad_interval` | Not a 5-field cron with each field in range, or fires more often than the floor | Validate the person's choice before asking |
| `consent_required` | The App asks for access the person hasn't reviewed | Tell them to reopen the App and review it, then ask again |
| `limit_reached` | The person already has the most automations allowed in this App | Show which of theirs they can stop (`list()`) |
| `impersonating` | An administrator is signed in as the person | Nothing; only the person can allow it |
| `sign_in_required` | The person's Informer session ended before they answered | Ask them to sign in and try again |
| `unavailable` | Informer couldn't load what to ask (server unreachable, or the page went away) | Offer a retry |
| `bad_request`, `host_error`, `unsupported` | Informer GO couldn't read the request, failed answering it, or can't ask about automations | Offer a retry; feature-detect first |

A `request()` with no name rejects with no `code`.

The promise can stay pending for a long time, which is why `busy` exists. In the window, a refusal that leaves nothing to ask rejects at once. Inside Informer GO only `not_offered` and `bad_interval` do; `consent_required`, `impersonating` and a failed load are shown to the person in the sheet, and `request()` rejects when they close it. After a refused **Allow** (`limit_reached`) the sheet or window stays open for another try, and the rejection comes only if they give up.

**Build the App's side as a setting, not a one-off prompt.** Read `list()` when the screen loads and show each automation's state: on, with `automation.nextRunAt`; stopped (`automation.status === 'stopped'`), with `automation.stoppedReason` and a **Turn it back on** button that calls `request()`; or off (`automation` is `null`). Informer sends the person nothing when it stops one, so the App's own screen is where they find out. Refetch `list()` after either settles, since the person may also stop it from their account (TanStack Query invalidation, `ui-quality.md`). Don't call `request()` on page load.

## What the person sees

Inside Informer GO it's a sheet over the App; everywhere else (a browser tab, the installed App, an embed) it's a small window on the Informer server's own address, so the person can see it is Informer asking. Either way it shows the App's name and owner, the `description`, the next two times it will fire in their time zone (Informer GO's sheet also puts the schedule in plain words, "Weekdays at 6:30 AM"), what the App can reach as them, and **Allow** / **Not now**. **Allow** ignores clicks for a moment after it appears, so a click aimed at the App can't land on it.

The reach list is built from the manifest, so it is only as clear as the manifest:

- Each Dataset, Ad Hoc Query, Datasource, Library and Integration reached as the person, through the `access:` block or a dependency slot that acts as the user, named as it is in Informer ("Search Northwind Orders"). Only ones the person can open are listed, and something reached two ways is listed once.
- Another App reached through a slot that acts as the user: "Use the Helpdesk App", when the person can open it. A `target: pack` or `target: interface` slot names the App it resolves to at that moment, and nothing while it resolves to none; an interface slot with `all: true` reads "Use the Apps you can open that offer Tickets".
- The toolkits, assistants and web search of agents the App's events start ("Use the Support Tools toolkit"). These are listed whether or not the person can open them, since the agents use them either way.
- `access.apis` paths that name none of those share one line, "Use other parts of Informer as you", with **Show more** listing the paths as declared. Keep `access.apis` narrow: a broad path reads as a blank cheque.
- What acts as the App's owner, a slot bound to nothing, and the App's own database, files and channels aren't listed. An App that reaches nothing of the person's Informer says so.

## What the App cannot do

- **Allow on the person's behalf.** The approve route refuses the App's own server code, API keys and every other token, even one naming the person, and an administrator signed in as them. Only the person's own sign-in can say yes: their session, in the sheet or window, or their own password sent to the approve route. One exposure remains, and it isn't the App author's to remove: an App opened **standalone in path mode** (its own browser tab or a home-screen tile, on a server without per-App origins) renders unsandboxed on the Informer server's address, so its code can script the approval window as it can any other Informer page. **Allow** takes only a click the browser marks as the person's own (`isTrusted`), which narrows that without closing it. A path-mode App framed inside Informer GO is sandboxed and can't. `__INFORMER__.platform.originMode` says which mode the server is in.
- **Fire more often than every 15 minutes.** A schedule with a gap under the floor among its next 24 firings is refused. An administrator can change it with `app.automations.personFloorMinutes`.
- **Hold more than 5 automations for one person in one App.** A person holds at most one per declaration, so the cap only binds an App that declares more than 5 `runAs: user` entries. Only automations still acting as them count, and asking again for one they hold doesn't. The cap is `app.automations.maxPerPerson`.
- **See who allowed it.** The App's code sees only the declaration and how many people's automations act now (ones Informer stopped don't count), not how many ever allowed it. People who can edit the App see each person's automation through the automations API, so they can help when one stops.
- **Reach more than the person reviewed.** When a redeploy makes the App ask for more access, each person's automation stops the next time it's due and stays stopped until they reopen the App, review it, and allow it again.

## When it fires

The route is called through the App's API as the person, like a request they made: `request.user` is them, a dependency slot with the default `runAs` reads as them, and their App roles apply. The schedule is read in the person's time zone (the server's when they have none), so `30 6 * * 1-5` is 6:30 on their weekday mornings wherever they are. The route receives the declaration's `payload`, like any scheduled automation. Keep it quick and safe to repeat; there is no retry of a failed firing, the next one goes ahead on schedule.

## When it stops

| Cause | What happens |
|---|---|
| The person chooses **Stop** in **Acting as you** (their Informer account), or the App calls `stop()` | Removed. The App can ask again; only the person can allow it |
| The person can no longer open the App (its share was taken away) | Informer stops it at the next firing it refuses and shows them why in **Acting as you**. Stays stopped until they allow it again |
| The person's account is disabled | Stopped the next time it's due, when Informer can't sign in as them, before the route is called. Stays stopped until they allow it again |
| The App asks for more access | Stops at the next firing; stays stopped until they review and allow it again |
| The entry leaves informer.yaml, or goes back to `runAs: owner` | Everyone's stops on that deploy; putting it back restarts them on the schedules people allowed |
| The person's account is deleted | Their automations go with it. Merging an account hands its automations to the one it joins, except one that account already holds, which keeps its own schedule. A merge can take someone past the cap |
| Anything else fails (the route errors, a license lapses, the route is gone) | Never stops it. The person's list shows a failed last run, and the next firing goes ahead |

**People who can edit the App can't pause or resume these.** `PUT /api/apps/{id}/automations/{automationId}` with a `status` answers `400` for the declaration and for each person's own. The only levers are in the deploy: removing the entry, or switching it to `runAs: owner`, which also makes the declaration itself start firing as the owner on its `interval`.

## In the dev server

`npm run dev` has no Informer to ask and no person to act as. With plugin **2.16.0+**, `__INFORMER__.automations` is a stand-in: `request()` logs what the person would be asked and allows it at once (its `automation` is only `{ name, interval, status: 'active', nextRunAt: null }`, never stopped), `list()` reads the `runAs: user` entries from informer.yaml, and `stop()` removes one. Approvals last for the browser tab. It refuses a schedule without 5 fields and warns on a plain case under the floor (`*/5 * * * *`), but only the server checks ranges and the floor. **Nothing fires**: call the route yourself to see what a firing does. Check the real sheet, its reach list and the rejection codes against a deployed App.
