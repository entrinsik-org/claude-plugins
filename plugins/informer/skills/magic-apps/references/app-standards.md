# Standards an App Builds On — Allowed Sites, App Keys, Outside Sign-ins, Cross-site Forms

> **Load this reference when:** another site must show the App inside its own pages (an LTI tool in a course page, a dashboard in a customer portal; `embedding:`, Manage › Allowed sites, `frame-ancestors`, a frame that stays blank); the App signs a token someone else checks (an LTI message, an Open Badge, a webhook it sends, an OAuth client assertion; `keys:`, `jwt.sign`, `/.well-known/jwks.json`) or checks a token another party signed (an LTI `id_token`, an OIDC token; `jwt.verify`, `jwt.decode`, the `jwt_*` codes); a sign-in leaves the App and comes back (an LTI login and launch, an OAuth-style redirect; `accounts.beginSignIn` / `accounts.finishSignIn`, `state` and `nonce`); another site posts a form to the App (`config.crossSite`, `cross_site_not_accepted`, `cross_site_platform_api`); an App-owned Integration signs its token requests with an App key (`clientAssertion`) or takes its addresses from the App's Secrets; deciding who may set an App's Secrets and Allowed sites (`app:manage`) and what the App's setup instructions say; building an LMS gateway App that does LTI 1.3.
>
> **Not in this file:** the App's own sign-up/login, OIDC issuers, "Sign in with Informer", and `public: true` / `server/public/**` basics — see `accounts-and-login.md`. The full `integrations:` field table and the deploy rules for `keys:`, `embedding:`, `clientAssertion` and `$env` addresses — see `informer-yaml.md`. The handler bag as a whole — see `server-routes.md`. Token-gated callbacks from other servers — see `webhooks.md`. Handoff links and app interfaces (opening a course App at `course@1.open`) — see `app-interfaces.md`.
>
> **Availability:** Informer **2026.2.0+** (I5-13519), all of it. Allowed sites, the published key set, `accounts.*` and `crossSite` exist only on an App served from its own origin (`platform?.originMode`); `jwt.sign` signs anywhere, but a verifier needs the key set, which only the App's origin publishes. Feature-detect `jwt` and `accounts` by presence — below 2026.2.0 neither is in the bag, so a destructured `jwt` is `undefined` — and `embedding:` with `platform?.capabilities?.embedding` (`true` for an App, `false` for a Magic Report, absent below 2026.2.0). The dev server mirrors none of it: with plugin 2.15.0+ `jwt.*` (in `server/` routes and channel handlers) and `accounts.*` (in `server/` routes) exist and throw (`jwt_failed`, `accounts_unavailable`) with a message to deploy, and `platform.capabilities.embedding` is `false`; a tool in the local agent runner gets no `jwt` (`undefined`), and with older plugins `jwt` and `accounts` are `undefined` in dev everywhere. Below 2026.2.0, see [Below 2026.2.0](#below-202620).

None of these pieces knows any one standard. An LMS gateway App does LTI 1.3 with them, and Informer itself knows nothing about LTI:

| LTI 1.3 asks for | Piece |
|---|---|
| The tool's public keys at a URL | `keys:` + `/.well-known/jwks.json` on the App's origin |
| A deep-linking reply, a placed link, a signed message | `jwt.sign` |
| The launch: an `id_token` the LMS signs | `jwt.verify` against the LMS's key set |
| The login and launch round trip | `accounts.beginSignIn` / `accounts.finishSignIn` |
| The launch form the LMS posts from its own site | `config.crossSite` on a `server/public/` route |
| Showing the tool in the course page | `embedding:` + the installer's Allowed sites |
| Grade and roster calls (OAuth client credentials with a signed assertion) | `clientAssertion` on an App-owned Integration |
| Every school's LMS at its own address | `$env.KEY` addresses on that Integration |
| Signing the learner in | the school's own sign-in bound to the App — never the LMS's word |

## Allowed sites (`embedding:`)

By default no other site may show the App in a frame. An App meant to be shown that way asks in `informer.yaml`, and **whoever installs it names the sites**, because only they know their platform's address:

```yaml
embedding:
  description: Your learning platform's address, such as https://moodle.school.edu
```

- `embedding: true` asks with no hint; `false` or no key asks nothing; any other shape fails the deploy. `description` (≤ 500 chars) is the hint over the list in **Manage › Allowed sites**.
- **The sites join `frame-ancestors`** on everything the App's own origin answers: its pages, assets, error pages and route responses. Informer's own pages — including the consent page where someone grants the App access — never take them. A change reaches every server within about ten seconds; a page already shown picks it up on its next load.
- **Each site is one whole origin**: `https://`, a host, an optional port, nothing after it (`https://moodle.school.edu`). No wildcards, no path, query or credentials. `http://` only for `localhost`, `127.0.0.1` and `*.localhost` (not `[::1]`: a frame policy can't name a bracketed IPv6 address, so it is refused). At most 20 sites, each ≤ 300 chars, saved in origin form without repeats.
- **The list belongs to the installation**, not the manifest: a redeploy leaves it as it is. **Removing `embedding:`** stops every saved site at the next deploy and keeps the list; while the App doesn't ask, sites can be removed but none added (`409`).
- **Magic Reports can't declare `embedding:`** — the deploy fails; the App must be promoted.
- **Tell the installer in the App's own setup screen or `docs.html`** to add their platform's address under Manage › Allowed sites, or its frames stay blank. A blank frame or the browser's own refusal page means the platform's address isn't on the list or doesn't match it exactly (`https://moodle.school.edu` ≠ `https://lms.school.edu`).

**API** (`inf:app-embedding`): `GET /api/apps/{id}/embedding` → `{ declared, description, origins, appOrigins, etag }` needs `app:bind`; `PUT` with `{ origins: [...] }` replaces the list and needs `app:manage`. Send the read's `etag` (body or `ETag` header) as `If-Match`: a write over a list saved since that read is a `412` that changes nothing — read again and retry. Errors: `400` (an entry that isn't a site, quoted with why; over 20; over 300 chars), `403`, `404`, `409`, `412`.

## App keys and `jwt.sign`

```yaml
keys:
  lti:
    description: Signs what the App sends to a learning platform
    algorithm: RS256        # or ES256 (P-256); RS256 (2048-bit RSA) when omitted
```

**Deploy makes the key pair.** The private half is stored encrypted on the server and **never enters the sandbox**; a handler names the key and the host signs:

```javascript
export async function POST({ jwt, env }) {
    const token = await jwt.sign('lti', { iss: env.LTI_CLIENT_ID, aud: env.LTI_ISSUER }, { expiresIn: 300 });
    return { token };
}
```

- `jwt.sign(keyName, claims, options?)` → a compact JWS string. Sets `iat` unless `claims` does, and the header's `alg`, `kid` and `typ: 'JWT'`. `options`: `expiresIn` / `notBefore` in seconds from now (`expiresIn` 1 s to a year), `header` setting `typ` and `cty` only — the key decides `alg` and `kid`. Claims ≤ 64 KB of JSON.
- **The public halves are at `/.well-known/jwks.json` on the App's origin** (`https://<label>.<apps domain>/.well-known/jwks.json`; `404` anywhere else, so path mode publishes nothing). A JWK Set (`application/jwk-set+json`): each declared key with `kid` (its RFC 7638 thumbprint), `alg`, `use: "sig"`, never a private member. No auth, `Access-Control-Allow-Origin: *` with no credentials, `Cache-Control: public, max-age=300`; `503` when the keys can't be read (verifiers retry, don't cache it). A draft's origin publishes the keys of the App it edits. Register this address with whoever checks the App's tokens.
- **Keys survive redeploys.** Dropping a key stops publishing and using it; declaring the same name again brings the same key back. Changing `algorithm` switches to a key of the new algorithm (the earlier one of that algorithm if the App had one, else a new pair).
- **Rotate by renaming** (`lti` → `lti-2026`): deploy, point `jwt.sign` at the new name, and keep both declared until every verifier has fetched the new public key.
- **A draft signs with its App's keys.** Its deploy can add a key but retires none, and refuses a changed `algorithm` with a `400` — change it on the App and deploy the App.
- Names: lowercase letter first, then lowercase letters, digits, `-`, `_`; ≤ 64 chars. A malformed block fails the deploy naming the key. Magic Reports may declare keys.

## Checking tokens others sign — `jwt.verify` / `jwt.decode`

```javascript
const keys = await context.lms_keys.request({ url: env.LTI_KEYS_URL });   // fetch the signer's key set yourself
try {
    const { header, payload } = await jwt.verify(token, { keys, issuer: env.LTI_ISSUER, audience: env.LTI_CLIENT_ID });
} catch (err) {
    if (err.code === 'jwt_expired') return { status: 401, body: { error: 'That launch has expired; open it again.' } };
    throw err;
}
```

- `jwt.verify(token, options)` → `{ header, payload }`. `options.keys` is required: a key set `{ keys: [...] }`, an array of JWKs, or one PEM public key (≤ 100 keys). Then `exp`, `nbf`, `maxAge` (seconds since `iat`), `issuer`, `audience` (string or array each). A token without `exp` is refused unless `requireExpiry: false`; `clockTolerance` defaults to 60 s, at most 600; `algorithms` narrows the accepted list.
- **Asymmetric only**: `RS256/384/512`, `PS256/384/512`, `ES256/384/512`, `EdDSA`. `none` and HMAC are refused, so a public key can never stand in for an HMAC secret — check HMAC with `crypto.verifyHmac`. A token whose header names a `kid` is checked only with that `kid`'s key from a key set or JWK array; a bare PEM key has no `kid`, so it is tried whatever `kid` the token names.
- **No network.** Fetch the key set through an Integration or dependency slot, cache it as you see fit, and fetch again when a token names a `kid` you don't have.
- `jwt.decode(token)` → `{ header, payload }` **unchecked** — only for choosing keys (`iss`, `kid`). Never trust it.
- `jwt` is in the bag of server routes, webhooks, tools (`tools/`, `mcp/`, `cli/`), channel handlers and channel actors on a deployed App. Every method is async. In dev, see [Dev server](#dev-server).

Every failure throws an `Error` with a stable `err.code`:

| `err.code` | Cause |
|---|---|
| `jwt_malformed` | Not a compact JWS of JSON objects, over 256 KB, a non-numeric time claim, or `crit` header extensions |
| `jwt_algorithm_refused` | The token's `alg` isn't accepted |
| `jwt_unknown_key` | No handed-over key can check it (none, none of that `kid` or algorithm), or `keys` missing, unreadable, or over 100 |
| `jwt_bad_signature` | Signature doesn't match |
| `jwt_expired` / `jwt_not_yet_valid` / `jwt_too_old` / `jwt_no_expiry` | Past `exp`; before `nbf`; older than `maxAge` (or no `iat`); no `exp` |
| `jwt_wrong_issuer` / `jwt_wrong_audience` | `iss` not accepted; `aud` names no accepted audience |
| `jwt_options_invalid` / `jwt_claims_invalid` | Wrong shape, or claims over 64 KB |
| `jwt_key_unknown` | `sign`: the App declares no key of that name |
| `jwt_key_unreadable` | `sign`: the server can't decrypt the key right now (a token-secret rotation, a backup restored under another secret). The key stays published. Retry; if it persists, declare a key under a new name and deploy |
| `jwt_sign_unavailable` | `sign` on a surface that signs nothing |
| `jwt_failed` | The server couldn't finish the call — retry (also every dev-server refusal) |

## An outside sign-in's state — `accounts.beginSignIn` / `accounts.finishSignIn`

For a route that sends a browser through another site and back and must know **the same browser** came back.

| Method | Returns | Notes |
|---|---|---|
| `accounts.beginSignIn({ data? })` | `{ state, nonce }` | Send both out with the sign-in. `data` (plain JSON ≤ 4 KB) comes back with them. Kept ten minutes. At most four per request. |
| `accounts.finishSignIn(state)` | `{ nonce, data }` or `null` | What `beginSignIn` kept, **once**. Check `nonce` against the one in the returned token. |

- **Bound to the browser.** `beginSignIn` sets a cookie on this response (`__Host-app_signin_…`, `HttpOnly`, `Secure`, `SameSite=None` so it rides the other site's form post back, `Partitioned` unless the request is a top-level navigation, `Sec-Fetch-Dest: document`, so a frame or a `fetch` gets it); the server keeps only its hash. `finishSignIn` claims the state atomically, and only for a request carrying that cookie, then clears it.
- **`null`, using nothing up,** for a state never begun, already finished, expired, malformed or another App's, and for any browser other than the one that began it — that browser can still finish it. So a sign-in someone completes as themselves can't be finished in another person's browser.
- **Only while answering a browser's request on the App's own origin, before the handler responds.** Not after `respond()`, not from an automation or another App's `request()`, not in path mode — those throw `accounts_no_browser`. `accounts` is in the bag of server routes and webhooks only, and a webhook delivery has no browser, so there it always throws `accounts_no_browser`.
- **Needs `https`** (or a `localhost` apps address): on a plain-http apps address the cookie can't ride another site's post, and a cross-site return finishes nothing.
- **One browser context.** A launch inside the platform's frame whose next step opens a new tab loses its state there (the partitioned cookie stays behind). Ask the platform to open the tool in a new window.
- **It signs nobody in.** Who the person is comes from the App's sign-in doors: Informer, a domain an administrator binds to the App (a school's Microsoft or Google sign-in, listed by `GET /_auth/providers` on the App's origin while the App declares `accounts:`, each with a `start` path that takes a `to` return address), or the App's own `accounts.issuers` (`accounts-and-login.md`). A domain door's `start` already has a query (`?method=…`), so append `&to=` to it, never `?to=`, or the door answers `404`. The `to` should be a page path: the Informer door lands it as the tail of the App's view URL, where an `/api/...` path reaches the API, not the page. A launch proves what the platform says; the person still signs in through a door, and the App links the two.

| `err.code` | Cause |
|---|---|
| `accounts_invalid` | `beginSignIn` given something other than `{ data }`, `data` over 4 KB or not JSON, or a fifth begin on one request |
| `accounts_no_browser` | No browser request on the App's origin to bind to (see above) |
| `accounts_unavailable` | The server couldn't finish the call (retry), or a surface without `accounts`; every dev-server refusal |

## Forms another site posts — `config.crossSite`

An App origin refuses any state-changing request whose `Origin` isn't its own; that is what keeps a signed-in person's cookie from being used by another site. A few standards post a browser form from someone else's site on purpose (an LTI login and launch, a payment provider sending the buyer back). A **`POST` handler under `server/public/`** takes those when it says so:

```javascript
// server/public/lti/launch.js  →  POST /api/public/lti/launch
export const config = { crossSite: true };
```

- **Always signed out.** `request.user` is `null` and `request.roles` `[]` whatever cookie the browser attached, and the session doesn't slide on it — a forged post can do only what a signed-out visitor can. The same route posted from the App's own pages keeps the session.
- **The form arrives as its raw string** in `request.body` (`application/x-www-form-urlencoded`) at `/api/public/<path>`; read it with `new URLSearchParams(request.body)` on **2026.2.0+**; below it the sandbox has no `URLSearchParams`, so split on `&` and `=` and decode each part (`+` is a space). A JSON body arrives parsed. The same route reached at `/api/_server/public/<path>` gets the form already parsed into an object, so a handler meant for both checks `typeof request.body === 'string'` first. **Multipart is refused** with `415` (`Server routes do not accept multipart bodies`).
- **The App must be `public: true`.** On an App that isn't, a cross-site post from a browser with no session cookie is a `401` before it reaches the route. A browser already signed in to the App does reach it, so a developer's own test passes while a real learner's first launch fails: test signed out.
- **Never a platform API.** A cross-site post to a path in the App's `access.apis` is `403` `cross_site_platform_api`, whatever cookie rides.
- **Only `POST`, only under `server/public/`.** A cross-site post to a public route without `crossSite` is `403` `cross_site_not_accepted`; a post with no `Origin` counts as a cross-site post (refused the same way, or taken signed out by a `crossSite` route), and any other method is a plain `403 Cross-origin request rejected`. `crossSite` comes from the file's own `config`, but counts only on a `POST` handler under `server/public/`: anywhere else it is ignored with a deploy warning. `anonymous` can't be claimed from `config` at all; only where the file sits decides.

Refusals are `403` with `message: 'Cross-origin request rejected'` and `data: { errorCode, method, path }`. A webhook is not the place for a browser's form: webhooks are server-to-server, token-gated, and carry no browser (`webhooks.md`).

## Integrations signed with an App key, at addresses from Secrets

An App-owned `clientCredentials` Integration can sign each token request with one of the App's keys instead of sharing a secret (LTI grade and roster services, Okta `private_key_jwt`: any provider that reads a JWKS address and the header's `kid`), and take its addresses from the App's Secrets when every customer's server is somewhere else:

```yaml
keys:
  lti: {}

env:
  LMS_API_URL:    { description: Your learning platform's address, such as https://moodle.school.edu }
  LMS_TOKEN_URL:  { description: Its token endpoint }
  LMS_CLIENT_ID:  { description: The client id your platform gave this App }

integrations:
  lms:
    authType: clientCredentials
    apiBaseUri: $env.LMS_API_URL
    tokenUri: $env.LMS_TOKEN_URL
    clientId: $env.LMS_CLIENT_ID
    clientAssertion: lti          # or { key: lti, audience: <aud other than the token URL, or $env.KEY> }
```

Each token request sends `client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer` and a fresh RFC 7523 assertion (`iss` and `sub` the client id, `aud` the token URI, a new `jti`, five minutes to live). Register the App's `/.well-known/jwks.json` with the provider. **Not Microsoft Entra certificate credentials:** Entra registers an uploaded certificate, not a key set, and wants its thumbprint (`x5t#S256`) in the assertion header, which an App key's header (`alg`, `typ`, `kid`) can't carry, so Entra answers `AADSTS700027`. Only the App's deploy (or its Secrets, for a `$env` address) changes the Integration's addresses or `clientAssertion`; a hand edit is a `400`, so the App's key never signs for an address someone else chose. Field rules and every error code (`integration_assertion_unavailable`, `integration_env_unset`, `integration_token_uri_invalid`, `jwt_key_unreadable`): `informer-yaml.md` → "Client credentials and signing in with an App key (`clientAssertion`)" and "Addresses only the installer knows".

## Who sets Secrets and Allowed sites — `app:manage`

A Secret can decide where the App's signed assertion or a credential goes, or what its code trusts (an LMS's key set, issuer and client id), and an allowed site gets the App's cookies inside its frame. So **setting either takes `app:manage`**: on an App, an Admin of the owning team with Apps: create; on a Magic Report, its Designer. Reading them takes `app:bind`.

- `PUT` / `DELETE /api/apps/{id}/environment/{key}` and `PUT /api/apps/{id}/embedding` answer `403` to a Member+, through the API, the CLI or MCP alike. Setup lists the App's Secrets to a Member+ without an editor.
- **Write the App's setup instructions for its managers**: "an Admin of the team that owns this App enters these in Manage › Secrets and Manage › Allowed sites". Don't tell every member to paste a key or an address.
- **2026.2.0+**, a breaking change: on 2026.1.x setting a Secret takes `app:bind` (Member+).

## Worked example — an LMS gateway doing LTI 1.3

One LMS per install. An administrator registers the App with the LMS from the addresses the App lists (its launch and login routes, its `/.well-known/jwks.json`), enters what the LMS gives back in Secrets, adds the LMS address under Allowed sites, and binds the school's sign-in to the App.

```yaml
public: true                     # crossSite routes need it
accounts:
  tenant: {}                     # the school's sign-in door; without accounts: no domain can be bound
embedding:
  description: Your learning platform's address, such as https://school.instructure.com
keys:
  lti: {}
env:
  LTI_ISSUER:    { description: The platform's issuer }
  LTI_CLIENT_ID: { description: The client id the platform gave this App }
  LTI_KEYS_URL:  { description: The platform's key set (JWKS) address }
integrations:
  lms_keys:                      # no sign-in: only reads the platform's public keys
    apiBaseUri: $env.LTI_KEYS_URL
```

1. **Login** (`server/public/lti/login.js`, the platform's GET or a form post; a `POST` needs `crossSite`): `const { state, nonce } = await accounts.beginSignIn({ data: { target } })`, then redirect the browser to the platform's authorization endpoint with them.
2. **Launch** — the platform posts the `id_token` form from its own site:

```javascript
// server/public/lti/launch.js
export const config = { crossSite: true };

export async function POST({ request, jwt, accounts, context, env }) {
    // jwt.verify skips iss / aud when the option is undefined: refuse rather than accept any token the platform signed
    if (!env.LTI_ISSUER || !env.LTI_CLIENT_ID) return { status: 503, body: { error: 'This tool is not set up yet.' } };
    const form = Object.fromEntries(request.body.split('&').map(p => p.split('=').map(v => decodeURIComponent(v.replace(/\+/g, ' ')))));
    const kept = await accounts.finishSignIn(form.state);          // what the login step kept, for this browser only
    const keys = await context.lms_keys.request({ url: env.LTI_KEYS_URL });
    const { payload: claims } = await jwt.verify(form.id_token, { keys, issuer: env.LTI_ISSUER, audience: env.LTI_CLIENT_ID });
    if (!kept || kept.nonce !== claims.nonce) return { status: 401, body: { error: 'Open the link again from your course.' } };
    const next = await accounts.beginSignIn({ data: { sub: claims.sub, email: claims.email || null } });
    return { status: 303, headers: { location: `/lti/finish?state=${next.state}` } };   // a page, not an /api/ path
}
```

3. **Sign the person in, then link them.** `/lti/finish` is a page of the App. It posts the state to a route outside `server/public/`, which answers a signed-out visitor `401` before the handler; on a `401` the page sends the person through a sign-in door and back to itself:

```javascript
// server/lti/link.js  →  POST /api/lti/link, signed-in only
export async function POST({ request, accounts, query }) {
    const launch = await accounts.finishSignIn(request.body.state);
    if (!launch) return { status: 400, body: { error: 'Open the link again from your course.' } };
    // request.user.id is in both shapes (an Informer viewer and an app account); username is not
    await query('INSERT INTO links (lti_sub, user_id) VALUES ($1, $2) ON CONFLICT (lti_sub) DO NOTHING', [launch.data.sub, request.user.id]);
    return { linked: true };
}
```

```javascript
// src/LtiFinish.jsx (the /lti/finish page), on load
const state = new URLSearchParams(location.search).get('state');
const res = await fetch('/api/lti/link', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ state }) });
if (res.status === 401) {
    const { providers } = await (await fetch('/_auth/providers')).json();
    const door = providers.find(p => p.kind === 'domain') ?? providers[0];   // or let the person choose
    const here = `/lti/finish?state=${encodeURIComponent(state)}`;
    location.href = `${door.start}${door.start.includes('?') ? '&' : '?'}to=${encodeURIComponent(here)}`;
} else if (res.ok) {
    location.replace('/');
}
```

4. **Replies and grades**: a deep-linking reply is `jwt.sign('lti', …)`, checked by the LMS against the App's key set; grade calls go through a `clientCredentials` Integration with `clientAssertion: lti` (above).

Register the tool to open in a new window: inside the platform's frame, a sign-in step that opens a new tab loses the launch's state.

## Dev server

`npm run dev` mirrors none of this — test on a deployed App on an origin-mode `https` server. With plugin 2.15.0+ the dev bag of `server/` routes and channel handlers carries `jwt` (`sign` / `verify` / `decode`) and, in `server/` handlers only, `accounts` (`beginSignIn` / `finishSignIn`); every method throws, `err.code` `jwt_failed` or `accounts_unavailable`, with a message to deploy. The local agent runner builds its own bag without `jwt`, so a tool sees `undefined` there. `platform.capabilities` reports `embedding: false`, `publicAccess: false` and `accounts: false`, and the dev server sends no frame policy. With older plugins `jwt` and `accounts` are `undefined` in dev, so guard with `if (!jwt) …` / `platform?.version === 'dev'` rather than letting a handler hit a `TypeError`.

## Below 2026.2.0

There is no `keys:`, `embedding:`, `jwt`, `accounts`, `crossSite`, `clientCredentials` or `$env` address on an older server, and no fallback inside the platform for showing an App in another site's frame, a published key set, or a form another site posts (the App origin refuses it). What still works:

- **Checking a signature by hand**: `crypto.verify(algorithm, data, signature, publicKey)` checks an RSA signature (`RS256`) against a PEM key on every release; split the token, `base64UrlDecode` its parts, and check `exp` / `iss` / `aud` yourself. **Not ES256:** a token's ECDSA signature is raw `r||s`, and `crypto.verify` with a PEM key expects DER, so it answers `false` for a good token. Prefer `jwt.verify` wherever the target is 2026.2.0+.
- **Signing**: only HMAC (`crypto.hmac` with a secret in `env`), for a receiver that accepts a shared secret.

Record `requires: { informer: '>=2026.2.0' }` in an App that depends on any of this.
