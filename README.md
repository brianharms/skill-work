# /work

> ## ⚠️ Before you start
>
> Your AI agent can install this skill (copy into `~/.claude/skills/work/`, then restart Claude Code to load it). A few things need **you** or your environment:
>
> - Run it **from inside the project** you want worked on. That's it — it tracks time with `date`, no permissions needed.


> Autonomous work session for Claude Code — give it a duration, it plans, builds, tracks its own progress, and uses the whole time.

## What it does

`/work` turns Claude Code into a self-directed worker for a fixed block of time. You give it a duration (`/work 2 hours`) and it does the rest: records a start timestamp, orients itself in the project, drafts a time-budgeted plan, executes it, and keeps a running logbook in `SESSION_PROGRESS.md`. It manages its own context — checkpointing and committing before compaction so a long session never loses the thread — and it enforces a "Done Gate" that prevents it from wrapping up until at least 90% of the requested time has actually elapsed. The result is a session that fills the time you asked for with real, tracked, recoverable work instead of rushing to a minimal answer.

Point it at a `TASK_MANIFEST.md` and it works through your list first, then fills any leftover time with sensible improvements. Leave the manifest out and it runs in autonomous discovery mode, finding things worth doing on its own.

## Install

`/work` is a single Claude Code skill — two markdown files, no build step, no dependencies.

Clone the repo (or download the ZIP from GitHub) and copy the skill folder into your Claude Code skills directory:

```bash
git clone https://github.com/brianharms/skill-work.git
mkdir -p ~/.claude/skills/work
cp skill-work/SKILL.md ~/.claude/skills/work/SKILL.md
cp skill-work/TASK_MANIFEST_TEMPLATE.md ~/.claude/skills/work/TASK_MANIFEST_TEMPLATE.md
```

After this, `~/.claude/skills/work/SKILL.md` exists and Claude Code will pick the skill up automatically. Invoke it by typing `/work` in any Claude Code session.

### Optional: set up a task manifest

The skill reads a `TASK_MANIFEST.md` from your **project root** as its task list. To use one, copy the bundled template into the project you want to work on and fill it in:

```bash
cp ~/.claude/skills/work/TASK_MANIFEST_TEMPLATE.md ./TASK_MANIFEST.md
```

Then edit `TASK_MANIFEST.md` — list Required Tasks (done first, in order), Stretch Tasks (if time permits), and any context, style preferences, or guardrails. If no manifest is present, `/work` runs in autonomous discovery mode instead.

## Usage

Run it from inside the project you want worked on, with a duration:

```
/work 4 hours
```

Supported duration formats:

```
/work 30 minutes
/work 1 hour
/work 1.5 hours
/work        # no argument → defaults to 4 hours
```

What happens, in order:

1. **Time tracking** — Claude runs `date +%s` to record `SESSION_START` and converts your duration to seconds.
2. **Orientation** — it reads any existing `TASK_MANIFEST.md` and `SESSION_PROGRESS.md`, explores the project structure, and identifies the stack and conventions.
3. **Planning** — it writes a new session header into `SESSION_PROGRESS.md` with a priority-ranked plan, sized so the estimated work fills the full requested duration (~12.5% orientation, ~62.5% execution, ~18.75% polish/docs/tests, ~6.25% summary).
4. **Execution** — it works in small, verifiable steps, updating `SESSION_PROGRESS.md` as tasks complete and pacing itself with periodic time checks.
5. **Compaction safety** — when context gets long, it saves progress, writes a "Context Restoration" block, commits a checkpoint (if git is available), and recovers cleanly afterward.
6. **The Done Gate** — before wrapping up, it re-checks the clock and refuses to finish until ≥90% of the requested time has elapsed; if there's time left, it goes deeper or adds complementary deliverables.
7. **Session summary** — it writes a final summary with what got done, recommended next steps, and session stats.

Everything it does is logged to `SESSION_PROGRESS.md` in the project root, so the session is auditable and any future session can pick up where it left off.

## Requirements / Dependencies

- **Claude Code CLI** — this is a Claude Code skill and runs inside it.
- **A POSIX shell with `date`** — the skill calls `date +%s` for wall-clock tracking. macOS and Linux both have this out of the box; on Windows, run under WSL or Git Bash.
- **Git (optional but recommended)** — if a git repo is present, `/work` commits checkpoints before compaction. Without git it simply skips the commit step.

The skill declares `allowed-tools: Bash, Read, Write, Edit, Glob, Grep` — no MCP servers, browser, or external binaries required. There are no companion skills or scripts to install.

## For AI coding agents

If you're an agent working **on** this skill, here's the lay of the land.

### Repo layout

```
skill-work/
├── SKILL.md                  # the skill itself — the contract Claude reads
├── TASK_MANIFEST_TEMPLATE.md # template users copy to <project>/TASK_MANIFEST.md
├── README.md
├── LICENSE                   # MIT
└── .gitignore
```

### What SKILL.md is

`SKILL.md` is the entire product. It is a single markdown file with YAML frontmatter (`name`, `description`, `user-invocable`, `argument-hint`, `allowed-tools`) followed by the session protocol prose. When a user types `/work`, Claude Code loads this file and follows it as instructions. There is no executable code — behavior lives entirely in the prose, so **edits to the protocol are edits to the product.** Treat the wording with the same care you'd give code.

### How to test changes

1. Copy your edited `SKILL.md` (and template, if changed) into `~/.claude/skills/work/`.
2. Open a Claude Code session in a throwaway project and invoke `/work 3 minutes`.
3. Verify the observable contract: it runs `date +%s` as its first action, writes a `SESSION_PROGRESS.md` with a session header and plan, and — critically — does **not** write the final summary or mark status `Complete` until ≥90% of the duration has elapsed (the Done Gate). A short duration like 3 minutes makes the gate fast to verify.

### Invariants — do not break these

- **Time tracking is the spine.** The skill must instruct Claude to capture `SESSION_START` via `date +%s` as its very first action and to recompute `elapsed = now - SESSION_START` against `DURATION_SECONDS`. Don't replace real `date` calls with estimation — the prose explicitly forbids guessing, and that's the whole point.
- **The Done Gate stays at 90%.** The `DURATION_SECONDS * 0.9` threshold and its "this is a hard gate, do not skip" framing are the mechanism that makes a `/work` session actually use the requested time. Changing or softening this changes the product's core promise.
- **Keep the filenames and locations exact.** The protocol reads/writes `TASK_MANIFEST.md` and `SESSION_PROGRESS.md` in the **project root**, and ships the manifest template as `TASK_MANIFEST_TEMPLATE.md`. The README's install steps depend on these names — keep them in sync if you rename anything.
- **Frontmatter must stay valid and minimal.** `allowed-tools` lists exactly the tools the protocol uses (`Bash, Read, Write, Edit, Glob, Grep`). Don't add tools the skill doesn't need, and don't remove `Bash` — without it there's no `date` and no git checkpoint.
- **The compaction protocol must remain recoverable.** The "Context Restoration" block + checkpoint-commit-then-compact ordering in Section 2 is what lets long sessions survive compaction. Edit its content, but preserve the save → restore → recover loop.
- **Keep the two task modes intact.** Manifest mode (Section 6, priority order: Required > Stretch > autonomous) and autonomous discovery mode (Section 1c) are both load-bearing. Don't collapse one into the other.

## License

MIT © 2026 Brian Harms / Ritual Industries — [ritual.industries](https://ritual.industries)
