# /inbox

Process every document in `inbox/`. Same flow as [`/ingest`](./ingest.md), one file at a time.

## Input

None. The agent lists `inbox/` and skips `README.md`. "process the inbox" works the same way.

## Steps (per file, oldest first)

1. **Read the file.** Unreadable: leave it in `inbox/` and say why.
2. **Check off-limits content.** PII or sensitive HR matters (`AGENTS.md § Off-limits`): stop, leave the file in `inbox/`, alert the PM with the file name. Do not copy it anywhere.
3. **Infer the kind:** interview, meeting, market or adhoc (`/ingest § Input`). Ask one question only if the kind is genuinely unclear.
4. **Move the file** to `source/<kind>/YYYY-MM-DD-<slug>.<ext>`. A document about exactly one project goes to `projects/<slug>/artifacts/` instead. Date = processing date. Slug = short topic in lower case with hyphens. The move is the verbatim copy; never edit the file after the move.
5. **Write the record** `ingestion/<kind>/YYYY-MM-DD-<slug>.md` with a link to the moved file.
6. **Route** per `/ingest § Updates`: durable layers, `projects/<slug>/timeline.md` (links per `AGENTS.md § Timeline artifacts`), stakeholders, hypotheses. Under `propose and wait`, propose these changes and wait for approval. Steps 4 and 5 preserve the source and write the record; they need no approval.
7. **Log** one `inbox` entry per run in [`log.md`](../../log.md): the files processed and where they landed.

## Surfaces

- One line per file: kind, where it landed, which durable changes are proposed.
- Files left in `inbox/` and why.
- Under `propose and wait`: close with "Apply? (y / edit / no)".

