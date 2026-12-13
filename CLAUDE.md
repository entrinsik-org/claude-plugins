# CLAUDE.md

Skills for Informer development, published as one Claude Code plugin
(`plugins/informer`). Skills live under `plugins/informer/skills/<skill>/`, each
an orientation `SKILL.md` plus a `references/` library. `README.md` is the human
guide to installing, versions, and contributing; this file is the working rules.

## One branch, tagged by Informer release

Customers run a spread of Informer versions, so a feature's floor is part of
its documentation, never of a branch. Everything lives on one line: `main`,
fed by the plugin's own release branch (next section).

- Every newer feature carries the Informer release that first shipped it, in
  two places: the Feature floors table in `SKILL.md`, and the Availability
  block at the top of its reference (floor, how to feature-detect, what to do
  below it). A later addition to an existing feature carries the floor on its
  own row or sentence, bold, as `**2026.1.4+**`.
- Confirm the release from the product PR's base branch
  (`gh pr view <n> --json baseRefName` in the i5 repo) or ask. Never infer it
  from git history. If the release slips, the tag changes; nothing moves.
- Docs for a feature merged into an Informer release branch go to the open
  plugin release branch, tagged, even before the Informer release ships. Docs
  for a feature still on a product branch stay on a topic branch here, loaded
  with `claude --plugin-dir`, and merge when the product PR merges.
- `git worktree list` first. Never rewrite a branch another worktree has
  checked out.

## The plugin release branch carries the bump

Every PR used to end in its own bump of the same three version lines, so each
merge sent every other open PR back for a rebase. Now one branch holds the
bump and the PRs leave those lines alone.

- Work merges into the open release branch, `release/<plugin version>`
  (`git branch -r --no-merged origin/main --list 'origin/release/*'` after a
  fetch; `release/5.0.0` worked the same way). `main` is what customers
  install, and it moves only when a release branch merges into it.
- The release branch is cut from `origin/main` and its first commit is the
  bump, `chore(informer): <version>`. No topic branch touches a version line.
- Topic branches start from the release branch and rebase onto it, never onto
  `main`.
- The release branch reaches `main` through one PR, opened when asked and
  merged with a merge commit so the two keep one history. Fixes from its
  review land on the release branch.
- None open? Cut the next one from `origin/main`, commit the bump, and push
  it before opening a PR.
- When a release branch merges into `main`, retarget any PR still open
  against it to the next one (`gh pr edit <n> --base release/<next>`),
  rebase it there, then delete the merged branch.

## Writing a reference

- Sources, in order of trust: the product PR's `packages/docs` diff, its route
  and sandbox specs, the sandbox source for what the handler bag actually
  binds, and the demo app when one exists. Name the ticket in the commit.
- Every reference opens with the three-part header the others use: **Load this
  reference when**, **Not in this file**, **Availability**.
- Update every hook when adding or changing a reference: the `SKILL.md`
  frontmatter description, the reference index row, the Feature floors row,
  the after-bootstrap step if scaffolding changes, the overview section, the
  reference-files table, and in `server-routes.md` the bag table plus the
  sandbox-constraints bullet for any handler helper.
- The front door is paid for on every load. Overviews stay short; detail goes
  in the reference that loads on demand.
- The references use em dashes freely; match the file you are in.
- No new documentation files outside `references/` unless asked.

## Commits, bumps, and PRs

- Subjects: `docs(<skill>): <what> (I5-xxxxx)` for content,
  `chore(informer): <version>` for bumps, `chore(marketplace): <what>` for
  manifest changes. Bodies say what changed and why in a few lines.
- The bump is the release branch's first commit, never a topic branch's. It
  touches only `plugins/informer/.claude-plugin/plugin.json`,
  `plugins/informer/.codex-plugin/plugin.json`, and the stable entry's
  `version` in `.claude-plugin/marketplace.json`, which is what gates
  updates. A release branch opens as the next minor; one that will hold only
  corrections opens as a patch.
- The manifest `name` is `informer`. Claude Code namespaces skills by that
  name, so it never changes.
- PRs target the open release branch and merge with a merge commit. Only the
  release branch's own PR targets `main`.
- `.agents/plugins/marketplace.json` mirrors `.claude-plugin/marketplace.json`
  entry for entry; change both together.

## Validation

- `claude plugin validate plugins/informer`. The only accepted warning is the
  missing `author`.
- A new skill ships with its Codex link: `bash scripts/sync-codex-skills.sh`
  adds `.agents/skills/<skill>`, and `git status` should show it. Commit it
  with the skill.
- Try the skill before pushing: `claude --plugin-dir plugins/informer`, then
  ask for something the new section should answer and check the right
  reference loads. Ask once more with a target version below the floor and
  check the fallback, not the feature, comes back.
- `git grep -l '<<<<<<<' HEAD -- plugins` before any push after a rebase.

## Pushing

- If the harness denies a push, hand the exact command to the user; do not
  work around it.
- Never push to a branch checked out in another worktree.
- Never force-push a release branch; open PRs are based on it.
