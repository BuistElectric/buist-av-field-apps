# Service records

This folder is the permanent service history for this site. The Buist Service Hub dashboard reads it automatically.

- `site.json` — site profile: address, systems, rooms, network, contacts, access notes.
- `log/` — one Markdown file per visit or issue, named `YYYY-MM-DD-short-title.md`. Copy `_TEMPLATE.md` to start one, or use **Log a visit** in the dashboard (it writes the file for you).
- `photos/` — pictures referenced from log entries.

Status values: `open` (still a problem), `monitoring` (fixed but watching), `resolved`.
Type values: `install`, `service`, `pm` (preventive maintenance), `remote`.

GitHub issues in this repo with the `service` label also show up on the dashboard.
