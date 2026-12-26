# Ops Skills Steroid

![Ops Skills Steroid](assets/hero.svg)

**Run your week without chaos: ten skills for meetings, inboxes, SOPs, planning and admin automation.**

Ten original, ready-to-install skills. Each one is a focused procedure with inputs, steps, an output format and guardrails — not a vague persona prompt. Works in Claude Code as `/skill-name`, and each `skills/<name>/` folder can be uploaded to Claude.ai where custom skills are supported.

## Try it in 30 seconds

```bash
git clone https://github.com/M1000coder/ops-skills-steroid.git
cd ops-skills-steroid
./install.sh          # copies the 10 skills to ~/.claude/skills
```

Then in Claude Code type e.g. `/inbox-triage-system` — or just describe the task and let the skill description trigger it.

Project-only install instead: copy `skills/*` into your project's `.claude/skills/`.

## The 10 skills

| Command | Skill | What it does |
|---|---|---|
| `/inbox-triage-system` | Inbox Triage System | Sorts a flooded inbox into act, delegate, schedule, file and delete with draft replies for the top items. Use when email backlog blocks real work. |
| `/meeting-to-actions-converter` | Meeting to Actions Converter | Turns meeting notes or transcripts into decisions, owned actions with dates, and open questions. Use immediately after any working meeting. |
| `/sop-writer-from-chaos` | SOP Writer From Chaos | Converts tribal knowledge, chat threads and screen recordings descriptions into a clear standard operating procedure. Use when a process lives in one person's head. |
| `/calendar-defrag-planner` | Calendar Defrag Planner | Analyses a fragmented calendar and rebuilds it around focus blocks, batching and realistic buffers. Use when days feel busy but nothing important moves. |
| `/vendor-comparison-matrix` | Vendor Comparison Matrix | Compares tools or suppliers on weighted criteria, total cost and exit risk. Use before signing a contract or buying team software. |
| `/expense-audit-assistant` | Expense Audit Assistant | Reviews receipts and card statements for duplicates, policy breaches and missing documentation. Use before submitting or approving expenses. |
| `/onboarding-plan-builder` | Onboarding Plan Builder | Creates a 30-60-90 day onboarding plan with access, buddies, learning goals and early wins. Use when a new hire or contractor starts. |
| `/document-version-detective` | Document Version Detective | Reconciles conflicting document versions into one canonical text with a change log. Use when final_v7_REAL.docx chaos strikes. |
| `/weekly-review-conductor` | Weekly Review Conductor | Runs a structured weekly review: wins, slippage, open loops and next week's top three. Use every Friday or Monday to stay in control. |
| `/form-and-filing-navigator` | Form and Filing Navigator | Breaks a bureaucratic form or application into plain-language steps, documents needed and deadline risks. Use for grants, permits, registrations and claims. |

## Also inside

- `.claude/agents/ops-specialist.md` — a subagent that routes work to these 10 skills.
- `.claude/commands/ops.md` — a `/ops` command that picks the right skill for your task.
- `.claude-plugin/plugin.json` — plugin manifest for Claude Code plugin installs.
- `index.html` — offline catalog page listing every skill with copy-ready install commands.
- `tests/test.js` — validation suite (frontmatter rules, uniqueness, structure). Run `node tests/test.js`.

## Honest limits

Skills are instructions, not new model abilities or tools. They cannot browse, run code or access accounts unless your Claude setup already can. Quality still depends on the inputs you give; each skill says what it needs and refuses to invent the rest.

Free to use, modify and share. No account, no tracking, no uploads.
