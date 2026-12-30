# Verification evidence

Use the existing authorized review record. No new database or repository log is required.

| Record | Minimum fields | Rule |
|---|---|---|
| Repository baseline | Repository, default branch, revision, time, effective feature states, scan outcome | Distinguish pending, active, and blocked analysis. |
| Alert read | Repository, nonsecret connection reference, type, time, HTTP status, list received | One result per type for the same provider. A failed request has no list. |
| Sync | Repository, job reference, time, terminal status, warning present | The run must follow the three successful checks. |

Progress from baseline to verified settings, verified reads, and successful sync. If the connection changes, repeat the reads and sync. Keep tokens, request headers, alert payloads, and raw logs out of evidence.
