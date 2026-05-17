# Pick the right Claude surface for the job

**Lesson F-01 — Foundation track**
**Surfaces:** All — cross-surface comparison (Claude.ai chat, Claude Code, Claude Cowork)
**Reading time:** ~6 minutes
**You will be able to:** decide in under thirty seconds which Claude surface to open for a given task, instead of starting in the wrong product and abandoning the work halfway through.

---

## The problem most people don't see

You open Claude in your browser, ask it to "clean up my Downloads folder," and it explains that it cannot access your files. You open Claude Code in a terminal to ask a casual question about a customer email and it asks you to confirm permissions on every step. You try to schedule a recurring report in chat and there is no scheduling option at all.

None of that is Claude being broken. It is you picking the wrong surface. Anthropic ships three different products under the Claude name. They share the same underlying model but they have different access to your machine, different memory, different automation, and different costs. Choosing among them is the single highest-leverage decision a new user makes — and almost nobody is told to make it consciously.

This lesson is the thirty-second version of that decision.

---

## What the three surfaces actually are

There is no single "Claude." There are three:

- **Claude.ai chat** — the web product, also delivered through the Claude desktop and mobile apps. You talk to it in a browser tab or an app window. It cannot see anything on your computer unless you upload it into the chat.
- **Claude Code** — a terminal-first agentic coding tool. You install it with `npm install -g @anthropic-ai/claude-code` and run it inside a repository. It reads your codebase, edits files, runs commands, and connects to your IDE and to GitHub.
- **Claude Cowork** — an agentic AI system that runs on the desktop and works inside folders you explicitly connect. It can read and write your local files, use Chrome to do web research, or take over the screen to open apps when there's no direct integration.

They are not interchangeable. Picking one is a decision, not a default.

---

## Anatomy — the three surfaces side by side

A short comparison first, then a paragraph per surface on when it shines and when it fails.

| | **Claude.ai chat** | **Claude Code** | **Claude Cowork** |
|---|---|---|---|
| Where it runs | Browser, desktop app, mobile app | Terminal, IDE, desktop app | Desktop app |
| Sees files on your disk? | No — files must be uploaded into the chat | Yes — in the repo where you launched it | Yes — only in folders you connect |
| Asks before changing things? | N/A — no file access | Yes, by default; auto-allows safe commands like `cat`/`echo` | Yes, and always asks before permanently deleting |
| Memory model | Auto-summarised cross-chat memory (Free and up); searchable past chats on paid plans; separate per-project memory inside Projects | No automatic memory — relies on a `CLAUDE.md` file read at the start of every session | Per-project memory inside Projects; reads files in connected folders |
| Scheduled / recurring tasks | Not a feature | Yes — runs on Anthropic-managed infrastructure, keeps running when your computer is off | Yes — but only while the computer is awake and the Desktop app is open |
| Primary user | Anyone | Developers, anyone working in a repo | Knowledge workers who keep work as files on a machine |
| Plan to use it | Available on Free and up | Included in Pro and Max subscriptions | Paid plans through the desktop app — verify availability for your plan and operating system at claude.com/pricing before you commit |

### Claude.ai chat

Shines when the work fits inside a conversation: drafting, summarising an uploaded document, generating an artifact like a slide outline or a small app, exploring an idea, doing web research. All current Claude models in chat accept text and images, the context window is 200K tokens on paid plans, and web search is available even on Free.

Fails the moment the work needs to touch your disk. The chat cannot read a folder, cannot rename your files, cannot watch for new ones. If you ask it to, it will politely tell you to upload — and "upload twenty files into this chat" is not a workflow, it is a chore.

### Claude Code

Shines on anything anchored to a repository: reading a ticket and implementing the fix in one conversation, searching the codebase and returning file paths with surrounding context, running tests, opening a PR through the GitHub Actions integration. It runs read-only by default and asks permission before edits or commands, which is exactly what you want when an agent is loose inside your codebase.

Fails as a general-purpose assistant. Permission prompts that protect a repo become friction when you just want a quick answer. It has no automatic personal memory — every session starts cold unless you have written a `CLAUDE.md`. And the install path (a CLI, an npm package, terminal authentication) screens out non-developers.

### Claude Cowork

Shines on multi-step work over files you already have: reorganising a Downloads folder by type and date, building a spreadsheet of expenses from screenshots, producing a first draft of a report from scattered notes. The agent loop and file I/O run natively on your device; only code execution runs inside an isolated on-device Linux VM. Scheduled tasks via `/schedule` let you turn one-off jobs into a weekly habit.

Fails when you need things it does not promise. It will not run scheduled tasks while your laptop lid is closed — the computer has to be awake and the Desktop app open. It does not exist on web or mobile. It cannot reach a network share unless you attach that share through the folder picker yourself. And it burns through usage faster than chat, because multi-step agentic work is compute-intensive.

---

## Worked example — "Research a company and produce a brief"

Same task, three surfaces, three different outcomes.

**In Claude.ai chat.** You ask Claude to research a company. It uses web search, returns a clean brief inside the chat, and offers an artifact you can download. This is the right surface if the brief lives in the conversation and you copy or download it. No setup, no folder, no permissions dance. The brief is gone the next time you open a fresh chat unless you save it yourself.

**In Claude Code.** Wrong tool. Claude Code is built for codebase work, not market research, and the read-only-by-default permission model means you will be approving web fetches one at a time. Use this surface only if the brief is going into a docs repository as a committed file with a PR.

**In Claude Cowork.** You point Cowork at a folder called `Accounts/` and tell it to research the company and save the brief. It does the research in Chrome, writes `Accounts/Acme/brief-2026-05-16.md` directly into your folder, and you can ask it to do the same for ten more accounts on a weekly schedule. This is the right surface the moment the brief needs to live as a file alongside other files for the same account.

The decision is not about which surface is "smarter." It is about where you want the output to land.

---

## The mistakes that send people to the wrong surface

1. **"Claude.ai chat can read my files on disk."** No. The web and mobile apps cannot touch your local filesystem. OS-level access requires Claude Desktop with Cowork, or Claude Code in a terminal. If your task starts with "look at my folder," chat is the wrong starting point.
2. **"Cowork runs in the cloud."** No. The agent loop and file I/O run natively on your device; only code execution runs inside an on-device isolated VM. That is why Cowork can see your files — and why Cowork stops working when the Desktop app is closed.
3. **"Claude Code is only for software engineers."** True for almost everyone. If you are not working in a code repository, use Cowork or chat instead. Do not pick Code just because it sounds more powerful.
4. **"Memory works the same everywhere."** No. Claude.ai chat has auto-summarised cross-chat memory; Claude.ai Projects have a separate per-project memory; Cowork Projects have their own memory plus connected files; Claude Code has no automatic personal memory and relies on a `CLAUDE.md` you write. Picking a surface for a long-running project means picking a memory model.
5. **"Scheduled tasks run anytime."** In Cowork, scheduled tasks only run while the computer is awake and the Desktop app is open. Claude Code scheduled runs use Anthropic-managed infrastructure and persist when the computer is off. If "runs overnight while my laptop is closed" matters, that picks the surface for you.

---

## The decision rule

Three questions, in order. Stop at the first "yes."

1. **Does the task need to read or write files in a folder on your machine?** → Cowork.
2. **Does the task happen inside a code repository?** → Claude Code.
3. **Everything else** → Claude.ai chat.

That is the whole rule. Memorise it; almost every Claude task you will ever do routes cleanly through one of those three questions.

---

## What changes the day you apply this

You stop fighting the surface. Tasks finish in one tool instead of getting half-done in chat and then re-attempted in Cowork. You feel the friction (permission prompts, missing scheduler, no file access) as a signal that you opened the wrong product — not as a sign that Claude cannot do what you asked.

---

**Next lesson in the Foundation track:** F-02 — Write a CLAUDE.md that survives multiple sessions.
