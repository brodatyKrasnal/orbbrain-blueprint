# Commands

Operator-facing verbs. The command files live in `.claude/commands/`; this index lives in `docs/` so Claude Code does not turn it into a command. Each command is a thin spec: input, files to load, files to update, what to surface. The agent reads the spec, executes against the brain, and reports back per `AGENTS.md § Operating loop`.

| Verb | When to run it |
| --- | --- |
| [`/onboarding`](../.claude/commands/onboarding.md) | First conversation: 20 questions about the PM's role, recurring tasks and people, then a proposed first version of the brain |
| [`/ingest`](../.claude/commands/ingest.md) | Any new artifact lands — interview, meeting notes, market signal, ad-hoc note |
| [`/inbox`](../.claude/commands/inbox.md) | Documents wait in `inbox/`; process them all through the `/ingest` flow |
| [`/project`](../.claude/commands/project.md) | Before any work on one project: load its full context (feature, hypotheses, decisions, recent meetings, people) and get a short brief |
| [`/prep`](../.claude/commands/prep.md) | Before a 1:1, exec review, roadmap discussion, or any stakeholder conversation |
| [`/review`](../.claude/commands/review.md) | Weekly maintenance sweep |
| [`/hypothesize`](../.claude/commands/hypothesize.md) | Generate or refresh hypotheses for a feature (pre-ship across the 5 risk areas, or post-ship from data) |
| [`/decide`](../.claude/commands/decide.md) | Log a decision: draft the file from the evidence trail, surface for PM sign-off |
| [`/strategy-check`](../.claude/commands/strategy-check.md) | Drift check between recent decisions / hypotheses / ingestion and `knowledge/strategy.md` |
| [`/ideate`](../.claude/commands/ideate.md) | A problem needs solution directions grounded in existing evidence and hypotheses |
| [`/risk`](../.claude/commands/risk.md) | A feature or plan needs the 5-area risk scan; maps to hypothesis hygiene |
| [`/plan`](../.claude/commands/plan.md) | A new objective lands; turn it into discovery questions, interviews, experiments, hypotheses, decision points |

## Conventions

- Every command loads before acting and updates after. No blind drafting.
- Every command ends by surfacing 2-4 bullets per `AGENTS.md § Operating loop § 7`.
- `/project` is read-only.
- `/prep` is read-only at call time. The operator runs `/ingest` after the conversation. All other commands draft or update files per autonomy mode.
- Commands respect `AGENTS.md § Operating preferences § Autonomy mode`. Under `propose and wait`, drafts are presented for approval before saving.
- All file paths in each spec are relative to the brain root.

## Scope: what these verbs are not

OrbBrain is the memory and reasoning layer. PM workflows (JTBD interview structure, Kano analysis, RICE prioritization, opportunity solution trees, experiment design templates) belong in workflow-specific skills, not here. A workflow skill produces an artifact; OrbBrain ingests it via `/ingest` and routes the evidence into durable layers. The split keeps each system thin.
