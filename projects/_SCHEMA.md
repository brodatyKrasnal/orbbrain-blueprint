# Project README Schema

File: `projects/<slug>/README.md`. One folder per project (template: [`_template/`](./_template/)). The README is the project wiki and the hub linking hypotheses, decisions, metrics, stakeholders and ingestion. Next to it: `timeline.md` (append-only history; links per `AGENTS.md § Timeline artifacts`), `hypotheses.md`, `MEMORY.md` (optional; chat rules and remembered facts, see [§ MEMORY.md](#memorymd-optional)), `decisions/`, `artifacts/` (verbatim documents), `notes/` (ingestion records and session notes about this project only). A file goes into the folder only if it belongs to exactly one project.

Schema version 0.5 (file `brain-version` in the root). The Orb app reads and writes the Meta lines and the sections marked `(Orb)` below. The Orb app only reads the other sections. A part the Orb app can't parse shows there as raw text, read only, and the Orb app never overwrites it. The `(Orb)` marks belong to this schema file only, not to project READMEs.

Table cells: write `|` as `\|` and a line break as `<br>`.

`## Moved in migration` (optional, last section): text from an older format that fits no field of this one. Never delete it; move a part back into a field only when it fits without loss.

## Meta
- Owner: <up to two names, comma-separated>  <!-- (Orb) -->
- Product: <CODE>  <!-- (Orb) canonical product membership: a product code from knowledge/products/. Shared work: pick the owning product, name the others in brackets. -->
- Status: scoping | parked | building | shipping | measuring | archived  <!-- (Orb) One word only. No "shipped": after shipping we measure results (measuring), then archive. -->
- Status note: <free text about the status, with sources>
- Priority:
- Health: 🟢 | 🟠 | 🔴 | 🔵 - <one-sentence reason> (who set it, date). Green = moving; orange = something missing or awaited; red = conflict; blue = waits for the PM's own availability. The "Orb, update" session start reads this field.  <!-- (Orb) -->
- Start: YYYY-MM-DD  <!-- (Orb) -->
- Due: YYYY-MM-DD  <!-- (Orb) -->
- Evaluation: YYYY-MM-DD  <!-- (Orb) when the project's success is evaluated -->
- Issues: <issue keys from your tracker, comma-separated; the first is the main issue>  <!-- (Orb) -->
- Last updated: YYYY-MM-DD  <!-- (Orb) set on every write -->

## Problem
<!-- (Orb) What user / business problem this solves -->

## Goal
<!-- (Orb) What the project should achieve -->

## Business impact
<!-- (Orb) What it changes for the business -->

## Customer value
<!-- (Orb) What customers get from it -->

## Target users
<!-- (Orb) Personas / segments — links to knowledge/users/ -->

## Success metrics
<!-- (Orb) Which AARRR / north-star metrics this is expected (or now known) to move. Specific values where known. One row per criterion. Each criterion starts with a fixed ID: `SM<n> - <criterion>`, for example `SM1 - Beta: 50% of all accounts…`. The ID never changes and is never reused. A new row takes the next free number. A row that Orb adds without an ID gets one at the next edit of the README. A hypothesis names its criteria in its `Measured by:` field. -->
| Criterion | Metric | Result |
|---|---|---|

## Risks
<!-- (Orb) Brief summary; full hypotheses live in ./hypotheses.md. One row per risk. -->
| Risk | Mitigation |
|---|---|

## Dependencies
<!-- (Orb) Teams, systems, external partners -->

## Timeline
<!-- One line pointing to ./timeline.md. History lives there, not here. Decisions live in § Decisions below, not in the timeline. The Orb app adds one line per event to timeline.md: `- YYYY-MM-DD · <event> (Orb)` (a closed task, a status or Health change), next to the meeting blocks. Never edit or remove a line that ends with `(Orb)`. -->

## Evidence
<!-- Links to relevant ingestion artifacts (interviews, market intel, analytics) -->

## Linked
<!-- Paths are relative to THIS file's location (projects/<slug>/README.md). -->
- Hypotheses: `./hypotheses.md`
- Decisions: `./decisions/YYYY-MM-DD-<slug>.md` (this project only) or `../../decisions/YYYY-MM-DD-<slug>.md` (shared). Full records only; the list of decisions is § Decisions.
- Stakeholders affected: `../../stakeholders/<slug>.md`

## Open questions

## Follow-up after launch
<!-- (Orb) What to measure, when to check back, what would trigger a reversal decision -->

## Decisions
<!-- The one list of this project's decisions. The timeline holds only history. The Orb app reads this table and does not write to it.
Rules:
- Only decisions that define the solution: what the product does or does not do, a requirement, a chosen or rejected option, what is in or out of scope. Ways of working, work order and choices of how the team builds it are not decisions.
- One row per decision, newest first. Decision: one sentence, a plain statement. Why: one or two sentences. No reason said: write `not stated`. Never invent a reason.
- Source: one link to the meeting record, the note or the decision file. Never guess a link.
- Headline decision: a principle that several rulings follow. Write its Decision cell in bold. A ruling that only applies the principle gets no row; it stays in the record behind the Source link.
- A ruling that departs from the headline gets its own row right under it. Start it with "Exception:".
- A replaced decision stays. Start it with "Superseded YYYY-MM-DD:".
- A decision with a full record in ./decisions/ also gets a row: the Summary and the Why of the file, and the Source links to the file. The file stays the full version. -->
| Date | Decision | Why | Source |
|---|---|---|---|

---

# MEMORY.md (optional)

File: `projects/<slug>/MEMORY.md`. Every chat about the project reads it together with the README. A project without this file is complete: create the file only when the PM gives the first chat rule or asks to remember the first fact. It is not in the template, and an older brain needs no migration for it.

```markdown
# Memory - <project name>

## Chat rules
- <how the agent works in chats about this project>

## Remembered
- YYYY-MM-DD · <one fact, one sentence>
```

Rules:

- **Write only on request.** The PM's "remember this" is the approval: save it at once and say what you saved. Without that request, propose the line and wait.
- **Chats only.** Only a chat with the PM writes this file. A scheduled routine never does.
- **One home per fact.** A decision goes to the README's `## Decisions`, an event to `timeline.md`, a belief to test to `hypotheses.md`, and a brief field to its README section. `MEMORY.md` takes only what has no other home, for example a constraint, a pitfall or a term.
- **Correct, don't repeat.** A new fact replaces the line it contradicts. Never keep two lines that contradict each other.
- **Forget on request.** "Forget this" removes the line.
- **Keep it short.** Aim for at most 50 lines, because every chat loads the whole file. When it grows past that, propose a shorter version.
- **Never save** personal data, sensitive HR matters, passwords or keys.
