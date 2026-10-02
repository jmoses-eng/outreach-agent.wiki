The agent gets closer to your voice over time in two ways: corrections you give it directly, and patterns in how you edit its drafts.

## 1. Founder corrections

When you tell Claude something like "never say handmade, say wheel-thrown" or "stop pitching wedding venues, pitch the planners", it adds a dated line to the **Founder corrections** section of your config. Every later run follows it.

Founder corrections always win over anything else in the config.

## 2. Learning from your edits

Edit drafts as much as you like before sending. That is the signal.

**Every time a draft goes out**, the agent saves the email as you actually sent it, next to its own draft. It also notices drafts you deleted without sending.

**Every Friday**, it compares the two and sorts every change:

| Kind of change | Example | What it does |
|---|---|---|
| About that one recipient | You fixed their name or an event they ran | Ignores it. It is not a pattern. |
| A fact about your business | You changed a price or a lead time | Asks you. It never changes a business fact on its own. |
| Voice or structure | You cut a paragraph, shortened the subject, removed a word | Logs it as a possible pattern. |

**A pattern becomes a rule only after it shows up in 3 different sent emails.** Then it is added to the **Learned from your edits** section of your config, with the date and the evidence, for example: "Keep subject lines under six words. (Shortened in 4 of 5 sends.)"

A learned rule never overrides a Founder correction or your Voice Rules. If one would, the agent asks you instead.

**Deleted drafts** are a signal too. If 3 or more deleted drafts have something in common (the same kind of organization, lane or angle), Friday's report flags it as a likely targeting problem and suggests a change. It does not change who it targets on its own.

## Undoing a learned rule

Say: **"remove the learned rule about subject lines"** (or whatever it was). Claude deletes it and records a Founder correction so it is not learned again.

## Watching it improve

The Friday report includes a **Draft quality** block for emails sent in the last 30 days:

- **Sent as drafted:** you sent it word for word
- **Lightly edited:** small changes
- **Heavily edited:** mostly rewritten

As the agent learns, the "sent as drafted" share should rise.
