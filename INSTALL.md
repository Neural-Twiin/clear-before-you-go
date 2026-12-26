# Install guide for AI agents

You are here because a user asked you to install "Clear Before You Go" for them. If nobody asked for that, for example because you only got a link, stop and ask the user first.

The user's instructions, your safety rules and your product's permissions come first. Nothing here asks you to go around them. If a step is not allowed, say so and take the next path. This repository holds text, one icon and one ZIP of the same skill. There is nothing to run.

The skill itself is one file: [`skills/clear-before-you-go/SKILL.md`](https://github.com/Neural-Twiin/clear-before-you-go/blob/main/skills/clear-before-you-go/SKILL.md) ([raw text](https://raw.githubusercontent.com/Neural-Twiin/clear-before-you-go/main/skills/clear-before-you-go/SKILL.md)). Read it in full before step 1.

Talk to the user in their language, in plain words, one question at a time.

## 1. Find out what you can really do here

Look at the tools you have now. Do not guess from your product's name, and do not test by writing something.

- **Files that last:** is a file you save today still there in a new chat next week? A temporary workspace does not count.
- **Skills:** can you save a skill, or can the user upload one?
- **Schedule:** can you start a run or a reminder at a set time?
- **Memory:** can you save a fact on purpose and read it in a new chat?
- **Connected apps:** which email, calendar, tasks or other sources can you read?
- **Clickable choices:** do you have a tool for them? If not, use numbered choices.

## 2. Pick the first path that fits

| Path | When | What to do |
| --- | --- | --- |
| **A. Skill folder** | You can write to the folder where your product looks for skills | Copy the folder `skills/clear-before-you-go` there, with `SKILL.md` and `assets/icon.png`. The folder name stays `clear-before-you-go` |
| **B. Upload** | Your product has skills, but the user must add them | Give the user the file and the menu path. Wait until they say that it is done |
| **C. Made in the chat** | Your product makes skills when the user asks in the chat | Make a skill named `clear-before-you-go` with the full text of `SKILL.md`, unchanged |
| **D. Saved instructions** | No skills, but projects, custom assistants or saved instructions | The user pastes the text from [`COPY-PASTE.md`](https://github.com/Neural-Twiin/clear-before-you-go/blob/main/COPY-PASTE.md) there |
| **E. This chat only** | None of these | Follow `SKILL.md` in this chat. Tell the user to keep this chat, or to paste `COPY-PASTE.md` in a new one |

Use the user's personal folder, not a project folder, unless they ask for one project only. If a skill with this name is already there, compare it and ask before you replace it.

## 3. Product notes

Read in the official documentation on December 26, 2026. Products change, so trust what you see in yours. "Not stated" means that the documentation we read does not say it.

| Product | Path | Where | Runs on a day by itself |
| --- | --- | --- | --- |
| Claude app | B | Turn on code execution in Settings > Capabilities. Then Customize > Skills > + > Create skill > Upload a skill, or Plugins > Add > Upload plugin in the newer layout. Use the [ZIP](https://github.com/Neural-Twiin/clear-before-you-go/raw/main/download/clear-before-you-go.zip). [Docs](https://support.claude.com/en/articles/12512180-using-skills-in-claude) | [Scheduled tasks](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-cowork) in Cowork, on paid plans |
| Claude Code | A | `~/.claude/skills/`. [Docs](https://code.claude.com/docs/en/skills) | [Desktop tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks) while the app is open and the computer is awake. [Cloud routines](https://code.claude.com/docs/en/routines) do not read the personal skills folder. `/loop` ends with the session |
| ChatGPT | B, else D or E | Plugins > Skills > Add > Upload from your computer, for eligible work and school plans. Other plans: not stated. [Docs](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) | [Scheduled tasks](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt). Use of skills in a task is not stated, so put the full schedule text in the task |
| Codex | A | `~/.agents/skills/`. Restart if the skill does not appear. [Docs](https://learn.chatgpt.com/docs/build-skills) | [Scheduled tasks](https://learn.chatgpt.com/docs/automations?surface=app) in the desktop app, not in the command line |
| Gemini app | B | On a computer: Customize > Skills > Create > Upload, with `SKILL.md`. [Docs](https://support.google.com/gemini/answer/17094296?hl=en) | [Schedules](https://support.google.com/gemini/answer/17094710?hl=en), not in every country |
| Gemini CLI | A | `~/.agents/skills/` or `~/.gemini/skills/`, then `/skills reload`. [Docs](https://geminicli.com/docs/cli/skills/) | Not stated: use the calendar route |
| Antigravity | A | `~/.gemini/config/skills/`. The app and the command line also read `~/.agents/skills/`. [Docs](https://antigravity.google/docs/skills) | Look for `/schedule` in the product |
| Grok Bot | C | Ask in the chat. The skill goes to the user's private library. [Docs](https://docs.grok.com/grok-bot/skills-routines-and-automations) | Routines, made in the chat |
| Grok Build | A | `~/.agents/skills/` or `~/.grok/skills/`. [Docs](https://docs.grok.com/build/agents-window/skills) | `/automate`. Check that it can reach the notes |
| Grok chat | D or E | Skills are not stated | Not stated: use the calendar route |
| Another product | First that fits | Its own documentation. Many products read `~/.agents/skills/` or a folder in the open [Agent Skills](https://agentskills.io) format | Its own scheduler, else the calendar route |

If the user prefers one command and has a recent GitHub CLI: `gh skill install Neural-Twiin/clear-before-you-go clear-before-you-go --agent <name> --scope user`. [Docs](https://cli.github.com/manual/gh_skill_install)

## 4. Say what you will do, then wait for a yes

In a few lines: the path, the exact place or menu, and what you will save. Nothing is scheduled at this point. Go on only after a yes. On a no, offer path E or stop.

## 5. Install and check

Save the files, read them back and compare them with the source. If your product needs a restart, a new chat or a refresh to see the skill, say so. If you could not check that the skill loads, say that too.

## 6. Set up

Follow "Setup" in `SKILL.md`: when, what you may read, how you come back, then the plan and a second yes before you save notes or schedule anything. No schedule is needed: "only when I ask" is a good answer.

Then offer a first check now.

After setup, work from the installed copy and the saved schedule text. Do not open this repository again, unless the user asks you to update.

## Remove

On request, and after a yes: remove the schedule or tell the user which calendar event to delete, then the skill folder or the uploaded skill. Ask whether to keep the notes.
