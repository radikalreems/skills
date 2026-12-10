---
name: sync-rr-skills
description: Install or refresh the radikalreems catalog in this project, in the skills folder of each agent tool the project uses (Claude Code, Cursor, Codex).
disable-model-invocation: true
---

# Sync rr skills

## What this writes

```
<project>/
├── .git/info/exclude                  # local patterns, never committed
├── docs/agents/agent-tools.md         # which tools, which catalog folders
├── .claude/                           # when Claude Code is used
│   └── skills/
│       ├── sync-rr-skills/            # this skill
│       └── radikalreems/              # from GitHub
│           └── unslop/
│               └── SKILL.md
└── .agents/                           # when Codex is used, or Cursor without Claude Code
    └── skills/
        ├── sync-rr-skills/            # this skill
        ├── my-project-skill/          # yours, stays on this clone
        └── radikalreems/              # from GitHub
```

The catalog folders come from `docs/agents/agent-tools.md`, which `setup-workflow` also writes and reads. Project-only skills stay outside `radikalreems/`. The committed `.gitignore` stays as it is.

The script shallow-clones `https://github.com/radikalreems/skills` into a temp dir, finds each skill folder under `skills/` (including `engineering/` and `productivity/`), and copies those folders into each catalog folder it is given. Category wrappers stay out. README and the rest of the repo stay out.

The catalog updates only when this skill runs.

## Prerequisites

- `git` on PATH
- `bash` (Git Bash on Windows)
- Network to `https://github.com/radikalreems/skills.git`
- `rsync` preferred; the script falls back to `cp`

## Steps

Check, then write. Publish only into the catalog folders from step 2. Leave every other folder under `.agents/skills/` and `.claude/skills/` as it is.

Run the asset script. Do not rewrite it.

### 1. Locate the target root

The target is this workspace's root. `$SKILL_DIR` is this skill's folder: `$TARGET/.claude/skills/sync-rr-skills` or `$TARGET/.agents/skills/sync-rr-skills`.

Done when `TARGET` is the workspace root and `$SKILL_DIR/assets/sync-radikalreems-skills.sh` exists.

### 2. Pick the catalog folders

Read the `## Catalog folders` list in `$TARGET/docs/agents/agent-tools.md`.

When that file is missing, ask which agent tools work in this repo: Claude Code, Cursor, Codex. More than one may be picked. Recommend **Claude Code**.

- Claude Code picked: `.claude/skills/radikalreems/`
- Codex picked, or Cursor picked without Claude Code: `.agents/skills/radikalreems/`

Cursor reads `.claude/skills/` as well as `.agents/skills/`. When more than one tool is picked, warn that tools sharing one repo can read each other's files in ways nobody intended, and get a clear yes. When the pick is Claude Code, Cursor, and Codex together, say also that Cursor will show every catalog skill twice, and there is no clean fix for that. On no, ask again.

Write the answer to `docs/agents/agent-tools.md`:

```markdown
# Agent tools

The agent tools this repo is set up for. `setup-workflow` and `sync-rr-skills` read this file.

## Tools

- Claude Code

## Catalog folders

- `.claude/skills/radikalreems/`
```

When this skill is not already in a picked tool's skills folder (`.claude/skills/sync-rr-skills/` for Claude Code), copy `$SKILL_DIR` there so the next refresh can run from that tool.

Done when the catalog folders are known and `docs/agents/agent-tools.md` lists them.

### 3. Keep the catalog local

Append any missing pattern to `$TARGET/.git/info/exclude`. Create that file when it is absent. The committed `.gitignore` stays as it is.

Always:

```
docs/agents/agent-tools.md
```

When `.agents/skills/radikalreems/` is a catalog folder, or this skill sits in `.agents/skills/`:

```
.agents/
```

When `.claude/skills/radikalreems/` is a catalog folder:

```
.claude/skills/radikalreems/
.claude/skills/sync-rr-skills/
```

A parent pattern that already covers a path counts as present. `setup-workflow` may already have written `docs/` and `.agents/`. The rest of `.claude/` stays trackable.

Done when `git check-ignore -q --no-index` succeeds for `docs/agents/agent-tools.md` and each catalog folder, and `.gitignore` has no line for these paths.

### 4. Sync the catalog

From `$TARGET`, with stderr visible, pass each catalog folder from step 2:

```
bash "$SKILL_DIR/assets/sync-radikalreems-skills.sh" .claude/skills/radikalreems
```

The script tracks `main` unless `RADIKALREEMS_SKILLS_REF` is set in this shell to a branch or tag.

A non-zero exit means the fetch failed or an argument was refused. Skill folders already under a catalog folder stay on disk. Report the stderr reason.

Done when each catalog folder contains catalog skill folders (for example `unslop/`), or the failure has been reported.

### 5. Remove a stale copy

A `radikalreems/` folder under `.claude/skills/` or `.agents/skills/` that is not a catalog folder is left from an earlier tool choice. Under Cursor it shows every catalog skill twice. Name it and ask before deleting it. Delete only that `radikalreems/` folder, and its line in `.git/info/exclude` when it has one.

Done when every stale copy is deleted or the user chose to keep it.

### 6. Verify

- `ls` on each catalog folder lists only catalog skill folders (no `.src`, no README), the same set in each
- `git check-ignore -q --no-index` succeeds for each catalog folder
- `git status` does not stage the catalog folders
- Name collisions: folder names that exist both as `<skills folder>/<name>/` and `<skills folder>/radikalreems/<name>/`, under `.claude/skills/` or `.agents/skills/`. Mention them in the wrap-up. Leave both folders as they are.

Done when every check has a recorded result.

## Wrap-up for the user

Tell the user, in this order:

1. Which catalog folders were written, and any stale copy deleted or kept.
2. Reload so the agent picks up the skills. Claude Code and Codex read the catalog folders on the next session. In Cursor, Command Palette is Ctrl+Shift+P (Cmd+Shift+P on Mac). Run **Developer: Reload Window**. Then check **Customize → Skills** for catalog skills such as `unslop`.
3. The catalog stays as this run left it. Run this skill again to refresh from GitHub. To change tools, edit `docs/agents/agent-tools.md` or run `setup-workflow`, then run this skill.
4. To pin a branch or tag for a run, set `RADIKALREEMS_SKILLS_REF` in the same shell that runs the script.
5. Name collisions from step 6, if any.
6. Uninstall:
   - Delete each catalog folder
   - Remove the lines step 3 added from `.git/info/exclude`
   - Delete `sync-rr-skills/` from each skills folder if they no longer want the skill
   - Start a new session, or reload the window in Cursor
