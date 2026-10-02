## No run report this morning

1. **Was the Claude app open at the scheduled time?** Runs only happen while it is open. If it was closed, the run starts when you next open it.
2. **Is a permission prompt waiting?** Open the run in the app. Choose "always allow". See [Your First Week](Your-First-Week).
3. **Did it stop at the pre-flight check?** The report will say NOT READY. See below.

## "NOT READY. Do not run a routine."

Every run starts with a check. It stops if:

| Message | Cause | Fix |
|---|---|---|
| `[MISSING] config/CONTEXT.md` | Setup has not been run | Type **run setup** |
| `[UNFINISHED] config/CONTEXT.md` | Setup was started but not finished | Type **run setup**. It resumes where you stopped. |
| `[MISSING] targets.json` (or the other data files) | The database was never created | Ask Claude to run `node engine/db.mjs init` |
| `[ERROR] ... is CORRUPTED` | A database file is damaged | See "Restoring a backup" below |

## Restoring a backup

The database is backed up before every change, and the last 30 backups of each file are kept in `data/backups/`. Ask Claude: "the database is corrupted, restore the latest good backup". It lists the backups, restores one and checks it.

## "node is not recognized" or "command not found: node"

Node.js is not installed, or the app was opened before it was. Install the LTS version from nodejs.org, then quit and reopen the Claude app.

## No Gmail drafts appeared

- **Is Gmail connected?** Check the Claude app's connector settings.
- **Were there prospects ready?** Tuesday only drafts for researched HIGH and MEDIUM prospects with a verified contact. If Monday found none, the report says so.
- **Is it the right account?** Drafts go into the Gmail address you gave in setup.

## The runs stopped after I moved the folder

The schedule points at the folder's original location. Move it back, or open it in its new location and ask Claude to "re-register the outreach schedule for this folder".

## A prospect was "refused as a duplicate"

The database already has that person, or someone with the same name at the same organization. That is working as intended. If they really are two different people, tell Claude.

## A prospect was "blocked: do-not-contact"

That person asked not to be contacted. It is permanent unless you lift it yourself. See [Safeguards](Safeguards).

## The drafts do not sound like me

- Check your Voice Rules and example pitches: "show me my voice rules".
- Correct drafts directly ("too formal, cut the second paragraph"). Each rule-like correction is kept.
- Keep editing before you send. The Friday learning pass turns repeated edits into rules. See [How It Learns](How-It-Learns).

## Still stuck

See [Giving Feedback](Giving-Feedback).
