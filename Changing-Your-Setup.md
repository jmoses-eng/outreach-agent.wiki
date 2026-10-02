Everything about your business lives in one file, `config/CONTEXT.md`. You never need to edit it by hand.

## Ask Claude

Open the outreach-agent folder in the Claude app and say what changed:

- "Update my outreach setup: wholesale minimum is now 12 units."
- "Change my voice rules: no exclamation marks."
- "Add a new gifting lane for dental practices."
- "Our holiday deadline moved to November 20."

Claude changes only that section and leaves the rest alone.

## Relationships

- **A new customer, stockist or partner:** "Add [name] to existing relationships, they are now a stockist." They will not be cold-pitched.
- **Someone asked you not to contact them:** "Mark [name] at [organization] as do-not-contact." This is permanent. See [Safeguards](Safeguards).
- **The agent has a relationship wrong:** tell it what is true. Your word overrides its research, and it updates the pipeline to match.

## Corrections to drafts

If a draft is wrong in a way that will keep happening, say so: "Never open with a question." It is recorded under Founder corrections. See [How It Learns](How-It-Learns).

## Changing the schedule

Ask Claude to change the time or days of the five scheduled tasks, or change them in the Claude app's scheduled tasks list.

## Starting over

To redo setup from scratch, rename `config/CONTEXT.md` (to keep a copy) and type **run setup**. Your pipeline in `data/` is not touched.
