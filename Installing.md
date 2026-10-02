Installing takes about ten minutes. The setup interview afterwards takes another 30 to 45.

## What you need

| | Required? | Notes |
|---|---|---|
| The Claude desktop app, on Windows or Mac | Yes | The weekly runs are scheduled inside the app. |
| [Node.js](https://nodejs.org), the LTS version | Yes | Runs the small database helper. Install it like any other program. |
| Gmail, connected to Claude | Yes | Connect it in the Claude app's connector settings. The agent searches your mail and creates drafts. |
| Slack, connected to Claude | No | If connected, Instagram and LinkedIn message drafts arrive as a Slack DM. Without it they are saved to a file instead. |
| A GitHub account | No | Only useful if you want to pull updates with git or report issues on GitHub. |

## Step 1: Get the files

**The simple way (no GitHub account needed):**

1. Open the repository's main page.
2. Click the green **Code** button, then **Download ZIP**.
3. Unzip it.

**If you use git:**

```
git clone https://github.com/jmoses-eng/outreach-agent.git
```

Cloning makes updates a single `git pull`. See [Updating](Updating).

## Step 2: Put the folder somewhere permanent

Move the `outreach-agent` folder somewhere it can stay for good, such as your Documents folder.

**Do not move or rename it after setup.** The weekly schedule points at this exact location. If the folder moves, the runs cannot find it.

## Step 3: Open it in Claude and run setup

1. Open the Claude desktop app and go to the **Code** tab.
2. Choose the `outreach-agent` folder as the folder to work in.
3. Type: **run setup**

Claude checks that Node and Gmail are ready, then starts the interview. See [The Setup Interview](The-Setup-Interview).

## If a check fails

- **Node is missing:** install the LTS version from nodejs.org, restart the Claude app, and type **run setup** again.
- **Gmail is not connected:** connect it in the app's connector settings. The interview can continue without it, but no routine can run until it is connected.

More in [Troubleshooting](Troubleshooting).
