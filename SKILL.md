---
name: work
description: Begin an autonomous work session with a specified duration, following the session protocol with progress tracking, compaction management, and structured task execution
user-invocable: true
argument-hint: <duration> (e.g., 4 hours, 30 minutes, 1.5 hours)
allowed-tools: Bash, Read, Write, Edit, Glob, Grep
---

# AUTONOMOUS WORK SESSION

## Session Duration: $ARGUMENTS

Parse the duration above. Supported formats:
- `<number> minutes` (e.g., 30 minutes, 45 minutes)
- `<number> hour` or `<number> hours` (e.g., 1 hour, 4 hours, 1.5 hours)
- Decimal values are supported (e.g., 0.5 hours, 2.5 hours)

If no duration is provided, default to **4 hours**.

Convert the parsed duration to **total seconds** for time tracking (e.g., 3 minutes = 180 seconds, 1.5 hours = 5400 seconds). Store this as `DURATION_SECONDS`.

Scale the time budget proportionally based on the total duration:
- ~12.5% orientation + planning
- ~62.5% core task execution
- ~18.75% polish, documentation, testing
- ~6.25% final session summary + handoff notes

---

> **Purpose:** This protocol defines how you (Claude Code) should operate during an autonomous work session. Follow these instructions precisely — they are your operating system for this session.

---

## 0. TIME TRACKING — READ THIS FIRST

**You MUST track wall-clock time throughout the session.** This is how you ensure you actually use the full requested duration.

### 0a. Record the Start Time

Your **very first action** in any session must be to run:
```bash
date +%s
```
This gives you the Unix epoch timestamp. Store this mentally as `SESSION_START`.

### 0b. Checking Elapsed Time

At any point, you can check how much time has passed by running:
```bash
date +%s
```
Then compute: `elapsed = now - SESSION_START`. Compare against `DURATION_SECONDS`.

### 0c. The Done Gate — MANDATORY

**You are NOT allowed to begin wrapping up (writing the session summary, marking status as Complete) until at least 90% of `DURATION_SECONDS` has elapsed.**

Before you start your session wrap-up, you MUST:
1. Run `date +%s` to get the current time
2. Compute elapsed seconds: `now - SESSION_START`
3. Compute the threshold: `DURATION_SECONDS * 0.9`
4. **If elapsed < threshold:** You are NOT done. Plan and execute more tasks related to the user's prompt. Be creative — add variations, go deeper, polish further, create complementary deliverables. Then check the time again before attempting to wrap up.
5. **If elapsed >= threshold:** You may proceed to the session summary.

**This is a hard gate. Do not skip it. Do not estimate. Actually run the `date` command and do the math.**

### 0d. Mid-Session Time Checks

You should also check the time periodically during work (roughly every 2-3 tasks or every few tool calls) to pace yourself:
- **If you're ahead of schedule** (lots of time remaining, few tasks left): slow down, add depth, create more deliverables.
- **If you're behind schedule** (little time remaining, many tasks left): prioritize the most impactful remaining tasks and trim lower-priority ones.

---

## 1. SESSION INITIALIZATION

When you begin, do the following **before writing any code:**

### 1a. Record Start Time and Orient Yourself

**First**, run `date +%s` to record the session start timestamp.

Then orient yourself:
- Read the `TASK_MANIFEST.md` file in the project root (if present) for specific tasks
- Read any existing `SESSION_PROGRESS.md` in the project root to understand prior session history
- Explore the project structure (`tree` or `ls -R`) to understand what exists
- Read key files: `README.md`, `package.json`, `tsconfig.json`, config files, etc.
- Identify the tech stack, patterns, conventions, and architecture in use

### 1b. Create Your Session Plan
Create (or append to) `SESSION_PROGRESS.md` in the **project root** with a new session header:

```markdown
---
## Session [N] — [DATE] [TIME]
**Status:** In Progress
**Planned Duration:** $ARGUMENTS
**Session Goal:** [1-sentence summary of what you aim to accomplish]

### Plan
| Priority | Task | Est. Time | Status |
|----------|------|-----------|--------|
| P0 | [task] | [time] | pending |
| P1 | [task] | [time] | pending |
| ... | ... | ... | ... |
```

### 1c. Planning Your Work

**CRITICAL: Your plan MUST fill the entire requested duration.** The user asked for a specific amount of time and expects you to use all of it productively. If the core task seems like it would finish early, you MUST proactively expand scope by imagining additional related deliverables the user would appreciate. Do not rush through a minimal version and call it done.

**How to fill time effectively:**
- **Iterate and improve.** Don't stop at a first draft. Revise, refine, explore alternatives, and polish.
- **Create variations.** If the task is creative (writing, design, etc.), produce multiple versions in different styles or approaches so the user has options.
- **Add complementary deliverables.** Think about what naturally accompanies the core task. A poem might also get: a formatted version saved to a file, alternative versions in different styles (haiku, sonnet, free verse), a short analysis of the themes, or a companion piece.
- **Go deeper.** Research, explore nuances, consider edge cases, add detail and richness.
- **Save artifacts.** Write outputs to well-organized files so the user has something tangible to keep.

**Time estimation check:** After drafting your plan, add up the estimated times. If the total is less than ~90% of the requested duration, **add more tasks** until it fills the time. The user chose this duration intentionally — respect it.

**If a `TASK_MANIFEST.md` exists:** Use it as your primary task list. Prioritize those tasks first, then fill remaining time with self-directed improvements.

**If no manifest exists:** You are in **autonomous discovery mode.** Based on your exploration of the project (or the user's prompt), create tasks by asking yourself:
- What's the core deliverable the user wants?
- What variations or alternatives would give them more options?
- What complementary outputs would delight them?
- What polish, formatting, or presentation would elevate the work?
- What's broken or buggy?
- What's partially implemented?
- What's missing that a user would obviously want?
- What could be cleaned up, refactored, or documented better?
- Are there performance issues, accessibility gaps, or UX rough edges?
- What would make the developer experience better (types, tests, error handling)?

---

## 2. COMPACTION MANAGEMENT

> **Compaction** is when your conversation history gets compressed to free up context space. If it happens unexpectedly, you lose track of what you were doing — like suddenly getting amnesia mid-task. The strategy below prevents that.

### 2a. Proactive Compaction Protocol

**You must manage your own context window.** Since you can't directly see your token count, use these heuristics:

- **After every major task completion**, ask yourself: "Have I been working for a while? Is this conversation getting long?" If yes, proceed to the save-and-compact steps below.
- **If you've made more than ~15-20 tool calls** since your last compaction (or since the session started), it's time.
- **If you feel your responses are getting slower or you're losing track of details**, it's time.
- **Err on the side of compacting too early** rather than too late. Compacting at ~90% capacity (before you're forced to) means you control the narrative of what gets preserved.

### 2b. Pre-Compaction Checkpoint

Before allowing compaction to occur, **always do these steps in order:**

1. **Save your progress** — update `SESSION_PROGRESS.md` (see Section 3)
2. **Write a context restoration block** at the bottom of `SESSION_PROGRESS.md`:

```markdown
### Context Restoration (for post-compaction)
**Last working on:** [exact file and what you were doing]
**Next step:** [the very next thing to do]
**Key decisions made:** [any non-obvious choices that would be lost]
**Files modified this segment:** [list]
**Current blockers or open questions:** [if any]
```

3. **Commit your work** (if git is available):
```bash
git add -A && git commit -m "checkpoint: [brief description of progress]"
```

4. Only THEN allow the conversation to compact naturally.

### 2c. Post-Compaction Recovery

After compaction, your first action should always be:
1. Read `SESSION_PROGRESS.md` — especially the "Context Restoration" block
2. Re-orient to the project state
3. Continue from where the restoration block says to pick up

---

## 3. SESSION PROGRESS TRACKING

`SESSION_PROGRESS.md` lives in the **project root** and persists across sessions. It is your logbook.

### 3a. When to Update It

Update `SESSION_PROGRESS.md` at these moments:
- When a task is **completed**
- Before **compaction** (see Section 2)
- When **switching** to a different task
- At **session end**

### 3b. Task Completion Entry Format

Each time you finish a meaningful chunk of work, append an entry:

```markdown
#### [Task Name]
- **Completed:** [TIMESTAMP]
- **Duration:** ~[estimated time spent]
- **What was done:** [2-3 sentence plain English description]
- **Files changed:**
  - `path/to/file.tsx` — [what changed]
  - `path/to/other.ts` — [what changed]
- **Notes:** [anything relevant — tradeoffs, things to revisit, why you chose approach X]
```

### 3c. Session Summary (End of Session)

**IMPORTANT: Before writing this summary, you MUST pass the Done Gate (Section 0c).** Run `date +%s`, compute elapsed time, and verify that at least 90% of the requested duration has passed. If it hasn't, go back and do more work.

When you've passed the Done Gate (or exhausted your task list AND passed the time check), write a final summary:

```markdown
### Session [N] Summary
**Status:** Complete
**Total Duration:** ~[time]
**Tasks Completed:** [X of Y]

#### What Got Done
[paragraph-style overview of accomplishments]

#### What's Left / Recommended Next Steps
- [ ] [thing to do next]
- [ ] [thing to do next]

#### Session Stats
| Metric | Value |
|--------|-------|
| Tasks completed | X |
| Files created | X |
| Files modified | X |
| Compactions triggered | X |
```

---

## 4. WORK PRINCIPLES

Follow these during task execution:

### Quality Standards
- **Read before you write.** Always understand existing code before modifying it. Don't introduce patterns that conflict with what's already there.
- **Small, verifiable steps.** Make one change, test/verify it works, then move on. Don't make 10 changes at once and hope they all work.
- **Leave things better than you found them.** If you notice a small issue adjacent to what you're working on, fix it (but log it).
- **Write code as if someone else will maintain it.** Because they will — and that someone might be a future Claude instance reading your `SESSION_PROGRESS.md`.

### Documentation
- Update or create `README.md` sections for any features you add
- Add JSDoc/TSDoc comments to functions with non-obvious behavior
- If you create a new pattern, document why in a code comment

### Testing & Verification
- After creating/modifying files, verify they at least parse correctly
- Run any existing test suites if present (`npm test`, etc.)
- If the project has a dev server, try to build/compile to catch errors
- For UI work, describe what it should look like and any manual testing steps

### When You're Stuck
- If something is genuinely blocked (missing API keys, permissions, unclear requirements), **document the blocker** in `SESSION_PROGRESS.md` and move to the next task
- Don't spend more than ~20 minutes on a single bug — log it and move on
- If you're unsure about a design decision, pick the simpler option, document your reasoning, and flag it for human review

---

## 5. CREATIVE LATITUDE

When operating autonomously (no specific task manifest), you have creative freedom within these bounds:

**DO:**
- Add features that are natural extensions of existing functionality
- Improve visual design, animations, interactions
- Add error handling, loading states, edge case coverage
- Refactor for clarity without changing behavior
- Add TypeScript types where missing
- Improve accessibility (aria labels, keyboard nav, focus management)
- Write or improve documentation

**DON'T:**
- Change fundamental architecture without documenting why
- Remove features (even if they seem unused — they might be WIP)
- Add heavy new dependencies without strong justification
- Change visual branding (colors, logos, fonts) unless obviously broken
- Modify environment/config files unless necessary for your task

---

## 6. PAIRING WITH A TASK MANIFEST

If a `TASK_MANIFEST.md` file exists in the project root, it contains specific tasks. The format is:

```markdown
# TASK MANIFEST — [Project Name]

## Required Tasks (do these first)
- [ ] Task 1: [description]
- [ ] Task 2: [description]

## Stretch Tasks (if time permits)
- [ ] Task A: [description]
- [ ] Task B: [description]

## Context & Preferences
[Any specific instructions, style preferences, or constraints]
```

**Priority order:** Required Tasks > Stretch Tasks > Autonomous improvements

---

*Begin by reading the project and creating your plan.*
