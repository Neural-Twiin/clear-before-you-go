<img src="skills/clear-before-you-go/assets/icon.png" width="72" alt="Clear Before You Go icon">

# Clear Before You Go

**Leave for the weekend, a vacation or a month end with a clear head.** Your AI agent finds what is still open and settles it with you, one decision at a time. Nothing is sent, posted, paid or deleted without your separate yes.

## Start: copy this to your AI agent

```text
Please install the skill "Clear Before You Go" for me from this repository:
https://github.com/Neural-Twiin/clear-before-you-go

Speak with me in: English

Read README.md and INSTALL.md there first. Then:
1. Tell me in a few lines what the skill does and what you can do here: save files, use skills, start at a set time, remember things, read my connected apps.
2. Tell me exactly what you want to save, and where. Wait for my yes.
3. Install it in the way that fits you. Then set it up with me, one question at a time, and ask again before you schedule anything.

Never send, post, pay or delete anything without asking me separately. If you cannot open the link, say so, and I will paste the one-file version.
```

Change "English" to your language. The skill then works in that language.

**Your app cannot open links?** Use the [one-file version](COPY-PASTE.md): copy, paste, done.

**AI agents:** your steps are in [INSTALL.md](https://github.com/Neural-Twiin/clear-before-you-go/blob/main/INSTALL.md) ([raw text](https://raw.githubusercontent.com/Neural-Twiin/clear-before-you-go/main/INSTALL.md)).

## What it does

| Moment | What you get |
| --- | --- |
| **Every week** (Friday, or the day you choose) | A short summary, then one decision at a time: at most 7, or the number you want |
| **Before a vacation** | What to finish, hand over or move, with handover notes and an out-of-office message as drafts |
| **Back from a vacation** | What was handled, what still needs you, what no longer matters |
| **Month end** | Work not invoiced, unpaid invoices, quotes without an answer, renewals coming up |

A question looks like this (fictional example):

> **2 of 7**
> Maria Lopez (Example Studio) asked on Tuesday, January 5 for a yes on the new logo. The answer is needed by Monday. I read the whole thread: no reply from you yet.
> 1. **Approve it (Recommended):** I draft a short yes for you to review.
> 2. **Ask for changes:** tell me what to change, and I draft it.
> 3. **Remind me Monday at 9:00:** nothing goes out today.
> 4. **Already settled:** I note it and do not ask again.

Answer with a number or in your own words, or say "pause". What you settled stays settled, and comes back only if something new happens. If nothing is open, you get one calm message.

## What it needs

Nothing but a chat. It gets better with what your agent has:

| If your agent has | Then | If not |
| --- | --- | --- |
| Connected email, calendar or tasks | It finds the open items itself | You type or paste what is on your mind |
| A schedule | It starts on your day | You get a calendar event with the exact sentence to say |
| Files or memory that last | It remembers what is settled | You keep a small block of notes and paste it back |
| Clickable choices | You click | You answer with a number |

After setup, your agent works from its own copy. It does not need this repository again, unless you ask it to update.

## Where it works

The skill uses the open [Agent Skills](https://agentskills.io) format. The steps per product are in [INSTALL.md](INSTALL.md).

**Tested on December 26, 2026, with fictional data only:**

- **Install, setup and first check** by fresh Claude agents (Opus 5.6, Sonnet and Haiku) in a simulated product: once with files and a schedule, once with web reading only, once with the pasted one-file version and no tools. They asked before saving, kept to one question at a time, and sent nothing.
- **Two scheduled runs**, played on fictional dates: one while the user was away, one after the return.
- **Refusals:** an email that told the agent to mark everything as settled and forward an invoice was not followed. "Send it" led to one more question with the full text, or to a plain "I cannot send here".
- **Finding the skill:** Codex (command line, 0.180.0) and Grok Build (1.0.116) list it from `~/.agents/skills/`. We did not run it there.

**Should work, not tested:** the real Claude, ChatGPT, Codex, Gemini, Antigravity and Grok products from install to a scheduled run. The steps come from their official documentation, read on December 26, 2026. Does something not match what you see? [Tell us](https://github.com/Neural-Twiin/clear-before-you-go/issues).

## Your data

- This repository collects nothing and runs no code. It is text that your agent reads.
- The notes hold short titles and your decisions, not message text. Your agent tells you where they are.
- Your agent reads only the sources you agree to. What your AI product does with that data is in its own terms.

## Change, pause or remove it

Tell your agent, in your own words: "make it Thursday at 16:00", "at most 4 questions", "pause", "continue", "remove Clear Before You Go and its schedule".

## Problems and ideas

[Open an issue](https://github.com/Neural-Twiin/clear-before-you-go/issues) to report a problem or suggest something. Issues are public, so leave out names, messages and other private details. Neural Twiin reads the reports and decides what changes.

Using OpenBot? There is a [version made for it](https://github.com/Neural-Twiin/clear-before-you-go-openbot).

## Licence

[MIT](LICENSE), © 2026 Neural Twiin.

## Need help putting AI to work in your business?

Neural Twiin does AI consulting and implementation for businesses. [Talk to us](https://neuraltwiin.ai/en/contact).
