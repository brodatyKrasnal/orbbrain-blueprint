# /project

Load the full context of one project in one step, then give a short brief. The brain keeps files by type, not by project; this command is the per-project view. Project-owned files already sit in `projects/<slug>/`; this command adds the shared files around them.

## Input

A project slug, the folder name in `projects/`: `/project weekly-digest`. A project name instead of a slug ("Weekly Digest"): match it to the README title. No match or several matches: list the candidates and ask. Never guess.

## Loads

Load in this order. Stop adding files once the context budget in `AGENTS.md § Context budget` is reached; drop the last group first.

1. **Core (always).** `projects/<slug>/README.md`, `MEMORY.md` if it exists (follow its chat rules), the last 5 blocks of `timeline.md`, `hypotheses.md`, and the file list of `decisions/`, `artifacts/` and `notes/` (open a file only when the task needs it), plus the product charter named in its `Product:` field (`knowledge/products/<product>.md`), section on this project only.
2. **Decisions.** Files in `projects/<slug>/decisions/`, plus shared decisions in `decisions/` that the README links to. Read `decisions/INDEX.md` first; open only the matching files.
3. **Recent evidence.** Ingestion records that mention the project, newest first, at most 5:
   - records with the slug in their `- Projects:` line (`grep -l "^- Projects:.*<slug>" ingestion/*/*.md`);
   - records linked from the last blocks of `timeline.md`;
   - older records without a `Projects:` line: a text search for the project name.
4. **People.** Stakeholder files that the project README names or that mention the project; read only their open asks and concerns.
5. **History (only on request, e.g. `/project <slug> full`).** `projects/<slug>/artifacts/` and `knowledge/analyses/` pages that link to the project README.

## Updates

Nothing. `/project` is read-only. It writes no `log.md` entry.

## Surfaces

A brief of at most 15 lines, then wait for the task:

- Status and Health, with the date of the last update
- Goal and the one success metric, if the project README has them
- Open decisions and active hypotheses (one line each, with links)
- Top 3 risks
- Last 3 events from the timeline, with dates
- Who matters now: up to 3 stakeholders with their open ask
- One line on gaps: files the brief expected but did not find (for example no hypothesis file)
