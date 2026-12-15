# Project README Schema

File: `projects/<slug>/README.md`. One folder per project (template: [`_template/`](./_template/)). The README is the project wiki and the hub linking hypotheses, decisions, metrics, stakeholders and ingestion. Next to it: `timeline.md` (append-only history; links per `AGENTS.md § Timeline artifacts`), `hypotheses.md`, `decisions/`, `artifacts/` (verbatim documents), `notes/` (ingestion records and session notes about this project only). A file goes into the folder only if it belongs to exactly one project.

## Meta
- Owner: <PM name>
- Product: <CODE>  <!-- canonical product membership: a product code from knowledge/products/. Shared work: pick the owning product, name the others in brackets. -->
- Status: scoping | parked | building | shipping | measuring | archived  <!-- No "shipped": after shipping we measure results (measuring), then archive. -->
- Priority:
- Health: 🟢 | 🟠 | 🔴 | 🔵 - <one-sentence reason> (who set it, date). Green = moving; orange = something missing or awaited; red = conflict; blue = waits for the PM's own availability. The "Orb, update" session start reads this field.
- Last updated: YYYY-MM-DD

## Problem
<!-- What user / business problem this solves -->

## Target users
<!-- Personas / segments — links to knowledge/users/ -->

## Success metrics
<!-- Which AARRR / north-star metrics this is expected (or now known) to move. Specific values where known. -->

## Risks
<!-- Brief summary; full hypotheses live in ./hypotheses.md -->

## Dependencies
<!-- Teams, systems, external partners -->

## Timeline
<!-- One line pointing to ./timeline.md. History lives there, not here. -->

## Evidence
<!-- Links to relevant ingestion artifacts (interviews, market intel, analytics) -->

## Linked
<!-- Paths are relative to THIS file's location (projects/<slug>/README.md). -->
- Hypotheses: `./hypotheses.md`
- Decisions: `./decisions/YYYY-MM-DD-<slug>.md` (this project only) or `../../decisions/YYYY-MM-DD-<slug>.md` (shared)
- Stakeholders affected: `../../stakeholders/<slug>.md`

## Open questions

## Follow-up after launch
<!-- What to measure, when to check back, what would trigger a reversal decision -->
