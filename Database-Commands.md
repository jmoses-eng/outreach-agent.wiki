You never need these. Claude runs them for you. They are here for the curious, and for when you want to check something directly.

The pipeline is three JSON files in `data/`: prospects (`targets.json`), drafts (`outreach.json`) and wins (`placements.json`). One helper reads and writes them, so nothing edits the files directly:

```
node engine/db.mjs <command>
```

Run it with no command to see this list.

## Checking

| Command | What it shows |
|---|---|
| `validate` | The pre-flight check: database readable, setup finished |
| `summary` | Prospect counts by deal type and status |
| `report` | The full weekly report |
| `targets` | A compact list of prospects. Filters: `--status researched`, `--deal_type "Wholesale"`, `--confidence HIGH,MEDIUM`, `--lane 3`, `--due`, `--sent-since 7`. Add `--full` for every field. |
| `target 42` | One prospect in full, with every draft sent to them |
| `find "name or organization"` | Search by name, organization, email or handle |
| `outreach --status approved` | Drafts waiting on your send |
| `edits` | Sent emails compared with their drafts (used by Friday's learning pass) |
| `placements` | Wins recorded |
| `backups` | Backups, newest first |

## Changing

| Command | What it does |
|---|---|
| `add-target --file new.json` | Add one prospect or a list. Refuses duplicates and do-not-contact matches. |
| `update-target 42 --set status=researched` | Change fields on a prospect |
| `add-outreach --file draft.json` | Save a draft |
| `update-outreach 7 --set status=sent` | Change fields on a draft record |
| `add-placement --file win.json` | Record a win |
| `restore <backup file name>` | Restore a file from a backup |
| `init` | Create the data folder and empty files (setup does this) |

## Other

| Command | What it does |
|---|---|
| `bizdays 5` | The date 5 business days from today. `--from 2026-01-05` to count from another date. |

## Safety built into the helper

- Every write is backed up first. The last 30 backups per file are kept.
- Each write goes to a temporary file, is checked, then replaces the original, so a failed write cannot leave a half-written file.
- Unknown field names, statuses and deal types are rejected, so a typo cannot quietly create bad data.
- Do-not-contact records cannot be re-added, and their status cannot be lifted without an explicit override.
