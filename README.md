# ExCat Project Tracking

A unified agent skill for the full project tracking loop: **open → work → close → report**. Works in Cursor, Claude Code, Windsurf, and other AI-assisted IDEs that support the [Agent Skills](https://agentskills.io) format (`SKILL.md` + frontmatter).

One skill maintains your journal, problem reference, time reports, and project context so you can resume work quickly and report hours accurately — regardless of which IDE you use.

## What it does

ExCat project tracking gives AI agents structured workflows for:

- **Session journaling** — append-only log of actions, outcomes, problems, and time
- **Status briefings** — "catch me up" / "where did we leave off" from recorded state
- **Problem tracking** — referential index of issues and how to avoid them
- **Time reporting** — daily, weekly, CSV, and timesheet output compiled from the journal

The journal is the source of truth. Derived files (`time-tracking.md`, `project-context.md`, etc.) are regenerated from it — never the other way around.

## Installation

### Universal setup (any IDE)

These steps work everywhere — even if your IDE does not support skills natively:

1. **Copy the skill into your project** (pick one location from the table below, or use `.agents/skills/` for cross-IDE compatibility)
2. **Commit `journal/`** once initialized — tracking data travels with the repo
3. **Start a session** by telling the agent: *"catch me up"* or *"follow excat-project-tracking"*

The agent reads `SKILL.md` and the `references/` folder. Journal files are plain markdown — no IDE lock-in.

### Skill locations by IDE

| IDE | Project-local path | User-global path |
|-----|-------------------|------------------|
| **Cursor** | `.cursor/skills/excat-project-tracking/` | `~/.cursor/skills/excat-project-tracking/` |
| **Claude Code** | `.claude/skills/excat-project-tracking/` | `~/.claude/skills/excat-project-tracking/` |
| **Windsurf** | `.windsurf/skills/excat-project-tracking/` | `~/.codeium/windsurf/skills/excat-project-tracking/` |
| **Cross-IDE** | `.agents/skills/excat-project-tracking/` | `~/.agents/skills/excat-project-tracking/` |

Windsurf also discovers skills in `.cursor/skills/` and `.claude/skills/` when cross-agent config is enabled.

```bash
# Example: project-local install (adjust path for your IDE)
SKILL_SRC=/path/to/excat-project-tracking/excat-project-tracking
mkdir -p .cursor/skills   # or .claude/skills, .windsurf/skills, .agents/skills
cp -r "$SKILL_SRC" .cursor/skills/excat-project-tracking
```

Restart your IDE or start a new agent session after installing. Skills are loaded from `SKILL.md` inside the folder.

### Per-IDE notes

#### Cursor

- Skills docs: [Cursor Agent Skills](https://docs.cursor.com/context/skills)
- Invoke manually with `@excat-project-tracking` or rely on trigger phrases (see [Trigger phrases](#trigger-phrases))
- Optional hooks: see [Automatic session reminders](#automatic-session-reminders-optional)

#### Claude Code

- Skills docs: [Extend Claude with skills](https://code.claude.com/docs/en/skills)
- Project skills in `.claude/skills/` apply to that repo; global skills in `~/.claude/skills/` apply everywhere
- Restart Claude Code after adding or editing a skill (quit fully, not just close the window)
- Optional hooks: merge session-start/stop scripts into `.claude/settings.json` — see [hook setup](excat-project-tracking/references/hook-setup.md)

#### Windsurf

- Skills docs: [Cascade Skills](https://docs.windsurf.com/windsurf/cascade/skills)
- Invoke with `@excat-project-tracking` or let Cascade match trigger phrases from the skill description (see [Trigger phrases](#trigger-phrases))
- Use `.windsurf/skills/` for project-local skills committed with the repo
- For behavioral nudges (e.g., "always close sessions"), add a short rule in `.windsurf/rules/` pointing at the skill

#### Other AI-assisted IDEs

If your IDE does not have a dedicated skills directory, use one of these fallbacks:

| Approach | Where | When to use |
|----------|-------|-------------|
| **Project instructions file** | `AGENTS.md`, `CLAUDE.md`, or `.github/copilot-instructions.md` at repo root | Copilot, Codex, or any agent that reads project-level instructions |
| **Rules / custom instructions** | IDE-specific rules directory (e.g., `.cursor/rules/`, `.windsurf/rules/`) | Short pointer: *"For journaling, time tracking, and status briefings, follow `.agents/skills/excat-project-tracking/SKILL.md`"* |
| **Manual invocation** | Paste or `@`-reference the skill path | Always works; no IDE integration required |

The `journal/` directory and all reference docs are IDE-agnostic. Switching IDEs mid-project requires no data migration — only reinstall or repoint the skill.

### Initialize on first use

On the first session, ask the agent to start tracking or say **"catch me up"**. The skill creates a `journal/` directory at your workspace root with starter files. No manual setup required.

To add tracking mid-project, the skill can create a **Session 000 — [BACKFILL]** entry summarizing prior work from git history.

## Automatic session reminders (optional)

Hooks inject tracking context at session start and remind you to close open journal sessions at session end. Support varies by IDE:

| IDE | Hook support | Install |
|-----|-------------|---------|
| **Cursor** | Native (`sessionStart`, `stop`) | `bash .cursor/skills/excat-project-tracking/templates/install-hooks.sh` |
| **Claude Code** | Native (settings hooks) | See [hook-setup.md](excat-project-tracking/references/hook-setup.md) |
| **Windsurf / others** | No native equivalent | Add a rule or start each session with *"catch me up"*; end with *"close session"* |

### Cursor hooks

From your project root, after the skill is installed:

```bash
bash .cursor/skills/excat-project-tracking/templates/install-hooks.sh
```

This installs:

- `.cursor/hooks.json` — session start and stop hooks
- `.cursor/hooks/excat-session-start.sh` — injects tracking context when `journal/` exists
- `.cursor/hooks/excat-session-close-reminder.sh` — prompts close checklist if a session is still open

Restart Cursor if hooks do not load immediately.

### Without hooks

Hooks are convenience, not requirement. The skill works fully without them — just use the [trigger phrases](#trigger-phrases) to open and close sessions manually.

## Quick start

### Session lifecycle

```
OPEN    → status briefing + start session entry
WORK    → log actions and problems as they happen
CLOSE   → finalize journal → problems → time → metrics → context
```

### Typical first session

1. **"Catch me up on this project"** — agent reads context and opens Session 001
2. Work normally; the agent logs significant actions to the journal
3. **"Close session"** — agent finalizes the entry and updates all derived files

See [Trigger phrases](#trigger-phrases) for the full list of phrases this skill responds to.

## Trigger phrases

The agent matches your message against these phrases to pick a **mode**. You can use the exact wording below or close natural-language variants (e.g., "catch me up on this project" matches **catch me up**).

You can also force the skill with `@excat-project-tracking` (Cursor, Windsurf) or by saying **"follow excat-project-tracking"** in any IDE.

### Status mode — resume work, get oriented

Use at **session start** or when returning after a break.

| Say this | Agent does |
|----------|------------|
| **catch me up** | Reads `project-context.md`, recent journal, and Carry-Forward; gives a one-screen briefing |
| **status** | Same as catch me up |
| **status checkup** | Same; may optionally write `journal/status-checkup.md` |
| **where did we leave off** | Same; emphasizes Resume Point / Carry-Forward |
| **where are we** | Same as status |
| **resume** | Same; opens a new session if none is open |
| **daily summary** | Status briefing focused on today's progress (not a time report unless you also ask for hours) |

If no session is open, status mode **opens one** (appends session header, sets `session-state.yaml` to `status: open`). If a session is already open, it **continues** that session — it does not start a duplicate.

**Example prompts:**
- "Catch me up on this project"
- "Status — where did we leave off?"
- "Resume work on the hero nav fix"

---

### Journal mode — log work in progress

Use **during** an active session while you are still working.

| Say this | Agent does |
|----------|------------|
| **journal** | Appends actions to the current session in `journal.md` |
| **update journal** | Same |
| **log session** | Same — logs actions to the *current* open session (not a full close) |

The agent records specific actions (files, functions, results), time estimates, and any problems encountered. Requires an open session; if none is open, say **catch me up** first.

**Example prompts:**
- "Update the journal with what we just did"
- "Log this session so far — we fixed the Lottie loader and updated tests"

---

### Problems mode — update the problem reference

Use when you want the **problems index** refreshed, or when closing a session that had blockers.

| Say this | Agent does |
|----------|------------|
| **update problem tracker** | Regenerates `journal/problems-reference.md` from journal Problems tables |
| **review problems** | Same |
| **how did we fix X** | Looks up problem X in journal + problems reference; updates reference if needed |

Problems mode does **not** summarize actions or time — only problem patterns, resolutions, and prevention notes.

**Example prompts:**
- "Update the problem tracker from today's session"
- "How did we fix the hero Lottie detection issue? Add it to the problem reference."

---

### Time mode — reports and hours

Use for **hours, timesheets, and exports**. Compiles from `journal.md` only — never fabricates time.

| Say this | Output |
|----------|--------|
| **time report** | Regenerates `journal/time-tracking.md` (daily report file) |
| **compile time** | Same |
| **project hours** | Same, or project total if no date specified |
| **how much time today** | Quick reply in chat (does not write a file) |
| **weekly summary** | Weekly rollup for the current or requested date range |
| **this week** | Same as weekly summary |
| **timesheet** | Structured table or CSV export |
| **CSV** / **export** | CSV format for invoicing or external tools |
| **approval** / **for billing** / **sign-off** | Approval-ready report with certification block |

Time mode runs automatically as part of **close session**, but you can invoke it anytime without closing.

**Example prompts:**
- "Time report for today"
- "How much time did we spend this week?"
- "Export a CSV timesheet for billing approval"

---

### Close session — full end-of-session checklist

Use when you are **done working** for now. Runs all modes in order.

| Say this | Agent does |
|----------|------------|
| **close session** | Full close checklist: finalize journal → index → context → problems → time → metrics → clear `session-state.yaml` |
| **closing out** / **closing out work** | Same |
| End of session (implicit) | Same when you indicate you are finished |

**Disambiguation:** **log session** during work = journal mode (append actions). **log session** when finishing = close checklist. If ambiguous, say **close session** explicitly.

**Example prompts:**
- "Close session — we're done for today"
- "Closing out work, finalize the journal and time report"

---

### Quick reference

| Mode | Primary trigger phrases |
|------|-------------------------|
| **Status** | catch me up, status, status checkup, where did we leave off, where are we, resume, daily summary |
| **Journal** | journal, update journal, log session *(during work)* |
| **Problems** | update problem tracker, review problems, how did we fix … |
| **Time** | time report, compile time, project hours, how much time today, weekly summary, this week, timesheet, CSV, export, approval, for billing, sign-off |
| **Close** | close session, closing out, closing out work |

### What this skill does not respond to

These are **out of scope** unless you combine them with a trigger above:

- General coding tasks with no tracking intent (e.g., "fix this bug" — unless you also say "update journal")
- Time from sources outside the journal (calendar, Slack, memory) — say **"normalize these notes"** or add entries to the journal first; the skill flags inferred time as `needs clarification`
- Editing past journal sessions — the journal is append-only; corrections go in the current session

## Journal directory

Default location: `{workspace-root}/journal/`

Override with `JOURNAL_DIR` env var or `journal-config.yaml` in the project root:

```yaml
journal_dir: journal
project_name: My EDS Migration
default_margin_pct: 10
```

### Files

| File | Purpose | Updated |
|------|---------|---------|
| `journal.md` | Append-only session log (source of truth) | During + close |
| `journal-index.md` | One-line session index | Session close |
| `project-context.md` | Current state snapshot | Session close |
| `metrics.md` | Cumulative stats | Session close |
| `problems-reference.md` | Problem patterns + prevention | Session close (if problems) |
| `time-tracking.md` | Daily time breakdown | Session close + on request |
| `session-state.yaml` | Active session pointer | Open + close |
| `status-checkup.md` | Optional briefing snapshot | Status mode |

## Modes

Each mode maps to the [trigger phrases](#trigger-phrases) above.

| Mode | When | Reads | Writes |
|------|------|-------|--------|
| **status** | Session open, "catch me up" | All journal files | Optional `status-checkup.md` |
| **journal** | During work, "log session" | Journal tail | `journal.md` |
| **problems** | Close with problems, "update problem tracker" | Journal problems tables | `problems-reference.md` |
| **time** | Close, "time report", CSV, weekly | Journal actions | `time-tracking.md` |

## Core rules

1. **Journal wins** — all derived files regenerate from `journal.md`
2. **Do not fabricate** — time, problems, and status come from recorded data only
3. **Append-only journal** — never edit past sessions; correct in the current session
4. **One active session** — close before opening another
5. **Actionable avoidance** — problem "how to avoid" entries must name specific techniques

Time entries use the ExCat margin model when present:

```
**Duration:** ~Xh Ym (agent) + N% user overhead = ~Xh Ym total
```

Agent time and total with margin are reported separately. See [tracking rules](excat-project-tracking/references/tracking-rules.md) for rounding, billable flags, and overlap handling.

## Repository structure

```
excat-project-tracking/
├── SKILL.md                          # Agent skill definition (entry point)
├── references/
│   ├── project-init.md               # First-time journal setup
│   ├── session-close-checklist.md    # Ordered close steps
│   ├── journal-format.md             # Session entry schema
│   ├── journal-workflow.md           # Open/work/close detail
│   ├── problems-format.md            # Problems reference schema
│   ├── problems-workflow.md          # Extract + merge problems
│   ├── time-entry-schema.md          # Time entry fields
│   ├── tracking-rules.md             # Margin, rounding, billable
│   ├── output-templates.md           # Report formats (daily, weekly, CSV)
│   ├── status-checkup-format.md      # Status briefing template
│   └── hook-setup.md                 # Hook installation (Cursor, Claude Code)
└── templates/
    ├── hooks.json                    # Cursor hooks config
    ├── install-hooks.sh              # Cursor hook installer
    └── hooks/
        ├── excat-session-start.sh
        └── excat-session-close-reminder.sh
```

## Reference documentation

Detailed schemas and workflows live in [`excat-project-tracking/references/`](excat-project-tracking/references/). The agent reads these automatically via `SKILL.md`; they are also useful for human review:

- [Project initialization](excat-project-tracking/references/project-init.md)
- [Session close checklist](excat-project-tracking/references/session-close-checklist.md)
- [Journal format](excat-project-tracking/references/journal-format.md)
- [Time output templates](excat-project-tracking/references/output-templates.md)
- [Hook setup](excat-project-tracking/references/hook-setup.md)

## Replaces legacy skills

This skill consolidates four separate ExCat skills into one lifecycle:

- `excat-journaling`
- `excat-problem-tracker`
- `excat-project-time-tracking`
- `excat-daily-status-checkup`

Same `journal/` paths — no data migration needed if upgrading from an older skill.

## License

Internal ExCat tooling. Adjust licensing as needed for your organization.
