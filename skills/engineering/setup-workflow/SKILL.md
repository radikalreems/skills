---
name: setup-workflow
description: Configure which agent tools this repo uses (Claude Code, Cursor, Codex), its issue tracker, triage labels, and domain docs, and record that a historical design choice lives only in an ADR. Writes those personal workflow rules to RADIKAL-AGENTS.md and points each tool at it with a local file (CLAUDE.local.md, a Cursor rule, AGENTS.override.md), leaving the repo's own AGENTS.md and CLAUDE.md untouched. Keep that config local in .git/info/exclude. Run once before the other engineering skills, and again to change a setting.
disable-model-invocation: true
---

# Setup workflow

Scaffold the per-repo configuration that the engineering skills assume:

- **Agent tools**: which of Claude Code, Cursor, and Codex work in this repo. This decides which pointer files load `RADIKAL-AGENTS.md` and which skills folder the catalog goes in.
- **Issue tracker**: where issues live (GitHub by default; local markdown is also supported out of the box)
- **Triage labels**: the strings used for the five canonical triage roles
- **Domain docs**: where `CONTEXT.md` and ADRs live, and the consumer rules for reading them
- **Current behavior**: fixed text in `RADIKAL-AGENTS.md`, in step 4.

This workflow is personal. It sits on top of whatever the repo already has. The repo's `AGENTS.md` and `CLAUDE.md` are the shared rule book for every developer: never create, edit, delete, or exclude them, except to undo an older run of this skill (step 4). This workflow's rules go in `RADIKAL-AGENTS.md`, which stays on this clone.

This is a prompt-driven skill, not a deterministic script. Explore, present what you found, confirm with the user, then write.

## Process

### 1. Explore

Look at the current repo to understand its starting state. Read whatever exists; don't assume:

- `git remote -v` and `.git/config`: is this a GitHub repo? Which one?
- The repo's own agent files at the root: `AGENTS.md`, `CLAUDE.md`, and `.claude/CLAUDE.md`. Which exist? Is each tracked by git (`git ls-files --error-unmatch`)?
- This workflow's files: `RADIKAL-AGENTS.md`, `CLAUDE.local.md`, `.cursor/rules/radikal-agents.mdc`, and `AGENTS.override.md`. Which exist, and what do they hold?
- An older run of this skill: `## Issue tracker`, `## Triage labels`, `## Domain docs`, `## Current behavior`, or a `## Comments` section whose first line is "A comment says what the code does.", in `AGENTS.md` or `CLAUDE.md`. Also `/AGENTS.md` or `/CLAUDE.md` lines in `.git/info/exclude`, and an untracked `CLAUDE.md` that holds only `@AGENTS.md`.
- `.claude/`, `.cursor/`, and `.agents/`: which exist, and which hold a `skills/radikalreems/` catalog copy
- `CONTEXT.md` and `CONTEXT-MAP.md` at the repo root
- `docs/adr/` and any `src/*/docs/adr/` directories
- `docs/agents/`: does this skill's prior output already exist? If so, read `agent-tools.md`, `issue-tracker.md`, `triage-labels.md`, and `domain.md` there. Their contents are the current settings.
- `.scratch/`: a sign that a local-markdown issue tracker convention is already in use
- Monorepo signals: a `pnpm-workspace.yaml`, a `workspaces` field in `package.json`, or a populated `packages/*` with its own `src/`. These are present only in a genuinely large multi-package repo; their absence means single-context, which is almost every repo.

### 2. Present findings and ask

Summarise what's present and what's missing. Then take the sections in order. One section, one answer, then the next.

Lead each section with the recommended answer so the user can accept it in a word. Give a one-line explainer only when the choice genuinely branches

**Re-run.** When `docs/agents/` already holds this skill's output, or exploration found an older run, this is a re-run.

- If the user said exactly what they are here to change (for example "switch the issue tracker to GitLab"), list the current setting for every other section. Ask whether to keep all of those as they are or go through every section again. On keep, take only the section they named.
- Otherwise, go through every section.

In each section you take on a re-run, open with the current setting ("Current: GitHub Issues, PRs as a request surface off") before the recommendation, so the user can see what they had before choosing again. A section left unchanged keeps its `docs/agents/` file as it is.

**Section A: Agent tools.**

Ask which tools work in this repo. Claude Code, Cursor, and Codex are supported. More than one may be picked. Recommend **Claude Code**. When a current setting exists, recommend that instead.

Each tool needs its own local pointer file to load `RADIKAL-AGENTS.md` (step 4), and reads its own skills folder:

| Tool | Pointer file | Skills folder it reads |
| --- | --- | --- |
| Claude Code | `CLAUDE.local.md` | `.claude/skills/` |
| Cursor | `.cursor/rules/radikal-agents.mdc` | `.agents/skills/`, `.cursor/skills/`, and `.claude/skills/` |
| Codex | `AGENTS.override.md` | `.agents/skills/` |

The catalog goes in `.claude/skills/radikalreems/` when Claude Code is picked. It goes in `.agents/skills/radikalreems/` when Codex is picked, or when Cursor is picked without Claude Code. Cursor finds the `.claude/` copy on its own, so Claude Code with Cursor needs only that one copy.

When more than one tool is picked, warn before going on and get a clear yes. Say that tools sharing one repo can read each other's files in ways nobody intended. When the pick is Claude Code, Cursor, and Codex together, say also that the catalog lands in both folders, so Cursor shows every catalog skill twice, and there is no clean fix for that. On no, ask again.

Record the choice in `docs/agents/agent-tools.md`:

```markdown
# Agent tools

The agent tools this repo is set up for. `setup-workflow` and `sync-rr-skills` read this file.

## Tools

- Claude Code
- Cursor

## Catalog folders

- `.claude/skills/radikalreems/`
```

List only the tools picked, and only the folders the rule above gives.

**Section B: Issue tracker.**

> Explainer: The "issue tracker" is where issues live for this repo. Skills like `to-tickets`, `triage`, and `to-spec` read from and write to it. They need to know whether to call `gh issue create`, write a markdown file under `.scratch/`, or follow some other workflow you describe. Pick the place you actually track work for this repo.

Default posture: these skills were designed for GitHub. If a `git remote` points at GitHub, propose that. If a `git remote` points at GitLab (`gitlab.com` or a self-hosted host), propose GitLab. Otherwise (or if the user prefers), offer:

- **GitHub**: issues live in the repo's GitHub Issues (uses the `gh` CLI)
- **GitLab**: issues live in the repo's GitLab Issues (uses the [`glab`](https://gitlab.com/gitlab-org/cli) CLI)
- **Local markdown**: issues live as files under `.scratch/<feature>/` in this repo (good for solo projects or repos without a remote)
- **Other** (Jira, Linear, etc.): ask the user to describe the workflow in one paragraph; the skill will record it as freeform prose

Record the choice in `docs/agents/issue-tracker.md`. The GitHub and GitLab templates carry a "PRs as a request surface" flag, defaulted **off**. Leave it off and don't raise it: a user who wants external PRs in the triage queue can flip the flag in the file later.

**Section C: Triage label vocabulary.**

Ask exactly one question:

> Do you want to keep the default triage labels? (recommended: **yes**)

The defaults are the five canonical roles, each label string equal to its name: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. On **yes**, write them as-is. Only if the user says no, usually because their tracker already uses other names (e.g. `bug:triage` for `needs-triage`), collect the overrides so `triage` applies existing labels instead of creating duplicates.

**Section D: Domain docs.** Default to **single-context** (one `CONTEXT.md` + `docs/adr/` at the repo root). This fits almost every repo; write it without asking.

Offer **multi-context** (a root `CONTEXT-MAP.md` pointing to per-context `CONTEXT.md` files) only when exploration found monorepo signals. Then confirm which layout they want.

Record the layout in `docs/agents/domain.md`.

### 3. Confirm and edit

Show the user a draft of:

- `RADIKAL-AGENTS.md` with the `## Issue tracker`, `## Triage labels`, `## Domain docs`, and `## Current behavior` sections
- The pointer file for each tool picked
- On a re-run over an older layout, each cleanup step from step 4
- The contents of `docs/agents/agent-tools.md`, `docs/agents/issue-tracker.md`, `docs/agents/domain.md`, and `docs/agents/triage-labels.md`

Let them edit before writing.

### 4. Write

**`RADIKAL-AGENTS.md`.** Create it at the repo root when it is missing. Start it with `# Radikal agent rules` and one line: "Personal workflow rules for this clone. The repo's shared rules stay in `AGENTS.md` and `CLAUDE.md`." Then the sections below. If one of them already exists there, update it in-place rather than appending a duplicate. Don't overwrite user edits to the surrounding sections.

If a `## Comments` section starts with "A comment says what the code does.", replace that section with `## Current behavior`.

`## Current behavior` is fixed text. Write it every time, from the block below.

**Pointer files.** Write one for each tool picked. When a pointer file already exists with other content, add the lines that are missing and leave the rest as it is.

Claude Code, `CLAUDE.local.md` at the repo root. Claude Code loads it after `CLAUDE.md`. It also stops Claude Code reading `AGENTS.md` on its own, so import `AGENTS.md` here when the repo has an `AGENTS.md` and neither `CLAUDE.md` nor `.claude/CLAUDE.md`:

```markdown
@AGENTS.md
@RADIKAL-AGENTS.md
```

Otherwise it holds only `@RADIKAL-AGENTS.md`. A repo `CLAUDE.md` that leaves out `AGENTS.md` made that choice for every developer; leave it.

Cursor, `.cursor/rules/radikal-agents.mdc`:

```markdown
---
description: Personal workflow rules for this clone
alwaysApply: true
---

Read `RADIKAL-AGENTS.md` at the repo root and follow it.
```

Codex, `AGENTS.override.md` at the repo root. Codex reads it in place of `AGENTS.md`, so it sends Codex back to both:

```markdown
Read `AGENTS.md` and `RADIKAL-AGENTS.md` at the repo root and follow both. `AGENTS.md` holds this repo's shared rules. `RADIKAL-AGENTS.md` holds the personal workflow.
```

When an `AGENTS.override.md` is tracked by git, the repo uses it for every developer. Leave it and tell the user Codex will not load `RADIKAL-AGENTS.md` on its own here.

On a re-run, delete the pointer file of a tool no longer picked, when it holds only what this step wrote.

**Older layout.** An older run of this skill put these sections in the repo's `AGENTS.md` or `CLAUDE.md`. Undo it before writing the pointer files, so `CLAUDE.local.md` is chosen from the repo's files as they end up. Confirm each step with the user:

1. Move `## Issue tracker`, `## Triage labels`, `## Domain docs`, and `## Current behavior` (or the old `## Comments` section) into `RADIKAL-AGENTS.md`. Remove them from `AGENTS.md` or `CLAUDE.md`.
2. Delete `AGENTS.md` when it is untracked and now empty or holds only a heading.
3. Delete `CLAUDE.md` when it is untracked and holds only `@AGENTS.md`. `CLAUDE.local.md` takes its place.
4. Remove the `/AGENTS.md` and `/CLAUDE.md` lines from `.git/info/exclude`.

The sections:

```markdown
## Issue tracker

[one-line summary of where issues are tracked]. When publishing, fetching, or blocking an issue, or writing a script for one, read `docs/agents/issue-tracker.md` and follow it.

## Triage labels

[one-line summary of the label vocabulary]. When applying or reading a triage role, read `docs/agents/triage-labels.md` and follow it.

## Domain docs

[one-line summary of layout: "single-context" or "multi-context"]. When exploring the codebase or naming a domain concept, read `docs/agents/domain.md` and follow it.

## Current behavior

Comments, documentation, and issue tracking state the behavior they describe. The only glimpse of a historical design choice is in an ADR.
```

Then write the docs files using the seed templates in this skill folder as a starting point:

- [issue-tracker-github.md](./issue-tracker-github.md): GitHub issue tracker
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md): GitLab issue tracker
- [issue-tracker-local.md](./issue-tracker-local.md): local-markdown issue tracker
- [triage-labels.md](./triage-labels.md): label mapping
- [single-domain.md](./single-domain.md): single-context domain docs
- [multi-domain.md](./multi-domain.md): multi-context domain docs

Copy the matching issue-tracker seed to `docs/agents/issue-tracker.md` and the matching domain seed to `docs/agents/domain.md`.

For "other" issue trackers, write `docs/agents/issue-tracker.md` from scratch using the user's description.

Write this workflow language into the root `CONTEXT.md`, using the format in the `domain-modeling` skill's `CONTEXT-FORMAT.md`. Create the file if it is missing. If it already has a `## Language` section, add any of these terms that are absent. Delete every `_Avoid_` line in the file. Leave every other term as it is.

```markdown
**Issue**:
A tracked problem, filed under `.scratch/issues/`.

**Feature**:
Work a human handles, filed under `.scratch/features/`.

**Issue project**:
A specific issue that already has a folder under `.scratch/issues/`.

**Feature project**:
A specific feature that already has a folder under `.scratch/features/`.

**Ticket**:
A code implementation action. One file under the issue project's `tickets/`.

**Task**:
A wayfinding map action. One file under the issue project's `tasks/`.

**Seam**:
The connection another repo meets on a surface this repo has already built. One file per other repo, under the issue project's `seams/`.
```

### 5. Keep it local

The catalog skills and every file this workflow adds stay on this clone. They do not go to the remote. Record them only in `.git/info/exclude`. Create that file when it is absent. Do not add these paths to `.gitignore`. Do not commit `.git/info/exclude`. The committed `.gitignore` stays as it is, with no new lines for this workflow.

Always:

```
/RADIKAL-AGENTS.md
CONTEXT.md
CONTEXT-MAP.md
docs/
.agents/
.scratch/
```

When Claude Code is picked, also:

```
/CLAUDE.local.md
.claude/skills/radikalreems/
.claude/skills/sync-rr-skills/
```

When Cursor is picked, also:

```
.cursor/rules/radikal-agents.mdc
```

When Codex is picked, also:

```
/AGENTS.override.md
```

`/RADIKAL-AGENTS.md` and the pointer files are from step 4. Never add the repo's `AGENTS.md` or `CLAUDE.md`. `CONTEXT.md` matches the root glossary and a context's `CONTEXT.md`. `docs/` matches `docs/agents/`, `docs/adr/`, and `src/<context>/docs/`. `.agents/` is the local skills folder for Cursor and Codex. `.claude/skills/radikalreems/` and `.claude/skills/sync-rr-skills/` are the catalog and the sync skill for Claude Code. The rest of `.claude/` stays trackable. `.scratch/` is the local issue tracker (`issues/` and `features/`).

Append a pattern only when that exact line is absent.

Done when each pattern is present once, none of these lines were added to `.gitignore`, and `git check-ignore -q --no-index` succeeds for `RADIKAL-AGENTS.md`, `CONTEXT.md`, `CONTEXT-MAP.md`, `docs/agents/issue-tracker.md`, `.agents/skills/`, `.scratch/`, and each pointer file, plus `.claude/skills/radikalreems/` when Claude Code is picked.

A path already in the index stays tracked. Exclude applies to untracked files. Name any already-tracked paths in the wrap-up and leave them in the index.

### 6. Done

Tell the user the setup is complete and which engineering skills will now read from these files. Mention they can edit `docs/agents/*.md` directly later, or re-run this skill to change one setting. Tell them the paths from step 5 are in `.git/info/exclude` only, not in `.gitignore`, and name any of those paths that were already tracked.

When the catalog is not yet in every folder under `## Catalog folders` in `docs/agents/agent-tools.md`, or a `skills/radikalreems/` copy sits in a folder not listed there, tell them to run `sync-rr-skills` to move it. Name any pointer file left in place, and any older-layout step the user declined.

Tell them `RADIKAL-AGENTS.md`, its pointer files, and the rest of step 5 exist only in this working copy. A separate git worktree needs this skill run there too.
