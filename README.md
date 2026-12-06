# OrbBrain

The product memory of <YOUR_NAME>, <YOUR_ROLE> at <COMPANY>.
It holds everything about the products you lead: goals, projects, decisions, people and evidence.
An AI agent (working as "Orb") maintains the files. It needs a local AI agent that reads and writes files on your machine: Claude Code fits best; Codex, Cursor and other local tools that read `AGENTS.md` work too. Browser chats (for example ChatGPT on the web) are not supported. You read, decide and confirm.

## What this repo is

A markdown wiki that an AI agent keeps up to date. It follows Andrej Karpathy's "LLM wiki" pattern:

- **Raw sources** (`source/`) are copied once and never edited.
- **The wiki** (`knowledge/`, `projects/`, `decisions/`, `stakeholders/`) is written and maintained by the agent.
- **The schema** ([`AGENTS.md`](./AGENTS.md)) tells the agent how to work. It is the operating manual.

Every claim that drives work carries its origin (a source file, a person and date, or "chat").
Contradictions stay visible. They are never flattened into a fake consensus.

## First steps (setup, about 30 minutes)

1. **Copy the folder** to where you keep work files, e.g. `~/Documents/OrbBrain/`. A synced folder (iCloud, Dropbox) works too.
2. **Make it a private git repo.** `git init` (already done if you got this as a repo), then add a private remote. Never make it public: it will hold names and internal context.
3. **Open the folder in your AI tool** (Claude Code, Codex, Cursor) and say "Orb, onboarding". Orb reads `AGENTS.md` on its own (Claude Code through `CLAUDE.md`). The Orb app does this step for you right after it installs OrbBrain.
4. **Answer the onboarding.** Orb welcomes you and asks 20 questions, one at a time: your role, 10 tasks you do regularly, your team and your stakeholders. Then it proposes the first version of the brain: the placeholders, product charters, [`knowledge/org/team.md`](./knowledge/org/team.md), [`knowledge/org/tools.md`](./knowledge/org/tools.md), stakeholder files and [routine candidates](./routines/README.md). Nothing is saved before your "y".
5. **Fill in what is left.** Orb names the placeholders it could not fill (git remote, weekly review day). Search for `<` in `AGENTS.md`, `README.md` and `INDEX.md` to check.
6. **Add your first project:** "Orb, create a project for <name>". Orb copies [`projects/_template/`](./projects/_template/) to `projects/<slug>/`.
7. **Ingest one real artifact this week:** paste meeting notes or drop a file into [`inbox/`](./inbox/README.md) and run `/inbox`.

Don't backfill everything. Start with active projects, current stakeholders, recent interviews and important decisions. The brain grows with your work.

## Working flow

### Every day

1. **Working sessions with Orb.** Open this folder in your AI tool and talk.
   - A first sentence with "Orb, update" starts a **full start**: recent session logs, open items and project dots (red, orange, green, blue).
   - Any other first message starts a **light start**: a greeting, then straight to the task.
2. **Session close.** "wrap up" (or "end of session") confirms everything you agreed.
   Orb saves the session log and the agreed changes, adds an entry to [`log.md`](./log.md) and commits.

### Every week

- **Weekly review.** Run `/review`: stale files, hypothesis and decision hygiene, stakeholder
  cadence, broken links and graph health. The report lands in `maintenance/log/YYYY-MM-DD-review.md`.
  You can schedule it as a routine (see [`routines/README.md`](./routines/README.md)).

## The rules that matter most

- **Propose, then write.** Orb drafts every change outside `ingestion/` and waits for your "y".
  "wrap up" confirms everything agreed in the session.
- **Source first.** Every new artifact is copied verbatim to `source/` before any synthesis.
- **One home per concept.** Project status lives in the project README, decisions in `decisions/`, and so on.
  The full table is in `AGENTS.md § Canonical ownership`.
- **Good answers become pages.** A new analysis from a chat goes to [`knowledge/analyses/`](./knowledge/analyses/INDEX.md).
- **No PII (personally identifiable information) and no sensitive HR (human resources) matters** in any file.
- **Markdown here is the truth.** Any dashboard only mirrors it.

## Commands

| Command | What it does |
| --- | --- |
| `/ingest [interview \| meeting \| market \| adhoc] <file or pasted text>` | Process one new artifact into the brain; the type is optional, Orb infers it |
| `/inbox` | Process every file dropped in `inbox/` |
| `/project <slug>` | Load everything about one project and get a short brief |
| `/prep <stakeholder or meeting>` | Prepare a 1:1 or a meeting |
| `/hypothesize <project>` | Write or refresh the hypotheses of a project |
| `/decide <slug>` | Draft a decision record |
| `/risk <project>` | Scan a project for risks in five areas |
| `/plan <objective>` | Turn an objective into questions, hypotheses and experiments |
| `/ideate <problem>` | Suggest solution directions grounded in evidence |
| `/strategy-check` | Compare recent decisions with the strategy |
| `/review` | Run the weekly maintenance sweep |
| "Orb, update" | Full start: recent session logs, open items and project dots |

In tools without slash commands, type the command anyway or say it in plain words; Orb reads the matching file (`AGENTS.md § Commands`). Plain language works too: "process the inbox", "prep me for my 1:1 with ...". Details: [`docs/commands.md`](./docs/commands.md) and [`docs/workflows.md`](./docs/workflows.md).

## Folder map

```
AGENTS.md        Operating manual for the agent (Orb, rules, schemas, preferences)
CLAUDE.md        One-line pointer so Claude Code loads AGENTS.md
INDEX.md         Master routing - start here
log.md           Append-only history of every operation (ingest, review, session, ...)
inbox/           Drop folder for documents to process
source/          Verbatim copies of every input - never edited
ingestion/       Working memory: meeting, interview, market and ad hoc records
projects/        One folder per project: README, timeline, hypotheses, decisions, artifacts, notes
knowledge/       Durable knowledge: strategy, product charters, users, market, org, analyses
hypotheses/      Hypothesis schema and the index of all project hypotheses
decisions/       Shared decisions, with evidence and a reversal condition
stakeholders/    One file per person you work with
rules/           How you run discovery, prioritization, shipping, writing and data work
pm/              Your own PM craft: frameworks, learning, career goals
maintenance/     Review rules, reports and open items
routines/        Optional scheduled tasks and their run log
docs/            Commands index, workflows, schemas, templates
.claude/         Commands and the validation hook for the agent
```

## Git

- Private repo. Commits happen at session close and on your request. Scheduled routines never run git.
- Large binary sources (PDF, PPTX) live in `source/`. Files over 100 MB do not fit on GitHub.

## Further reading

- [`docs/overview.md`](./docs/overview.md) - the ideas behind the brain
- [`docs/schemas.md`](./docs/schemas.md) - all file schemas in one place
- [`docs/system-evolution.md`](./docs/system-evolution.md) - how the brain stays useful over time

## Credits

OrbBrain is heavily inspired by Paweł Huryn ([PM Brain](https://github.com/phuryn/pm-brain)), whose `pm-brain` scaffold gave the starting structure.
Andrej Karpathy's "LLM wiki" idea shaped the later changes.
