# Inbox

Drop any document here for processing: notes, PDFs, CSVs, screenshots, exports. Name and format do not matter.

- **Who processes it:** Orb on demand ([`/inbox`](../.claude/commands/inbox.md) or "process the inbox").
- **Where it goes:** the file is moved (not copied) to `source/<kind>/YYYY-MM-DD-<slug>.<ext>`. The synthesis goes to `ingestion/<kind>/YYYY-MM-DD-<slug>.md`. The date is the processing date.
- **What stays here:** only files that could not be processed (unreadable, unclear kind, PII or HR content). The reason is in the session summary.

This README is never processed or moved.
