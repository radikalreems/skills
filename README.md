# Skills

A skill is a folder with a `SKILL.md` that tells an agent how to do one job. [`skills/`](skills/) is the full catalog, split into `engineering/` and `productivity/`.

## Catalog

### Engineering

- [`ask-radikal`](skills/engineering/ask-radikal/). Router: picks which skill or flow fits the situation.
- [`code-review`](skills/engineering/code-review/). Reviews a diff on two axes: repo standards and the originating spec.
- [`codebase-design`](skills/engineering/codebase-design/). Shared vocabulary for designing deep modules, seams, and interfaces.
- [`diagnosing-bugs`](skills/engineering/diagnosing-bugs/). Diagnosis loop for hard bugs and performance regressions.
- [`domain-modeling`](skills/engineering/domain-modeling/). Builds and sharpens the project's domain model, glossary, and ADRs.
- [`grill-with-docs`](skills/engineering/grill-with-docs/). Starts a grilling interview and writes glossary and ADRs as decisions land.
- [`implement`](skills/engineering/implement/). Implements a spec or set of tickets, using TDD at agreed seams.
- [`improve-codebase-architecture`](skills/engineering/improve-codebase-architecture/). Scans for deepening opportunities, reports them visually, then grills the one you pick.
- [`prototype`](skills/engineering/prototype/). Builds throwaway code to answer a design question, either logic or UI.
- [`research`](skills/engineering/research/). Investigates a question against primary sources and writes the findings as a Markdown file.
- [`resolving-merge-conflicts`](skills/engineering/resolving-merge-conflicts/). Resolves an in-progress git merge or rebase conflict.
- [`setup-workflow`](skills/engineering/setup-workflow/). Configures this repo's agent tools, issue tracker, triage labels, and domain docs.
- [`tdd`](skills/engineering/tdd/). Test-driven red-green loop: write a failing test, then just enough code to pass it.
- [`to-seam`](skills/engineering/to-seam/). Writes one seam file per other repo, stating the exchange this repo has already built.
- [`to-spec`](skills/engineering/to-spec/). Turns the current conversation into a spec and publishes it to the issue tracker.
- [`to-tickets`](skills/engineering/to-tickets/). Breaks a plan or spec into tracer-bullet tickets with blocking edges.
- [`triage`](skills/engineering/triage/). Moves issues through triage roles and writes agent-ready briefs.
- [`wayfinder`](skills/engineering/wayfinder/). Plans a large effort as a shared map of decision tickets on the issue tracker.
- [`wizard`](skills/engineering/wizard/). Generates an interactive bash wizard for steps only a human can take.

### Productivity

- [`grill-me`](skills/productivity/grill-me/). Starts a relentless interview to sharpen a plan. Calls `grilling`.
- [`grilling`](skills/productivity/grilling/). Runs that interview in rounds until every branch of the design is settled.
- [`handoff`](skills/productivity/handoff/). Compacts this conversation into a file another agent can pick up.
- [`teach`](skills/productivity/teach/). Teaches a topic across sessions in the current directory.
- [`to-questionnaire`](skills/productivity/to-questionnaire/). Turns a gap you cannot fill into a Markdown questionnaire for someone else.
- [`unslop`](skills/productivity/unslop/). Cuts AI tells from writing.
- [`wait-what`](skills/productivity/wait-what/). Re-pitches the last message in simpler English, using the project's vocabulary.
- [`writing-for-agents`](skills/productivity/writing-for-agents/). How to write skills, `AGENTS.md`, and other docs an agent will run.

## Installing

Claude Code is the main target. Cursor and Codex are supported too.

| Tool | Skills folder |
| --- | --- |
| Claude Code | `.claude/skills/` |
| Codex | `.agents/skills/` |
| Cursor | `.agents/skills/`, `.cursor/skills/`, and `.claude/skills/` |

### One skill

Copy that skill's folder from `skills/engineering/` or `skills/productivity/` into the project's skills folder from the table above.

### The whole catalog

Copy [`sync-rr-skills/`](sync-rr-skills/) into the project's skills folder, then run `sync-rr-skills`.

It asks which tools the project uses and records the answer in `docs/agents/agent-tools.md`. [`setup-workflow`](skills/engineering/setup-workflow/) asks the same question and writes the same file. The catalog goes to `.claude/skills/radikalreems/` when Claude Code is used, and to `.agents/skills/radikalreems/` when Codex is used, or Cursor without Claude Code. Each skill lands as its own folder there, not under `engineering/` or `productivity/`.

When this repo updates, run `sync-rr-skills` again.

### Agent instructions

This workflow is personal. It sits on top of the repo's own setup and never touches the repo's `AGENTS.md` or `CLAUDE.md`, which stay the shared rule book for every developer.

`setup-workflow` writes its rules (issue tracker, triage labels, domain docs) to `RADIKAL-AGENTS.md` and points each picked tool at it with a local file:

| Tool | Pointer file |
| --- | --- |
| Claude Code | `CLAUDE.local.md`: `@RADIKAL-AGENTS.md`, plus `@AGENTS.md` when the repo has an `AGENTS.md` but no `CLAUDE.md` |
| Cursor | `.cursor/rules/radikal-agents.mdc`, an always-applied rule |
| Codex | `AGENTS.override.md`, which sends Codex to both `AGENTS.md` and `RADIKAL-AGENTS.md` |

All of these stay out of git through `.git/info/exclude`, so they exist only in that working copy. A new git worktree needs `setup-workflow` run there too.

## Note

Picking more than one tool can have side effects, since each tool can pick up files meant for another. Both skills warn and ask before going on. The known one: Cursor reads `.claude/skills/` as well as `.agents/skills/`. With Claude Code, Cursor, and Codex all in one project, the catalog sits in both folders and Cursor shows each catalog skill twice. There is no clean fix for that.
