# App Documentation (`docs.html`)

> **Load this reference when:** adding in-gallery documentation to an app — `docs.html` in `public/`, the in-app `?` help button pattern, structure/style guidance, or the `README.md` fallback; or linking the App to its **About this app** page (`/_app`), Help & support or Manage — `__INFORMER__.meta.open()`, `__INFORMER__.links()`, the `meta:` block in `informer.yaml`.
>
> **Not in this file:** the app's `favicon.svg` gallery icon — see SKILL.md "App Icon". Widget documentation (each widget is self-contained) — see `widgets.md`.
>
> **Availability:** `docs.html`, its gallery badge, the `README.md` fallback and the help button's modal work on every release, in path mode and on an App's own origin. **About this app** (`/_app`), the `meta:` block and `__INFORMER__.links()` / `meta.open()` / `meta.hotkey()` are **2026.2.0+** (I5-13086, I5-13782) and origin mode only: detect `typeof window.__INFORMER__?.links === 'function'`, which is false in path mode, in a widget, under `npm run dev` and below 2026.2.0. Where it is false, or `links()` has no `docs` item for this viewer, the help button opens the modal.

Apps can include documentation that's accessible directly from the app gallery. Place a `docs.html` file in your `public/` directory — it's deployed to the library root alongside `favicon.svg` and `informer.yaml`.

**Priority:** `docs.html` > `README.md`. If both exist, `docs.html` is used. `README.md` is the fallback for quick-and-simple docs (rendered as markdown in a dialog).

## Gallery Integration

When an app has documentation, a small book icon badge appears on the app card in the gallery. Clicking the badge opens the docs in a dialog without launching the app — great for usage guides, data dictionaries, onboarding flows, or release notes.

## In-App Help Button

Since apps run in a chromeless window (no browser toolbar), consider adding a `?` help button in the top-right corner of your app that opens the documentation inline. This gives users quick access to help without leaving the app.

```javascript
// A help button that opens docs.html in a modal
const helpBtn = document.createElement('button');
helpBtn.textContent = '?';
Object.assign(helpBtn.style, {
    position: 'fixed', top: '12px', right: '12px', zIndex: '9999',
    width: '32px', height: '32px', borderRadius: '50%',
    border: 'none', cursor: 'pointer',
    background: 'rgba(128,128,128,0.15)', color: 'inherit',
    fontSize: '16px', fontWeight: '600',
    backdropFilter: 'blur(8px)',
    transition: 'background 0.15s ease',
});
helpBtn.addEventListener('mouseenter', () => helpBtn.style.background = 'rgba(128,128,128,0.25)');
helpBtn.addEventListener('mouseleave', () => helpBtn.style.background = 'rgba(128,128,128,0.15)');

// Runs inside the frame: a #section link scrolls the docs instead of loading the App's page there
const JUMP_LINKS = `<script>
document.addEventListener('click', e => {
    const a = e.target.closest('a[href^="#"]');
    if (!a) return;
    e.preventDefault();
    document.getElementById(decodeURIComponent(a.hash.slice(1)))?.scrollIntoView();
});
<\/script>`;

async function openDocsModal() {
    // fetch, not frame.src: on an App's own origin a page load in a frame returns the App itself
    const r = await fetch('docs.html').catch(() => null);
    if (!r?.ok) return; // no docs.html, or offline: open nothing rather than frame an error page

    // Open docs.html in a centered modal iframe
    const overlay = document.createElement('div');
    Object.assign(overlay.style, {
        position: 'fixed', inset: '0', zIndex: '10000',
        background: 'rgba(0,0,0,0.5)', display: 'flex',
        alignItems: 'center', justifyContent: 'center',
    });
    overlay.addEventListener('click', (e) => { if (e.target === overlay) overlay.remove(); });

    const frame = document.createElement('iframe');
    frame.title = 'Documentation';
    frame.srcdoc = (await r.text()) + JUMP_LINKS;
    Object.assign(frame.style, {
        width: '90vw', maxWidth: '900px', height: '80vh',
        border: 'none', borderRadius: '12px',
        boxShadow: '0 24px 80px rgba(0,0,0,0.3)',
    });
    overlay.appendChild(frame);
    document.body.appendChild(overlay);
}
helpBtn.addEventListener('click', openDocsModal); // the next section swaps in About this app where it has docs for this viewer
document.body.appendChild(helpBtn);
```

The modal fetches `docs.html` and hands it to the frame as `srcdoc`. On an App's own origin (origin mode, 2026.1.2+), every page load, a frame's included, returns the App's own page; a `fetch()` gets the file. Path mode serves the file either way. A `srcdoc` frame runs under the App page's security policy, which allows the inline styles and scripts recommended below, and resolves relative URLs against the App's page: keep `docs.html` self-contained, and `JUMP_LINKS` keeps its `#section` links inside the docs.

## About this app, Help & support and Manage — **2026.2.0+**

On a server that gives each App its own web address (origin mode), the platform's page for the App is **About this app** at `/_app`: `docs.html` as its Guide tab, the API reference, MCP tools, CLI commands, versions and support, with Help & support, Manage, Open in Informer, Install and Sign out beside the App's name. Nothing on the App's own page leads there except a key (Alt+Shift+I by default), so an App that wants Help, About or Manage links draws them in its own header:

```javascript
const informer = window.__INFORMER__;
// Only on the App's own origin: absent in path mode, in a widget, under `npm run dev`, and below 2026.2.0
const hasAbout = typeof informer?.links === 'function';
if (hasAbout) {
    informer.links().then(({ groups }) => {                   // GET /_app/menu, for whoever is looking
        // The modal stays the default: /_app has docs only for an Informer user, and only when the App has something there
        if (groups.some(g => g.items.some(i => i.id === 'docs'))) {
            helpBtn.removeEventListener('click', openDocsModal);
            // Tabs: guide | api | mcp | cli | versions | support
            helpBtn.addEventListener('click', () => informer.meta.open('guide'));
        }
        for (const group of groups) renderGroup(group.label, group.items);
    }).catch(() => {});                                       // a failed read keeps the modal
}
```

- `meta.open(tab)` opens `/_app` in one window per App (`informer-app-about:<appId>`), so a second click brings it forward. A blocked popup sends the App's own window there instead. A tab this viewer doesn't have opens the first one, so a Help link takes the `support` item below rather than `meta.open('support')`: an App that sets `meta.support` has no Support tab.
- `links()` fetches `/_app/menu` once; a failed fetch rejects and the next call tries again. Each item is `{ id, label, href }` plus `window` / `windowName` (open in a window of its own), `external` (leaves the App's origin) and `action` / `method` (`signout` is a `POST` to `href`; `install` opens the install page). `labels` (`about`, `docs`, `signedInAs`) is in the viewer's language; `signedInAs` is `null` with no viewer or no name. `app` is `null` for an App account (an App with its own sign-in) and for someone with no session, so guard any read of `app.name`.
- The server leaves out what this viewer can't use, so render the items as they come, or pick one by `id` and hide your link when it is missing. An App account gets only `signout`, and someone with no session only `signin`. For an Informer user who can see the App (a share link's visitor too):

  | `id` | Present when |
  |---|---|
  | `manage`, `database` | they can manage the App (`database` for an App with a database of its own); both open on Informer's own origin |
  | `docs` | the App has something to show on `/_app`: `docs.html` or `meta.docs`, an API, MCP tools or CLI commands. Its `href` is `/_app` |
  | `support` | `meta.support` is set (`external`), or a Marketplace install has the Support tab (`/_app#support`; not for a share link's visitor, and only while the tenant's Marketplace is on) |
  | `keys` | they can reach the App's API keys |
  | `openInInformer`, `install`, `signout` | always |
- `meta.hotkey()` is the key as this OS spells it (`⌥⇧I` on a Mac), `null` when the manifest turns it off.

The `meta:` block in `informer.yaml` fills them in. A value of the wrong shape is dropped at deploy without failing it:

```yaml
meta:
  docs: https://example.com/guide     # http(s): the Guide tab links here when the docs live elsewhere
  support: mailto:help@example.com    # http(s) or mailto: Help & support beside the name on /_app (on a Marketplace install, in place of its Support tab), in links(), and the installed app's shortcut
  hotkey: mod+shift+h                 # or false / off / none; then link to meta.open() from the App's own UI
```

Without `support`, a Marketplace install's Help & support is `/_app`'s Support tab, which files tickets with the publisher; a locally built App has none. Where `links()` is missing (path mode, `npm run dev`, below 2026.2.0) or has no `docs` item, the help button opens the modal above. That covers an App account and someone with no session, whom `/_app` shows only a notice, and an App with nothing to show there.

## Writing Great `docs.html`

Since `docs.html` is a full HTML page, you have complete creative control. Make it engaging and visually match the app's design. A good docs page should feel like part of the app, not an afterthought.

**Structure:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>App Name — Documentation</title>
    <style>
        /* Match your app's design system */
    </style>
</head>
<body>
    <header>
        <h1>App Name</h1>
        <p class="subtitle">What it does in one line</p>
    </header>

    <nav>
        <!-- Quick jump links for longer docs -->
    </nav>

    <main>
        <section id="getting-started">...</section>
        <section id="features">...</section>
        <section id="data-dictionary">...</section>
    </main>
</body>
</html>
```

**Best practices:**

- **Self-contained** — inline all styles. No external CSS/JS dependencies (the file is served from the library root)
- **Responsive** — the docs dialog can be narrow on mobile. Use fluid widths
- **Theme-aware** — respect `prefers-color-scheme` so docs look good in both light and dark mode:
  ```css
  :root { --bg: #fff; --text: #1a1a1a; --muted: #666; --border: #e5e5e5; --accent: #2563eb; }
  @media (prefers-color-scheme: dark) {
      :root { --bg: #1a1a2e; --text: #e0e0e0; --muted: #999; --border: #333; --accent: #60a5fa; }
  }
  body { background: var(--bg); color: var(--text); }
  ```
- **Include visuals** — screenshots, diagrams, or annotated UI mockups help users understand at a glance. Use inline SVG or base64 images to stay self-contained
- **Data dictionary** — if your app works with specific fields/columns, include a table explaining what each one means
- **Keyboard shortcuts** — if your app has any, list them in a clean table
- **Version/changelog** — a brief "What's New" section helps returning users

## `README.md` Fallback

For simpler docs, place a `README.md` in `public/`. It's rendered as markdown in the gallery dialog. Good for quick descriptions, but `docs.html` is preferred for anything with structure or style.

## Project Structure with Docs

```
my-app/
  public/
    favicon.svg           ← App icon
    docs.html             ← App documentation (preferred)
  migrations/
    001-create-tables.sql
  server/
    orders/index.js
  src/
    main.js
  informer.yaml
  index.html
  package.json
```
