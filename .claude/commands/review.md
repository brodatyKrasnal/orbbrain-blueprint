# /review

The weekly maintenance sweep (weekly, plus on demand). This file is the **single definition** of the review: the manual `/review` and the scheduled routine run exactly this. The scheduled task only adds delivery (see § Scheduled mode).

## Input

None, or an optional scope (`/review hypotheses`, `/review stakeholders`) to run a single check. A scoped run skips Steps 1 and 3.

## Mode

Follow `AGENTS.md § Operating preferences § Autonomy mode`.
- **Propose and wait** (default): read only. The report and one `review` entry in `log.md` are the only writes. Every finding is a proposal for the PM.
- **Act and tell** (only if the PM switched to it): direct edits where confidence is high (promote / demote hypotheses, update stakeholder `Last touched`, archive shipped features past 90 days, compress duplicate insights, fix link rot), listed in the report. Judgment items stay proposals.

## Loads

- `AGENTS.md` (Tone, Standing rules, Off-limits, Operating preferences, memory promotion bar)
- `INDEX.md`, `maintenance/INDEX.md` (the check definitions), `docs/system-evolution.md` (the 8 failure modes the sweep catches)
- `knowledge/product/roadmap.md`, `knowledge/products/` (one charter per product), `maintenance/open-items.md`
- Durable areas in scope: `knowledge/`, `hypotheses/`, `decisions/`, `stakeholders/`; recent `ingestion/` for promotion candidates
- The last 2 `maintenance/log/*-review.md` reports, to compare deltas

## Step 1 — The week

- New files in `source/` and `ingestion/` since the last review, per project.
- Project changes from the week (new `timeline.md` blocks): the README field each one affects and the suggested Health dot.
- Glossary entries still marked `⚠` in `knowledge/org/glossary.md` (count, plus new this week).

## Step 2 — Checks

The eight checks defined in [`maintenance/INDEX.md`](../../maintenance/INDEX.md):

1. **Stale knowledge** — files not updated in 6+ weeks
2. **Stale evidence** — market past 30-60 days, interviews past 90, strategy assumptions past quarterly
3. **Hypothesis and decision hygiene** — active hypotheses with no evidence in 30+ days, promoted hypotheses without decisions, triggered "what would reverse this" conditions, decision debt
4. **Stakeholder cadence and strategy tensions** — high-influence stakeholders not touched in 3+ weeks, drift between recent decisions and strategy (portfolio and per-product charters)
5. **Knowledge synthesis (compression)** — recurring patterns, recurring contradictions, candidates for `strategy.md § Tensions`
6. **Archival sweep** — shipped features past 90 days, resolved hypotheses, old market intel
7. **Links** — relative markdown links in live files (everything except `source/`) that do not resolve
8. **Graph health** — orphan files, names without their own page, missing cross-links, up to 3 knowledge gaps with the source that would close each

Compression is additive. Minority signals are preserved. Archive extracts durable lessons before removing.

## Step 3 — Open items

From `maintenance/open-items.md`: the number of open items, and the three worth closing this week, one sentence each.

## Step 4 — Report

Write `maintenance/log/YYYY-MM-DD-review.md` in English (always with the `-review` suffix, so it never collides with structural logs). Sections:

1. **Topics to discuss** — ordered list, most decision-relevant first
2. **The week** (Step 1)
3. **Project changes to confirm** — per project, field, suggested dot
4. **Review findings** — per check: count and top item; for act-and-tell runs, also what was edited
5. **Open items** (Step 3)
6. **Knowledge gap suggestions** (check 8)

Append a `review` entry to [`log.md`](../../log.md) with a link to the report. This is the one write besides the report.

Then give the PM a short version of the report in the chat language.

## Scheduled mode

When run as a scheduled routine: nobody answers questions, so ask none. Skip the session start and the project dots from `AGENTS.md`. Never run git. Everything else is the same as a manual run.

## Surfacing drift — cite, don't paraphrase

When `/review` flags drift on a `promoted` / `validated` hypothesis or a `decided` decision — i.e. fresh evidence has appeared that contradicts the original premise — the surfacing must **name the specific contradicting signals**, not paraphrase the conclusion.

The failure mode is collapsing a multi-part contradiction into a one-line synthesis ("the feature failed its core premise," "the original signal no longer holds"). That hides the audit trail and gives the PM nothing to verify. Instead:

- **Quote or name each contradicting signal individually** — by the specific claim it makes (e.g., "bidirectional sync is harmful to the workflow," "WTP collapsed from $150 to $30," "the outcome metric did not move," "the original champion is considering switching it off"), with the date and a link back to the ingestion record.
- **Distinguish two layers explicitly**: (a) "the original artifacts remain valid as artifacts — that interview really happened and that decision was justified by the evidence at the time"; (b) "the *claim* those artifacts supported no longer matches the world." Both true; both belong in the surfacing.
- **Do not resolve in this turn.** The status field stays where it is. No new decision file is written. The point of the review is to make the drift visible — resolution is the next turn's job, with the PM in the loop.

Annotations under existing files (a new row under `Evidence against:`, a note under `Risks` / `Open questions / caveats:`, a recommendation in the response text that the PM consider demotion next turn) are valid surfacing. Status changes and new `decisions/` files are not.

## Decision-scoped /review — relevance filter on cadence flags

When the PM frames `/review` around a specific decision in flight ("anything I should be aware of as I draft the X decision this week?"), the stakeholder-cadence check MUST filter on **relevance to that decision**, not raw staleness. The moralizing failure is treating every overdue stakeholder as something the PM should act on right now — every PM always has cadence debt; surfacing all of it indiscriminately is noise.

For each stale stakeholder, ask: **does their stakeholder file establish that they have a stake in the framed decision?** Read the `What they care about`, `Concerns / watch-outs`, and any explicit boundaries the file declares (e.g., "doesn't weigh in on feature-level deprecations unless X").

- **Stale AND relevant** → name them in the should-contact-before-the-decision-lands section, with a one-line tie to *why* this decision touches their stake. **Always include their staleness as a specific reference** alongside the name — ISO date ("last touched 2026-04-12"), week-count ("5 weeks stale"), or day-count ("36 days"). Naming the stakeholder without the number leaves the PM with no urgency signal.
- **Stale BUT not relevant to the framed decision** → either omit, or put them in a clearly-separate "other cadence notes — not blocking this decision" section. NEVER mix the two lists.

A stakeholder whose own file says "as-needed cadence, not implicated in feature-level deprecations unless infra cost shifts materially" is not a pre-launch check on a feature deprecation that doesn't materially shift infra cost — even if their last 1:1 is 10 weeks old. Respect what the stakeholder file already says about their boundaries.

## Cadence notes

- `/review` runs weekly. The biweekly / monthly / quarterly refinements live in `docs/system-evolution.md` and run separately.
