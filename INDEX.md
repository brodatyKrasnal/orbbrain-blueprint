# OrbBrain — Master Index

Start here. Every task begins by routing through this file.

**Open items waiting for the PM:** [maintenance/open-items.md](./maintenance/open-items.md). Check it at session start, and tick items as they are resolved.

## Products

Start product work from the product's charter. Project membership is the `Product:` field in each project README.

| Code | Product | Charter | Mode |
| --- | --- | --- | --- |
| `<CODE>` | <Product name> | [knowledge/products/<product>.md](./knowledge/products/_TEMPLATE.md) | <Active development / Maintenance only> |

Shared across products: stakeholders, org, rules, sources, and portfolio strategy.

## Areas

| Area | Path | Load when |
| --- | --- | --- |
| Strategy | [knowledge/strategy.md](./knowledge/strategy.md) | Planning, prioritization, drift checks (portfolio level) |
| Products | [knowledge/products/](./knowledge/products/) | Anything scoped to one product: priorities, non-goals, project list |
| Projects | [projects/](./projects/) | Everything owned by one project: wiki (`README.md`), project memory (`MEMORY.md`, if it exists: read it first, with the README), `timeline.md`, hypotheses, decisions, artifacts, notes. Schema: [projects/_SCHEMA.md](./projects/_SCHEMA.md). Template: [projects/_template/](./projects/_template/) |
| PM | [pm/](./pm/README.md) | The PM's own craft and development (frameworks, learning, career goals) |
| Product | [knowledge/product/](./knowledge/product/) | Metrics review, roadmap |
| Analyses | [knowledge/analyses/](./knowledge/analyses/INDEX.md) | Earlier saved answers to synthesis questions; check before re-deriving a case |
| Users | [knowledge/users/](./knowledge/users/) | Discovery, interview synthesis, segmentation |
| Market | [knowledge/market/](./knowledge/market/) | Competitive analysis, positioning |
| Org | [knowledge/org/](./knowledge/org/) | Team, process, tooling, names and terms |
| Stakeholders | [stakeholders/](./stakeholders/INDEX.md) | Prep for any 1:1 or cross-functional touchpoint |
| Hypotheses | [hypotheses/](./hypotheses/INDEX.md) | Pre-ship work, experiment design, post-launch evaluation |
| Decisions | [decisions/](./decisions/INDEX.md) | Anything that commits future effort or reverses a prior choice |
| Rules | [rules/](./rules/INDEX.md) | How this PM runs discovery, prioritization, shipping, writing, data |
| Inbox | [inbox/](./inbox/README.md) | Drop folder for documents to process; `/inbox` moves them to `source/` + `ingestion/` |
| Ingestion | [ingestion/](./ingestion/INDEX.md) | Customer interviews, meeting notes, market intel, ad-hoc dumps — synthesized records |
| Source | [source/](./source/INDEX.md) | Verbatim audit anchors for every ingested artifact — never edited |
| Maintenance | [maintenance/](./maintenance/INDEX.md) | Weekly/periodic system reviews |

## Reference

- History of every brain operation (ingest, inbox, saved analyses, decisions, reviews, sessions): [log.md](./log.md). Recent entries: `grep "^## \[" log.md | tail -20`.
- Routines (optional scheduled actions): registry and run log in [routines/](./routines/README.md).
- Names and terms: [knowledge/org/glossary.md](./knowledge/org/glossary.md).
- PRD template: [docs/templates/prd.md](./docs/templates/prd.md).

## Workflows

See [docs/commands.md](./docs/commands.md) for the slash command list and [docs/workflows.md](./docs/workflows.md) for the ingestion mode reference.

## Quick triggers

- `/onboarding` (or "Orb, onboarding") — first setup: 20 questions, then a proposed first version of the brain
- `/ingest interview <file>` — process a customer interview transcript
- `/ingest meeting <file>` — process meeting / 1:1 notes
- `/ingest market <url-or-file>` — process competitor / market intel
- `/ingest adhoc` — free-form "just learned this" dump
- `/inbox` — process every document dropped in `inbox/`
- `/project <project-slug>` — load the full context of one project and give a short brief; read-only
- `/prep <stakeholder-slug>` — load stakeholder + recent context for an upcoming touchpoint
- `/hypothesize <project-slug>` — generate or refresh hypotheses for a project (pre-ship OR post-ship from data)
- `/decide <slug>` — log a decision (interactive prompt)
- `/review` — run full maintenance sweep
- `/strategy-check` — drift check between recent decisions/ingestions and `knowledge/strategy.md`
- `/ideate <problem>` — generate evidence-grounded solution directions
- `/risk <project-slug>` — 5-area risk scan; drafts hypothesis stubs for gaps
- `/plan <objective>` — turn an objective into discovery questions, hypotheses, experiments, decision points

Conversational equivalents work for all of these. Commands are optional.
