# Changes

Changes a consumer must act on or may want to use, newest first. Routine data refreshes are not listed.

## 2026-11-29

- **New field `iaUrl`** on each order in `data/<year>.json` (string or null): VoteGA's own copy of the PDF on the Internet Archive. Optional; it is not `required` in the schema and is being backfilled over several days.
- **Two new CSV columns** in `data/executive-orders.csv`, appended after `issuedBy`: `archiveUrl` and `iaUrl` (blank when not available). The existing seven columns keep their positions.
