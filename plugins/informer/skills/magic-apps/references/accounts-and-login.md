# App Accounts, Public Serving & Login (App API v2 origins)

> **Load this reference when:** people should sign in with their organization's identity provider (Entra, Okta, Google, any SSO the tenant has set up) on the app's own page, with no Informer screens (`accounts.tenant`, `/_auth/providers`, the app's Single sign-on section, Informer users vs app accounts); reading what the identity provider or SCIM says about a person (custom user fields: department, manager, location); serving pages or routes to people who aren't signed in (`public: true`, `server/public/**`), giving the app its own sign-up/login (`accounts.issuers.local`, `/_auth/*`, password reset), OIDC sign-in (`/_auth/oidc/{name}`, Sign in with Apple's names and emails with `responseMode: form_post`), "Sign in with Informer" (`/_auth/informer`), accepting other apps' users (`accounts.accept`), reading the unified `request.user` / `request.roles`, or sending a push notification to one of the app's own accounts (`notify()` — the recipe itself is in `server-routes.md`).
>
> **Not in this file:** a sign-in that leaves the App and comes back (`accounts.beginSignIn` / `finishSignIn`), forms another site posts (`config.crossSite`), signing and checking tokens (`keys:`, `jwt`), another site showing the App in a frame (`embedding:`, Allowed sites), and the LTI 1.3 gateway example — see `app-standards.md`. Token-gated machine callbacks — see `webhooks.md`.
>
> **Availability:** Informer **2026.2.0+**, on an origin-mode server. Per-app origins themselves are 2026.1.2+; the `accounts:` manifest block, `public: true`, `server/public/**`, and the `/_auth/*` routes described here do not exist before 2026.2.0, and there is no runtime fallback: an app that must install on older servers keeps its sign-in with Informer's own session and leaves this file alone.

Everything in this file exists **only when the deployment serves apps from
per-app origins** (`app.appsBaseUrl` configured). On a per-app origin your
app is a first-class website: it can serve pages to the public, run its own
sign-up/login, and receive users from Informer, an external IdP, or other
apps — all as ONE unified principal shape.

Path-mode serving (`/api/apps/{id}/view` on the Informer origin) never
serves anonymously and has none of the `/_auth` surface.

## The one-sentence model

> Apps have **accounts**; accounts have **issuers** (`informer`, `local`,
> `oidc:<name>`, `realm:<digest>`, `app:<callerId>`); sessions bind an account to
> the app's origin as an HttpOnly cookie; role authority is per-issuer.

**Pick the door first.** For an app the organization's own people use
(employees, staff, students), connect the organization's identity provider
in the app's **Single sign-on** section: it can sign people in as **Informer users**,
so one sign-in opens every app shared with them, or as **app accounts** that
belong to this app alone (see *Your organization's sign-in* below). Reach for
`accounts.issuers.local` when the public signs up, and `oidc:<name>` only for a
provider the tenant has not set up and the app's author registers a client
with.

Whatever the door, your handlers see the same thing:

```js
request.user = {
    id,        // stable account uuid. An Informer user has one only on a request from the app's own pages on an
               // origin-mode server, so key data on username ?? id (see server-routes.md → request.user)
    issuer,    // 'informer' | 'local' | 'oidc:<name>' | 'realm:<digest>' | 'app:<callerAppId>'
    subject,   // identity at the issuer (username / email / oidc sub / caller account id)
    email, name, claims
}
// Informer viewers ADDITIONALLY keep the legacy fields:
// username, displayName, timezone — old code never breaks.
request.roles  // resolved per-issuer; see Roles below
```

## Tier 0 — public serving (no session at all)

```yaml
# informer.yaml
public: true          # host page + compiled assets serve ANONYMOUSLY
```

- Handlers under **`server/public/**`** dispatch without authentication at
  `/api/public/...` — the `/public` segment stays in the URL so anonymity is
  auditable at a glance. `request.user` is `null` for a visitor who isn't
  signed in (a signed-in visitor's request from the app's own pages keeps
  their identity, so one public route can serve both); the handler still
  runs owner-backed (workspace `query()` works). A route outside
  `server/public/` answers a signed-out visitor `401` before the handler.
- Assets are all-or-nothing: `public: true` exposes the whole compiled
  bundle. Protect DATA in your routes, not by hiding JS.
- Anonymous visitors can never reach `access.apis` platform APIs (401).
- Webhooks (`webhooks/`, token-gated) remain the machine-to-machine surface;
  public routes are the human surface.
- A **`POST` under `server/public/` with `config.crossSite: true`** takes a
  form another site posts (an LTI launch, a payment provider's return), always
  signed out whatever cookie rides; every other cross-site post to the app's routes is refused.
  See `app-standards.md`.

Being a real origin, a public app can also ship a web-app manifest, a
service worker (offline), notifications, Web Share, localStorage — the
normal web platform.

## Your organization's sign-in — `accounts.tenant` and Single sign-on

The app draws its own sign-in page; the organization's identity provider
(any realm an identity admin has set up under Settings › Identity: Entra,
Okta, Google, another OIDC or SAML provider) puts a button on it. People go
from the app to the provider and straight back, and see no Informer screen
unless Informer's own MFA applies to them or the sign-in fails (both are
Informer's pages for an Informer-users connection). The manifest names no provider: the **app declares the slot, an
admin connects the provider** in the app's **Single sign-on** section
(Manage). Never hard-code a provider, and never tell
someone this can only be set up at the tenant level.

```yaml
# informer.yaml
public: true          # required for app accounts; advised for Informer users (signed-out visitors load the sign-in page)
accounts:
  tenant: {}          # "this app has a sign-in page an admin can connect providers to"
roles:                # declare any role a route checks, and name the one new sign-ins should get
  - id: learner
    name: Learner
```

Without an `accounts` block the Single sign-on section explains that one is
needed, and nothing can be connected (the API answers 400 "This app declares
no accounts"). Without `public: true` an app-accounts connection is refused,
and an Informer-users connection is allowed with a warning that signed-out
visitors cannot load the page the buttons are on.

### Informer users or app accounts

Each connection an admin makes signs people in one of two ways. Ask the user
which they want before building; it decides what the app can do.

| | **Informer users** (the default) | **App accounts** |
|---|---|---|
| A first sign-in creates | an Informer user of the tenant, matched or created by the realm's own rules (allowed email domains, create on first sign-in) — counts as a user (a seat) | an account in this app only; no Informer user, no seat |
| `request.user` | `issuer: 'informer'`, with `username` / `displayName` | `issuer: 'realm:<digest>'`, no `username`; `subject` is the provider's `sub` (email is profile, never identity) |
| Other apps and GO | one sign-in opens every app shared with them, and GO, with no second prompt (the Informer session is set too) | this app only |
| Platform APIs (`access.apis`) | yes, as that user | never |
| Roles | the connection's default role, granted as a share on the user (so Sharing shows it); more through Sharing and teams | the connection's default role on every request, plus grants in the App accounts tab |
| What the user record carries | custom user fields from the provider and SCIM (next section), usable in `$user.*` bindings | nothing beyond the account |
| Provider methods | any redirect method of the realm: OIDC or SAML | one OIDC method of the realm |
| Setup at the provider | none: Informer's own registration is reused | an identity admin adds the realm's app accounts redirect URI once, then runs Test on the method's page |
| Refused when | the realm has no OIDC or SAML method turned on, or is set for app accounts only | the app is not `public: true` or has no apps address yet; the method is SAML, turned off, or a legacy domain's; Informer MFA is on for the method; the realm only lets in people who already exist; the button stays hidden until the provider has been seen to accept the redirect URI |
| Changing it | can switch to app accounts once, in place (the access the door gave ends); never back | changing the method means disconnecting and connecting again; accounts are never converted |

An app account's `realm:` issuer is an opaque digest of the realm, the method
and the provider behind it, not the domain's id: test
`issuer.startsWith('realm:')`, never compare it to a `domainId`. A new method
or a new provider behind the same realm makes new accounts, so the old
accounts' `id`s, and any data keyed on them or on `issuer` + `subject`, do not
carry over.

**Informer users is the right choice for an organization's own people**:
employees taking training, staff using several internal apps. The app gets a
real user, every other app shared with them works after the one sign-in, and
the provider's claims and SCIM fill the user's fields. App accounts suit an
app with an audience of its own that should not become tenant users.

How an Informer-users sign-in goes: the app's button
(`/_auth/domain/{domainId}`) → the provider → Informer's own SSO callback,
which matches or creates the user and sets the Informer session → the app's
door grants the connection's default role as a share on the user (connecting
a provider marks the app shared) → the app's origin gets its session and the
page loads. Failures along the way land on Informer's sign-in page, not the
app's.

### Building the page

1. **Who is signed in.** Add one public route and decide the page from it.
   Never decide from a data route (the owner, opened from Informer, passes
   every role check), from `/api/me` (Informer users only), or from
   `window.__INFORMER__`.

   ```javascript
   // server/public/me.js: public, so a signed-out visitor gets { user: null } instead of a 401
   export async function GET({ request }) {
       const u = request.user;
       if (!u) return { user: null, kind: 'anonymous', roles: [] };
       const kind = u.username ? 'informer' : String(u.issuer || '').startsWith('realm:') ? 'org' : 'account';
       return { user: { name: u.name || u.displayName || u.email, email: u.email }, kind, roles: request.roles };
   }
   ```

   The page has three states: signed out (the sign-in buttons), signed in
   with the role it needs (the app), and signed in without it ("Signed in as
   X, no access yet. Ask an administrator for access", with a Sign out
   button). Never show the sign-in buttons again in that last state: the
   provider signs them straight back in and it looks like a loop.
2. **The buttons.** `GET /_auth/providers` from the page's own JavaScript,
   root-relative. Never proxy it through a `server/` route: a handler's
   `fetch` reaches only Informer's API, so it would ask for
   `/api/_auth/providers`, which does not exist. It answers
   `{ providers: [...] }`. Organization providers are `kind: 'domain'`, with
   `label` (the admin's wording), `start`, and a `brand` (`entra`, `okta`,
   `google`, … for a logo) when there is one; a realm with several redirect
   methods turned on gives one entry per method. The manifest's own issuers
   appear as `kind: 'local'` / `kind: 'oidc'`. The list always ends with a
   `kind: 'informer'` entry ("Sign in with Informer"); leave it out when
   people should only ever see their organization's sign-in. There are no
   `domain` entries until a connection can sign people in, so say so on the
   page.

   ```javascript
   const res = await fetch('/_auth/providers').catch(() => null);
   if (!res || !res.ok) {
       container.textContent = 'Sign-in works when the app is opened at its own address, not in the preview.';
   } else {
       const { providers } = await res.json();
       const doors = providers.filter(p => p.kind === 'domain');
       container.replaceChildren(...doors.map(p => {
           const a = document.createElement('a');   // built, never innerHTML: label is the admin's free text
           a.className = 'provider-btn';
           a.href = p.start;
           a.textContent = p.label;
           return a;
       }));
   }
   ```

   Link each button to its `start` exactly; append `&to=<path>` to land
   somewhere other than `/`. Link the same way inside a frame (Informer's
   app viewer, a portal); providers refuse to load in frames, so the
   platform steps in. An Informer-users door shows the frame a "continue in
   a new tab" link, and the sign-in finishes in that tab. An app-accounts
   door signs the frame itself in through a popup. Never add
   `target="_blank"` yourself. Sign-in works only at the app's own address,
   not in the builder preview.
3. **Signing out** is `POST /_auth/logout` (a link or GET is a 404), then a
   navigation of your own. It ends the app's session only: the person stays
   signed in at their provider, and an Informer user stays signed in to
   Informer, so the next "Sign in" may finish without a prompt. Never send a
   signed-out visitor to the provider automatically. A 503 (app accounts)
   means the sign-in could not be ended on the server, though the cookie is
   still cleared; say so and offer to try again.
4. **Failures** of an app-accounts connection land on `/?auth_error=<code>`:
   `realm_denied`, `realm_refused`, `realm_unavailable`, `realm_rate_limited`,
   `realm_state_invalid`, `account_disabled` (manifest `oidc:<name>` issuers
   send `oidc_*` codes). Read it on load, show a plain message with a way to
   try again, and clear it with `history.replaceState`.
5. **The admin connects the provider** — you cannot, so tell the user, after
   the app is deployed (the section reads the saved app): the app's
   **Single sign-on** section in Manage → Connect provider → the realm → Informer users or App
   accounts → button label → default role. Then open the app in a private
   window to see what people will see.
6. **Checking the setup (read-only):** `GET /api/apps/{id}/domains` (the
   saved app's id, not a draft's) lists each connection's `domainId`,
   `label`, `defaultRole` and `accountMode`; an app-accounts connection also
   carries `appRedirect.confirmed` and, when it cannot sign anyone in,
   `unavailable.message` (repeat it to the user word for word); `GET /api/domains-bindable` lists the realms that can be
   connected.

## What the organization says about people — custom user fields

Department, manager, location, job title, hire date: an identity admin
keeps these on the Informer user as **custom user fields**, and the
organization's systems fill them, so an app never asks people for them or
syncs its own copy from an HR system.

- **Defining a field:** the User Fields page in administration
  (`/api/user-fields`), by name (`department`, `managerUsername`, …). Values
  are stored as lists: SCIM writes strings, and a claim or directory
  attribute keeps its own type. Define every field an app binds: a value
  under a name nobody defined is kept on the user but binds nothing.
- **At sign-in:** a realm's sign-in method maps claims to fields in its
  attribute mapping (`userFields.<name>` ← a claim), applied when the person
  signs in.
- **Before anyone signs in:** a realm's connected directory maps
  directory attributes to fields the same way, and **SCIM** provisioning
  writes the enterprise extension's attributes
  (`urn:ietf:params:scim:schemas:extension:enterprise:2.0:User`:
  `department`, `employeeNumber`, `costCenter`, `division`, …) and any
  `urn:informer:params:scim:schemas:User` attribute to the field of the same
  name. Objects and lists are skipped, so SCIM sets one value per field, and
  the enterprise extension's `manager` (an object) never lands. Send the manager as a plain string attribute
  under the Informer schema (for example `managerUsername`) instead.
  Provisioning means a new hire's user and fields exist before their first
  sign-in.

**Using them in an app:** `$user.<field>` or `$user.custom.<field>` binds the
**viewer's** values: in a Dataset slot's row filter (any-of on a multi-value
field, and no rows when the viewer has no value — see `informer-yaml.md`) and
in the row rules of the app's own Datasource (`data-security.md`). With each
row carrying the learner's manager, a manager's view is one rule: rows whose
manager column holds `$user.username`. An admin's default applies when the
person's value is blank. Only Informer users carry fields; app accounts and
visitors bind nothing.

**Reading other people's fields** is narrower. A user record carries
`userFields` only for the person themself and for a reader who may read every
user (a superuser, or `viewAllUsers` / `userManage`). For such a reader,
`GET /api/users` pages through everyone with their fields (`limit`, `start`,
`q` on names and email; there is no filter on a field's value), and
`GET /api/users/{username}` reads one. `/api/users-list` leaves fields out
for everyone. Informer raises no event when a user is
created or their fields change: `informer.access.changed` covers access only
(enabled, superuser, permissions, team memberships, shares), and only for
apps a superuser owns. An app that acts on everyone's fields (assign training to
every new hire in Sales) lists `GET /api/users` in `access.apis`, reads it
as an owner allowed to read every user, on a schedule, and treats the fields
as current as its last read.

## Local accounts — the app's own sign-up/login

```yaml
accounts:
  issuers:
    local:
      signup: open            # or 'invite' (403s /_auth/signup)
      defaultRole: member
      email:                  # password-reset mail branding (optional)
        fromName: Backstage   # display name over the TENANT's sender (SPF-safe)
        replyTo: fans@example.com
        subject: Reset your Backstage password
```

Declaring this makes these routes live **on the app's origin** (they 404
everywhere else). Your app renders its own branded pages and calls them
with ordinary same-origin `fetch` (`credentials: 'same-origin'`):

| Route | Notes |
|---|---|
| `POST /_auth/signup` `{ email, password, name? }` | 201 + session cookie; 409 duplicate; 403 when `signup: invite` |
| `POST /_auth/login` `{ email, password }` | 200 + session cookie; ONE generic 401 for every failure (no enumeration); rate-limited + lockout |
| `POST /_auth/logout` | 204, clears the cookie |
| `POST /_auth/reset` `{ email }` | ALWAYS 200; a live local account gets a platform email with `/?reset=<token>` (single-use, 30 min) — your page renders the reset form |
| `POST /_auth/reset/confirm` `{ token, password }` | burns the token, sets the password; no session — log in again |

The platform holds the credentials (bcrypt, lockout, rate limits); your app
never touches password material. Sessions are HttpOnly origin cookies with
sliding renewal — never store tokens in JS.

**Session probe pattern**: the same public `server/public/me.js` as step 1
of *Building the page* above, which answers `{ user: null }` when signed out.
Decide the page from it, never from a data route's 401.

## OIDC — an IdP the app's author registers with

For a provider the tenant has **not** set up, with a client the app's author
registers: the public signing in with a provider of the author's choosing.
These are app accounts (`issuer: 'oidc:<name>'`), never Informer users. When
the provider is the organization's own, use Single sign-on instead (above):
no per-app registration, no secret in the app, and the people can be
Informer users.

```yaml
accounts:
  issuers:
    oidc:
      college:
        discovery: https://idp.college.edu/.well-known/openid-configuration
        clientId: my-client-id
        defaultRole: member
        roleClaim: groups              # optional claim -> role mapping
        roleMap: { staff: reviewer }   # unmapped IdP groups grant NOTHING
        # clientSecretEnv: MY_SECRET   # default: OIDC_COLLEGE_CLIENT_SECRET
```

Link to **`GET /_auth/oidc/college`** (optionally `?to=/path`). The platform
runs the full authorization-code flow (state/nonce CSRF, JWKS-verified
id_token) and JIT-creates the account on first login. The client secret
lives in the app's **encrypted environment** (Environment tab / CLI), never
the manifest.

**Sign in with Apple — names and emails (2026.2.0+, I5-13810).** Apple sends
a person's name and email only as a form post from its own site, and refuses
the `name email` scopes on the plain redirect. Declare both:

```yaml
accounts:
  issuers:
    oidc:
      apple:
        discovery: https://appleid.apple.com/.well-known/openid-configuration
        clientId: com.example.signin        # the Services ID
        scope: openid name email
        responseMode: form_post             # Apple answers with POST /_auth/oidc/apple/callback
        defaultRole: member                 # Apple sends no group claim for roleClaim
```

Before anyone signs in, have all of this in place. The first sign-in is the
one that carries the name, and a sign-in refused after Apple's post loses it
for good:

- **The Return URL.** The Services ID lists
  `https://<the App's origin>/_auth/oidc/apple/callback`, exactly what the
  start sends as `redirect_uri`.
- **The client secret.** `OIDC_APPLE_CLIENT_SECRET` (or `clientSecretEnv`)
  in the App's environment is sent to Apple's token endpoint as is. Apple's
  client secret is an ES256 JWT the author signs with their Sign in with
  Apple key, valid for at most 6 months (Apple's docs: "Creating a client
  secret"). Once it lapses, every sign-in ends in
  `/?auth_error=oidc_exchange_failed` until a new one is saved.

- `responseMode: form_post` makes the start ask for `response_mode=form_post`
  and opens `POST /_auth/oidc/{name}/callback` for that issuer only (`404`
  for others). The post is exempt from the origin's `Origin` check and is
  decided by the same signed state, browser cookie, one-time claim and nonce
  as the GET. It answers `303` to the landing path.
- **Needs an `https` App origin.** The browser binding is
  `__Host-app_oidc_post_txn`, `SameSite=None`; on plain http it falls back to
  Lax, which a cross-site post never carries, so every sign-in ends in
  `oidc_state_invalid`.
- **The name:** Apple posts it (`user`, unsigned) only on a person's FIRST
  authorization of the app. It fills `request.user.name` only where neither
  the signed id_token nor the account has one, and never replaces one.
  Accounts created earlier with `scope: openid` have no name, and the switch
  gives them none, since Apple doesn't post `user` again to someone who has
  already authorized the app: keep a way to ask them for it. The email comes
  from the signed id_token. A person who picks Hide My Email gets a
  `@privaterelay.appleid.com` address, which accepts mail only from sending
  domains registered with Apple (Sign in with Apple › Email Communication).
- Apple's cancel (`user_cancelled_authorize`) comes back as
  `/?auth_error=oidc_denied`.
- A server without I5-13810 (earlier 2026.2.0 builds) drops `responseMode`
  at deploy and takes only the redirect: keep `scope: openid` there (no name
  or email), or Apple refuses the sign-in.

## Sign in with Informer

Link to **`GET /_auth/informer`** (optionally `?to=/path`). Ambient — no
manifest opt-in. It bounces through the Informer origin: a live Informer
session returns immediately with the user's identity and share-resolved
roles; otherwise Informer's login runs first. The user arrives with
`issuer: 'informer'` plus the legacy `username`/`displayName` fields.

## Federation — accept other apps' users

```yaml
accounts:
  accept:
    'app:*':                  # any app in this tenant may send its users
      defaultRole: collaborator
```

Default DENY without this. A caller app's account-viewer `fetch()` to your
routes arrives as `issuer: 'app:<callerAppId>'` with
`claims.viaApp/viaIssuer/viaSubject` for attribution. Federated principals
can call your routes only — never platform APIs — and you can disable one
person in your Users tab independently of the caller app.

## Roles

`request.roles` = the issuer's `defaultRole` (+ OIDC `roleMap` matches)
**plus** grants made in the app console's **Users tab** (each grant is an
ordinary share row on the account's principal). Gate a route with:

```js
export const config = { roles: ['vip'] };   // platform 403s before dispatch
```

An app-accounts connection's default role stands in for the issuer's, read
live, so changing it in Single sign-on changes everyone's access.

Informer viewers' roles come from Sharing (shares/teams), so the Users tab
refuses edits on `informer`-issuer rows — manage those under Sharing. An
Informer-users connection's default role is one of those shares, made when
a person signs in through it; disconnecting the provider withdraws it and
leaves every other grant.

## Notifying an account

A person signed in with a `local`, `oidc:*` or `realm:*` account turns push
notifications on in the installed app like an Informer user, and `notify()`
reaches them: `notify(request.user, …)` for whoever made the request, or the
`request.user.id ?? request.user.username` the app stored, passed back as it
is (an account always has an `id`; an Informer user sometimes has only a
`username`). The server works out whether a recipient is an account or an
Informer user, so no code branches on `issuer`. Their notifications last as
long as the sign-in that turned them on (a sign-out, a password reset or
disabling the account ends them; for a realm account so does its directory
removing the person, a change to how the realm signs people in, or a change
to the tenant's second-factor policy; signing in again and opening the
installed app restores them). See `server-routes.md` → "Using `notify()`".

## Hard limits to design around

- Account (`local`/`oidc:*`/`realm:*`/`app:*`) sessions can NEVER call
  `access.apis` platform APIs — there is no Informer user to proxy as. Your
  own routes (running owner-backed) are their entire API surface. People who
  come through an organization's provider connected for **Informer users**
  are not account sessions: they arrive as `informer`, and platform APIs work
  as them.
- `/_auth` and public serving are origin-mode only.
- POSTs to `/_auth/*` are CSRF-gated by the Origin header — same-origin
  `fetch` from your own pages passes automatically; naked server-to-server
  calls are rejected by design (use webhooks for machines). The one
  exception is a `responseMode: form_post` issuer's
  `POST /_auth/oidc/{name}/callback`, which the provider posts from its own
  site and which its signed state, browser cookie and nonce decide (above).
  The same `Origin` gate covers the app's API routes, with one opening: a
  `config.crossSite` route under `server/public/` (`app-standards.md`).
- An outside sign-in (an LTI launch, an OAuth-style redirect to another site)
  keeps its `state` and `nonce` with `accounts.beginSignIn` /
  `accounts.finishSignIn`, bound to the browser — the handler-bag `accounts`
  object, not the `accounts:` manifest block. It signs nobody in: the person
  still comes through one of the doors above. See `app-standards.md`.
