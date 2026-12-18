# Data management

Trace one record from creation to deletion. Include every copy.

- List what you collect, why, who owns it and who can read or change it.
- Pick a source of truth. Define IDs, validation rules and how to handle duplicates.
- Map exports, logs, caches, backups and third-party copies. Set retention and deletion rules.
- Version schema changes. Rehearse migrations with old, synthetic records. Plan recovery.
- Make imports safe to retry. Give users a way to export their data.

## What to check

- Import the same file twice. Check counts, totals and rejected rows.
- Export a test account. Verify ownership, attachments and timestamps.
- Delete a test record. Check downstream copies and what happens after a restore.

## Example prompts

- "Trace this email address through storage, logs and external services. Where can we drop it?"
- "Interrupt a staging import halfway. Resume it and prove each valid row exists once."
- "Compare the old and new schema. Which existing records could lose information?"
