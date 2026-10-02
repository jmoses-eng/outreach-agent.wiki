Setup is a conversation. Claude asks one question at a time, writes your answers into your configuration file (`config/CONTEXT.md`), and saves after every section.

**You can stop at any point.** Type **run setup** later and it picks up at the next unanswered section, without re-asking what you have already answered.

## Have these to hand

- Your website address. Claude reads it first and pre-fills what it can, so you confirm instead of typing.
- Pricing and terms for corporate gifting and wholesale: minimums, unit prices, lead times, any PDFs you send.
- One or two real pitch emails you have sent that sound like you, ideally ones that got a reply.
- A list of current customers, stockists and partners, so they are never cold-pitched.
- Anyone who has asked you not to contact them.
- Any spreadsheet or list of prospects you already have.

## The sections, in order

| # | Section | What it covers |
|---|---|---|
| 1 | Business | Name, one-liner, what you sell, what makes it different, where to buy |
| 2 | Sender | Your name, title, the Gmail address drafts go into, your sign-off |
| 3 | Reply detection | Words and phrases the agent uses to find replies in your inbox |
| 4 | Voice | Tone, openers you hate, banned words, punctuation rules, word limits |
| 5 | Geography | What counts as local, and the order to work outward |
| 6 | PR lanes | Kinds of outlets and writers, the angle for each, how to score them |
| 7 | Corporate Gifting lanes | Buyer types, which converts best, where to find them, seed organizations |
| 8 | Corporate Gifting program | Tiers, prices, customization, lead times, past clients you can name |
| 9 | Wholesale program | Products, wholesale terms, ideal stores, the local versus distant ask, disqualifiers |
| 10 | Exclusive Partnership program | Institutions you could make an exclusive product for, and what to research first. Can be marked "Not active". |
| 11 | Follow-up cadence | How many business days between follow-ups, per deal type |
| 12 | Existing relationships | Who must never be cold-pitched, and who asked not to be contacted |
| 13 | Example pitches | Your real emails. Every draft is measured against these. |
| 14 | Monthly themes | Optional. What to emphasize each month. |

## Be specific

The drafts are only as good as this file. A vague answer ("small businesses", "people who like nice things") produces vague pitches. Claude pushes back on vague answers and shows you what a specific one looks like.

To see the level of detail that works, open `config/CONTEXT.example.md`. It is a complete config for a fictional ceramics studio. Nothing in it is copied into yours.

If you do not know an answer, say so. Claude writes "Not set" and moves on. It never invents prices, client names or terms.

## After the interview

Claude then:

1. Shows you a summary of each section and fixes anything wrong.
2. Creates your empty pipeline database.
3. Loads anyone who asked not to be contacted, plus any prospect list you provide.
4. Schedules the five weekday runs at the time you choose (8 AM by default).
5. Uses each tool once so you can approve it. See [Your First Week](Your-First-Week).
6. Does a dry run: researches one organization you name and shows you the pitch it would write, without saving anything or touching Gmail.

Until the interview is finished, every routine refuses to run. That is deliberate, so a half-configured agent cannot draft emails.
