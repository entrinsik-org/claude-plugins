# Skills — instructions an AI loads before a task

> **Load this reference when:** the App should teach an AI *how* its work is done, not just give it tools — "a skill", "`SKILL.md`", "`mcp/skills/`", "the assistant keeps getting our process wrong", "refunds over $500 need a second approver", "give the agent a runbook"; limiting a skill to some of the App's roles (`metadata.roles`); a deploy that fails or warns under `mcp/skills/`; how skills reach MCP clients (`skills/list`), Informer's chat (`getInstructions`) and the App's agents (`loadSkill`).
>
> **Not in this file:** writing the `mcp/` tools a skill tells the assistant to call, connecting clients, and the endpoint itself — see `mcp.md`; the agent side beyond `loadSkill` — see `agents.md`; defining the roles a skill is limited to — see the App Roles section of `SKILL.md` and `informer-yaml.md`.
>
> **Availability:** Informer **2026.2.0+** (I5-13536). Feature-detect `platform?.capabilities?.skills` in a handler or on the page: `true` on an App, `false` on a Magic Report (deploy refuses `mcp/` there), absent on older builds. **Deploy needs nothing new from the Vite plugin:** 2.14.0 already uploads every file under `mcp/` (Markdown included, less dotfiles, `node_modules` and `*.test.js`). **Older servers** take the folder and serve no skills; `mcp/` stays server-side there too, so nothing in it is ever served to a browser, but a `.js` file in a skill's folder that exports a `handler` deploys as an MCP tool. **`npm run dev` serves no skills** (plugin 2.15.0+ reports `platform.capabilities.skills: false` in dev; earlier releases omit the key, and their local agent runner also picks up a `handler` in a skill's folder as a tool), and local agent runs get no `loadSkill`: deploy to try one. Through the dev proxy, `/api/apps/<id>/mcp` reaches the deployed App, which serves the skills from its last deploy.

An App's tools say what an assistant **can** do. A skill says how **this App's** work is done: the order of steps, the approval rule, the house format. Order Desk's `mcp/` tools look up orders and post refunds; its `refunds` skill says that refunds over $500 need a second approver, go back to the original card, and end with a customer note in a set format. Without the skill the assistant guesses. With it, it follows the process every time.

## The folder

Each skill is one folder under `mcp/skills/`, named after the skill, holding a `SKILL.md` and any files it refers to:

```
mcp/
  lookup_order.js            → tool "lookup_order"
  post_refund.js             → tool "post_refund"
  skills/
    refunds/
      SKILL.md               → skill "refunds"
      references/
        note-templates.md    → read only when SKILL.md points to it
      scripts/format.js      → part of the skill, never a tool
    month-end-close/
      SKILL.md
```

```markdown
---
name: refunds
description: Refund an order the way Order Desk does, approvals and customer note included. Use before any refund.
metadata:
  roles: approver
---
# Refunds

1. Look the order up with `lookup_order`.
2. Over $500, stop and ask for a second approver.
3. Post the refund with `post_refund`, back to the original card.
4. Write the customer note from [the templates](references/note-templates.md).
```

- **`name`** must equal the folder name: 1–64 lowercase letters, digits and single hyphens (`month-end-close`, not `Month_End`).
- **`description`** (1–1024 characters) is all an assistant reads when deciding whether the skill fits the task in front of it. Say **when** to use it, not only what it covers.
- **`metadata`** maps strings to strings. `metadata.roles` is the one key Informer reads ([below](#who-sees-a-skill)).
- **Other files** cost nothing until the instructions point to them, so long references and templates belong beside `SKILL.md`, not in it. A skill holds at most 512 files and 16 MiB.
- **Nothing in a skill's folder is a tool**, so a skill can carry scripts of its own. A `.js` file that exports a `handler` **elsewhere** under `mcp/skills/` (outside every skill folder) is still a tool, named from its path like any `mcp/` tool (`mcp/skills/charge.js` → `skills_charge`), and deploy warns about it.
- **A top-level `skills/` folder is an ordinary static folder**, served like any other. Only `mcp/skills/` holds skills, and like the rest of `mcp/` it is never served from the App's web address.

Write the skill around the App's own tool names. Over MCP and in chat it arrives together with the App's `mcp/` tools, so "post the refund with `post_refund`" is read by a model that has `post_refund`. An agent has only the tools its `tools:` lists, so a skill meant for an agent names tools that agent has.

## Who sees a skill

No `metadata.roles`: everyone the App is shared with. With roles: only people who hold one of them.

```yaml
metadata:
  roles: approver, auditor    # one string, split on commas or spaces
```

The roles are the App's own (`roles:` in `informer.yaml`). A share gives a person their roles; the App's owners (Publisher and up on its team) and Superusers hold every role. A gated skill is **absent** for anyone else: not listed, and asking for it by name finds nothing, on every surface below. **Write it as one string:** a YAML list (`roles: [approver]`) is not a string value and fails the deploy.

## What deploy checks

Deploy reads every skill. These **fail** the deploy, naming the skill (`Deploy failed: mcp/skills/month-end is not a valid skill: frontmatter name "month-end-close" must match the last path segment "month-end". Fix it and redeploy.`):

- frontmatter missing or malformed, `name` not equal to the folder, `description` empty or over 1024 characters, a `compatibility` that is not a string of 1-500 characters, a `metadata` value that is not a string;
- a `SKILL.md` that is not UTF-8, or a file deploy stored no content for;
- `metadata.roles` present but naming no role (`""`, `","`): the author meant to limit the skill, so deploy refuses rather than show it to everyone;
- more than 512 files or 16 MiB in one skill, or more than 64 skills or 64 MiB of skill files in one App (`Deploy failed: mcp/skills has 65 skills, more than the 64 an app may have. Remove some and redeploy.`);
- frontmatter holding a NUL character or an unpaired surrogate in any key or value, which can't be stored.

These **warn** (in `partialFailures` under the `scanSkills` phase; the response's `skills` lists what was stored):

- a file directly under `mcp/skills/`, or a folder without a `SKILL.md`: adds no skill;
- a `.js` handler under `mcp/skills/` but outside every skill: it deploys as a tool. Move it out of `mcp/skills/` if it is one, into the skill's folder if it is a script;
- `metadata.roles` naming a role `informer.yaml` does not define. When it names **no** defined role, nobody sees the skill;
- a text file (`.md`, `.json`, …) other than `SKILL.md` that is not UTF-8: chat and agents get a one-line note naming its type and size instead of its text.

Deploy copies each skill's files aside with their digests, and every surface reads that copy. **Editing a file without redeploying changes nothing an assistant sees**; deleting a skill's folder and redeploying removes it. Skills travel with the App in a bundle export and import.

## Where skills reach

One set of skills, three surfaces, each loading them the way it loads instructions:

| Surface | How a skill arrives |
|---|---|
| **MCP clients** | The App's endpoint declares the `io.modelcontextprotocol/skills` extension and answers `skills/list` (each skill as `skill://<name>/SKILL.md`, every file with its `digest` and `size`), `skills/get`, and `resources/read` of `skill://<name>/<path>`. Both protocol revisions get them. An App with skills and no `mcp/` tools still has an MCP endpoint, serving only the skills. See `mcp.md` for testing it. |
| **Informer's chat** | When the App is attached (GO's chat, or `appIds` on a copilot's `_chat`), each skill joins the chat's topics as `<ownerId:slug>/<skill>` (`jsmith:order-desk/refunds`). The model loads it, then any file it lists, with `getInstructions`. The tools and the skills arrive together. A chat an App's page or server code starts sees the roles of whoever reached that App (a share link's, an App API key's, or the signed-in person's own). In another App it attaches through `appIds`, a person signed in as themselves (or the owner a `runAs: owner` call acts as) keeps the roles they hold there, so that App's skills gated on those roles come along; a share link, App API key, grant or app account holds none there, so only its ungated skills do. |
| **The App's agents** | Every agent gets a `loadSkill` tool and a table of the App's skills in its instructions: `loadSkill({ skill })` for `SKILL.md`, `loadSkill({ skill, file })` for a file it lists. It sees the skills the user it acts as may see. See `agents.md`. |

The App's **About** page lists, on its MCP tab, the skills the reader may load. Manage's **MCP** section lists and counts tools only; an App with skills and no tools still shows it as in use, with the endpoint address to connect (`counts.skills` in the stats API).

## Gotchas

- **A skill nobody sees:** `metadata.roles` names a role the share doesn't grant, or no role `informer.yaml` defines (the deploy warned). Owners hold every role, so test as a shared user.
- **A client still shows the old skill:** the listing is cacheable for five minutes (`ttlMs: 300000`), the same as `tools/list`. Wait it out or reconnect the client.
- **`-32603` reading a skill file** means the deployed copy no longer matches its recorded digest. Redeploy.
- **A script in a skill folder turned up in `tools/list`:** the folder has no `SKILL.md` (so it is not a skill and its `.js` handlers are tools), or the server is older than 2026.2.0.
