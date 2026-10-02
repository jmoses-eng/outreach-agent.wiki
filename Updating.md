Updates change the engine and the routines. Your config (`config/CONTEXT.md`) and your pipeline (`data/`) are never part of an update.

## If you cloned with git

In the outreach-agent folder:

```
git pull
```

Or ask Claude: "pull the latest outreach agent update". The schedule picks up the new routines automatically. Nothing needs setting up again.

## If you downloaded the ZIP

1. **Quit the Claude app** so no run starts halfway through.
2. **Copy two things out** of your current outreach-agent folder to somewhere safe:
   - `config/CONTEXT.md`
   - the whole `data` folder
3. Download the new ZIP and unzip it.
4. Replace the contents of your outreach-agent folder with the new files. **Keep the folder in the same place with the same name**, because the schedule points there.
5. Copy `config/CONTEXT.md` and `data` back in.
6. Open the Claude app, open the folder, and ask Claude to "check the outreach agent is ready". It runs the pre-flight check.

Switching to git once makes every later update a single command, and you do not need a GitHub account to clone a public repository.

## After an update

New features sometimes add a section to the config template. After updating, ask Claude to "compare my config with the latest template and fill in anything new". It asks you about each new section and changes nothing else.
