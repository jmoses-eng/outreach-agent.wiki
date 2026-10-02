The agent is a folder of plain text instructions plus one small program. There is no server and no account to sign up for.

```
outreach-agent/
  CLAUDE.md                  What Claude reads first when you open the folder
  README.md                  The front page of the repository
  engine/
    RULES.md                 Rules every run follows, the same for every business
    db.mjs                   The database helper (Node, no add-ons)
  routines/
    monday-research.md       One file per weekday: the full instructions for that run
    tuesday-drafts.md
    wednesday-followups.md
    thursday-partnerships.md
    friday-report.md
  config/
    CONTEXT.template.md      The blank config setup starts from
    CONTEXT.example.md       A filled example for a fictional business
    CONTEXT.md               YOUR config, written by setup (not in the repository)
  data/                      YOUR pipeline and backups (not in the repository)
  .claude/skills/
    outreach-setup/          The setup interview
```

## How the pieces fit

- **Engine versus business.** `engine/RULES.md` holds what never changes: drafts only, contact verification, the status flow, opt-outs and bounces, the learning pass. `config/CONTEXT.md` holds everything about your business. The routines combine the two, so the same routines serve any business.
- **The schedule** is five scheduled tasks in the Claude app. Each one tells Claude to read the rules, then your config, then that day's routine file. Because the tasks point at the files rather than copying them, an update to the routines takes effect without rescheduling.
- **The database helper** is the only thing that writes to `data/`. It validates every change, backs up before every write, and enforces duplicates and do-not-contact.
- **Gmail and Slack** are reached through the Claude app's connectors. The agent itself stores no passwords or keys.

## Origin

The agent started as the outreach system one small business ran for itself every week, and was reworked so any product business can set it up for its own brand.
