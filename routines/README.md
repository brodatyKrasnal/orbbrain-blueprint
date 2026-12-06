# Routines

Routines are the brain's optional scheduled actions: Claude Code scheduled tasks that run unattended (for example the weekly `/review`). This folder lists them and logs their runs. You can start with no routines at all.

## `candidates.md` - what could run

The PM's recurring tasks that Orb could take over or prepare, with an automation idea each. `/onboarding` creates the file from the PM's answers; `/review` checks it. A candidate that becomes a scheduled task moves to `registry.json`.

## `registry.json` - what runs

A JSON array, one object per routine. It starts empty (`[]`). Example entry:

```json
{
  "name": "Weekly review",
  "schedule": "Mondays 14:30 (cron 30 14 * * 1)",
  "machine": "",
  "prompt": "Run /review in scheduled mode.",
  "enabled": true
}
```

| Field | Meaning |
|---|---|
| `name` | Display name. Run lines use the same name, so never rename one side only. |
| `schedule` | Human-readable schedule plus the cron expression of the scheduled task. |
| `machine` | Host name of the computer that runs it. Empty means any. |
| `prompt` | What the scheduled task runs. |
| `enabled` | `false` when the scheduled task is paused. |

When a scheduled task is added, renamed, rescheduled, paused or deleted, update `registry.json` in the same turn.

## `runs.jsonl` - what happened

Append-only. One JSON object per line, two lines per run, oldest first. Every routine writes:

1. **Start line** - its very first step: `time`, `name` and `status: running`, with no `finished`.
2. **Outcome line** - its very last step, also when it fails or skips. Its `time` is exactly the `time` of the start line, so the two can be paired.

The start line and the outcome line are the only writes allowed when a task says to write nothing.

| Field | Meaning |
|---|---|
| `time` | Start of the run, ISO 8601 UTC (`2026-01-05T13:30:00Z`). Required. Identical in the start line and the outcome line. |
| `name` | The routine's `name` from `registry.json`. Required. |
| `status` | `running` (start line only), `ok`, `failed` or `skipped` (nothing to do). |
| `finished` | End of the run, ISO 8601 UTC. Outcome line only. |
| `summary` | One sentence in English: what the run did or why it failed. No PII. |
| `session` | Claude Code session id, when known. |
| `cost` | Cost in USD, only when known. |

Append commands (one line each, valid JSON, no apostrophes inside the values). Start line:

```bash
printf '%s\n' '{"time":"<start>","name":"<name>","status":"running"}' >> "<BRAIN_PATH>/routines/runs.jsonl"
```

Outcome line (same `<start>` value):

```bash
printf '%s\n' '{"time":"<start>","name":"<name>","status":"ok","finished":"<end>","summary":"<one sentence>"}' >> "<BRAIN_PATH>/routines/runs.jsonl"
```

Never edit or delete old lines.
