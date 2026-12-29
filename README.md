# Heimdall

One window for the AI agents on your Windows computer. It shows what each is doing, which one needs you, and what the work is worth. Where the AI allows it, you can stop an agent, write to it, answer what it asks or start a new task.

**All rights reserved.** This page has the installer and the guide, not the code. Only the owner and the owner's staff may install, run, copy or change Heimdall, see [LICENSE](LICENSE).

Not made or approved by Anthropic, OpenAI, Google, xAI, Perplexity or the maker of any other AI named here.

## Install (owner and staff)

1. Open **Releases** on this page and download `Heimdall-Setup.exe` from the newest one.
2. Open it. It installs for you alone and puts an icon on your desktop.

**Windows will probably warn you.** We have not paid for a signing certificate, so Windows cannot tell who made the file and may say *Windows protected your PC*. The warning is normal here, but it is also what you would see with a bad file. So:

- Go on only if you downloaded it from this Releases page: **More info**, then **Run anyway**.
- To be sure it is the same file, type this in PowerShell, in your download folder, and compare the result with `SHA256.txt` from the same release: `Get-FileHash .\Heimdall-Setup.exe`
- Some computers (Smart App Control, or rules set by IT) refuse it completely. Do not switch protection off for it. Ask whoever looks after your computer.

## First start

Heimdall looks for the AIs on your computer and shows their sessions. You need no account for Heimdall. The first time, if none of them is ready, **Your AIs** opens. One is enough:

- **Get it** opens the maker's own page. Heimdall installs nothing itself. Where the row says **You must type a command**, the maker offers no simple download: ask for help if that is new to you. Come back when it is installed, and the button changes. If it does not, quit Heimdall beside the clock and start it again.
- **Codex:** its app is enough, or its command line program.
- **Antigravity:** its app alone can only be watched here. To start tasks from Heimdall you also need Antigravity CLI, which is installed by a command: **Get it** opens that page.
- **Sign in** opens the AI's own sign-in, mostly in your browser, for some in a window of its own. Finish there; Heimdall sees it by itself. It never sees your password. If it asks you to paste a code, Heimdall hands that to the AI's program and does not keep it.
- **Start** starts Ollama or LM Studio, which run on your computer and need no sign-in, only a model that you have downloaded there.

You find the same screen later in Settings, **Your AIs**. An AI you install later mostly appears within two minutes.

Closing the window does not end Heimdall. It goes on beside the clock, maybe behind the small arrow, and its eye shows how many need you. Right-click it to see who, to stop all, to start Heimdall with Windows, or to quit. If tasks would end with Heimdall, it names them before it quits.

Press **?** in the app and the page explains itself.

## What the eye says

Its face shows how the work goes. Point at it to read why.

Press it and you go where it looks: to the chat that needs you, then to one that failed, is stuck or has finished unread. When it looks straight at you, a press opens the line for a new task. A press only opens; it never allows, answers or stops anything. In an open chat, **N** goes to the next one.

| Mood | When |
|---|---|
| Needs you, Still waiting | a chat asks you something, and after two minutes it pushes |
| Failed, Worried | a chat ended with an error, or its steps keep failing |
| Strained | the PC is at its limit or short of memory |
| Used up, Running low, Spending fast | how your plan stands |
| Overlap | two agents changed the same file |
| Stuck | one is silent for long or repeats itself |
| Rush hour | very much happens at once |
| Focused, Searching | one task goes deep, or the agents mostly read and look things up |
| Slow, Fast | how many steps get done. It says nothing about how good the work is |
| Swarm, Thinking, Watching | ten helpers or more at work, four or more, or a few |
| All done, Dreaming, Dozing, Asleep | nobody works: finished well, then the longer the quieter |
| Offline | Heimdall itself does not answer |

## Start, plan, compare

- **Ask anything**, the line under the eye, starts a task: click it or just begin to type. **…** holds the rest, such as a time or a repeat.
- **Plan** lets the AI look and write a plan without changing anything. **Do it** carries the plan out, here or with another AI. The switch is there for AIs that have such a way of working; if one does not confirm it, nothing is sent. Claude chats that are open in another window do not have it.
- **+** beside the AI adds one or more to compare. Every AI you add works on the question through your own plan there, so it counts for each. **Keep** goes on with one and stops the others.
- **Files** up to 25 MB each can go along where the AI can read them. Heimdall keeps a copy for 14 days, or longer while a chat still needs it.
- **Ctrl+K** finds chats and actions. In older chats it looks at the name, the project, the AI and the first request only.
- **In the background**, in **Your AIs**, keeps an AI started and ready. It takes some memory for as long as it is on. A task that repeats runs only while Heimdall runs.

## What each AI allows

Heimdall can only do what each maker leaves open. "Its own tasks" are those you start or continue in Heimdall.

| AI | See | Stop | Write to it | Allow or refuse | Start new |
|---|---|---|---|---|---|
| Claude Code | yes | yes ¹; at once for its own tasks | yes ¹, or once the chat is closed there | yes ¹; its own tasks | yes |
| Codex in a terminal | yes | yes ² | yes ² | yes ² | yes |
| Codex in the ChatGPT app | yes | no | once it is finished and closed there | in ChatGPT | yes, its own tasks |
| Antigravity | yes | yes ¹; at once for its own tasks | yes ¹, while it works, or a finished command-line conversation | its own tasks | yes |
| Gemini CLI ³ | yes | its own tasks | its own tasks, or a chat that has been quiet for half an hour | its own tasks | yes |
| Gemini app | only that it is open | no | no | no | no |
| Grok Build | yes | yes ¹; at once for its own tasks | yes ¹, while it works, or a finished session | its own tasks | yes |
| Perplexity Computer ⁴ | its own tasks | its own tasks | its own tasks | its own tasks; sign-ins, payments and files in Perplexity | yes |
| Perplexity app | only that it is open | no | no | no | no |
| Ollama, LM Studio ⁵ | its own tasks | its own tasks | its own tasks | nothing to allow | yes, text chat only |
| OpenCode, GitHub Copilot, Kilo, Kimi, Mistral Vibe, Factory Droid, Goose ⁶ | its own tasks | its own tasks | its own tasks | its own tasks | yes |

¹ After you turn it on, see below. Stop and messages act at the agent's next step, not in the middle of one.
² For Codex windows that share Codex's local server, and its own tasks. A single `codex exec` run can only be ended.
³ Google offers Gemini CLI only with a paid API key or a company licence.
⁴ After you sign in. Every task uses your own Computer credits.
⁵ Open models on your own computer. They answer in words and cannot touch files. A model that is larger than your free graphics memory can be slow.
⁶ Heimdall starts each in the way its maker says asks first, and ends one that says it runs in another way. OpenCode and Kilo have no such way, only rules: Heimdall gives them rules to ask, but cannot check that they keep them.

Before you allow something, Heimdall shows what the AI's program says it would do. The reason an AI gives is marked as its own. When something is missing or too long to show, Heimdall says so, and it can then only be refused here.

A button you do not see is something that AI does not allow for that session at that moment. *Allow* is always for one time only.

## Turn stop and reply on and off

This is about chats that are open in another window. It is off until you turn it on. Watching, and the tasks you start in Heimdall, work without it.

- **Claude:** Settings, **Stop and message**, **Claude**. Heimdall adds three small entries (hooks, a normal Claude Code feature) to `C:\Users\<you>\.claude\settings.json` and keeps a copy of the file as it was. This needs [Node.js](https://nodejs.org).
- **Claude's approvals and questions:** Settings, **Answer Claude from here**. One more entry of the same kind. Then what Claude asks from now on stands here too, and the first answer counts, here or in Claude. What was already waiting stays in Claude.
- **Antigravity and Grok:** their boxes under **Stop and message**, when they are on your computer. Heimdall first tells you what it changes. This also needs Node.js.
- **Off:** untick the same box. Heimdall takes its own entries out again and leaves yours alone.

An open Claude chat sees your message as coming from a program. Such a message can have up to 9,900 characters, files included.

## Privacy

- **Everything stays on your own computer.** Heimdall reads the records your AIs already keep there and, for the eye, how busy the computer is. It has no server elsewhere, no account and no usage reports.
- Nobody else sees your sessions through Heimdall: not your colleagues, not the people who made it.
- What you write to an agent, or start, goes to that AI's maker through your own sign-in, just as if you had typed it there. OpenCode, Kilo and Goose send it to the company whose model you chose in them. If you sign in to Perplexity, Heimdall also asks Perplexity how your tasks are doing.
- **Ollama and LM Studio** are asked on this computer only (127.0.0.1). Heimdall sends those chats nowhere else.
- **Signing in** happens between you and the maker. The AI's own program keeps its sign-in, and Heimdall does not read it. Only for Perplexity, which has no such program, Heimdall keeps the sign-in itself, encrypted for your Windows account. **Sign out**, in its row under **Your AIs**, deletes it from this computer.
- Use your own sign-in for each AI. Do not share one.
- Only the page that Heimdall opens can read or control your sessions: it holds a key that is new at each start. This stops websites and programs that merely know the address. It does not stop a program, or an AI, that may already read your files and run commands as you.
- Its notes are in `C:\Users\<you>\.heimdall`: 30 days of token counts, what was said in the last day's Claude chats so that it opens quickly, messages that still wait, the names and folders of Claude tasks you started here, files you attached (in the folder `files`), which AIs are kept ready, which chats of other AIs are in Plan (for 90 days), which AIs you were signed in to (only their names), your chats with Ollama and LM Studio for 30 days (in the folder `local`), your daily budget, and a copy of Claude's settings file from before the last change. They are not encrypted, except a Perplexity sign-in.

## Read the numbers with care

- **Money** is what the same tokens would cost at the makers' public API prices. It is not your bill. The prices were read on 26 and 27 December 2026 at [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing), [OpenAI](https://developers.openai.com/api/docs/pricing), [Google](https://aistudio.google.com/docs/pricing), [xAI](https://docs.grok.com/docs/models) and [Perplexity](https://docs.perplexity.ai/docs/agent-api/models). No known price: no figure. Grok's records hold only totals for each turn, so its long requests, which cost double, are estimated from the average.
- **Finish times** are estimates from earlier work on your computer.
- **Tips and warnings** about long chats and fast spending use fixed limits. If you use AI lightly they may not fit you. They only warn and never stop an agent.

## Not tested yet

- Every sign-in was tried with pretend programs. No real one has been finished from Heimdall yet.
- OpenCode, GitHub Copilot, Kilo, Kimi, Mistral Vibe, Factory Droid, Goose, Ollama and LM Studio were built from their makers' documents and tried with pretend programs, not with the real ones.
- Reading along, Plan and Do, and keeping an AI ready were tried with pretend programs. For Claude, reading along and leaving Plan were also tried with the real program, but against a made-up service.
- An expired sign-in at Claude, Codex, Antigravity or Grok can still show as **Ready**, until the first task fails.

## Update

Heimdall does not update itself. On this page choose **Watch**, **Custom**, **Releases**, and GitHub tells you about a new version. Download and open the new installer. It asks a running Heimdall to end first. Version 3.0.0 does not know that yet: close that one yourself. Your settings stay.

## Remove

1. In Heimdall's Settings, untick every box under **Stop and message**, and **Answer Claude from here**. Do this first, or its entries stay behind in those AIs.
2. Windows Settings, **Apps**, **Installed apps**, Heimdall, **Uninstall**.
3. To remove its notes too, delete `C:\Users\<you>\.heimdall` and `C:\Users\<you>\AppData\Roaming\Heimdall`.

## Report a security problem

Please do not open a public issue for it. On GitHub, open **Security**, then **Report a vulnerability**. Only the owner sees it.

What changed: [CHANGELOG.md](CHANGELOG.md). Terms: [LICENSE](LICENSE). Parts by others: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
