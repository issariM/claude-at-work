# Write a CLAUDE.md that survives multiple sessions

**Lesson F-02 — Foundation track**
**Surfaces:** Claude Code, Claude Cowork (any workflow where Claude reads files from a project folder)
**Reading time:** ~6 minutes
**You will be able to:** write a CLAUDE.md that removes the need to re-explain your project every conversation and stops Claude from drifting into generic behavior.

---

## The problem most people don't see

Open the same Claude project on Monday and again on Friday. Friday's Claude does not remember what you decided on Monday. It rebuilds context from scratch — your goal, your audience, your constraints, your tone — and the answers drift.

The fix is not "longer prompts." The fix is a **CLAUDE.md** sitting in the project folder. Claude Code reads it at the start of every session (documented behavior). Cowork reads it when you open a folder in a session — verifiable by placing one in your own project folder and observing. It is the one file that converts a series of forgetful conversations into a project with continuity.

Most CLAUDE.md files fail for one of three reasons: too generic to constrain behavior, too long to actually be read, or full of aspirations instead of instructions. This lesson shows what a working one looks like.

---

## What a CLAUDE.md actually is

It is a Markdown file named exactly `CLAUDE.md`, placed at the root of your project folder. When you open a session in that folder, Claude reads it before responding to your first message. Everything you put in it applies to every conversation in that folder, without you typing it again.

---

## Anatomy — the six sections that earn their place

A CLAUDE.md that works has six sections. Anything else is decoration.

### 1. Project goal

One paragraph. What this project is trying to produce, for whom. If you cannot write it in one paragraph, your project does not have a goal yet — fix that before writing CLAUDE.md.

### 2. Constraints — never violate

Hard rules. Facts that are not true, things that must not be fabricated, lines that should never be crossed. Lead with "Never" or "Do not." This section is the one Claude leans on when it would otherwise default to helpful-but-wrong behavior.

Example from a real project: *"No fabricated outcomes, testimonials, or case studies. If a result was not actually achieved, do not write it as if achieved."*

### 3. Master reference

The single authoritative source for facts in this project. Could be a document, a database, a folder, an external system. Claude pulls from the master reference; nothing else gets stated as fact without verification.

Order of precedence matters. List sources from most to least trusted, explicitly.

### 4. Workflow stages

Break the work into named stages, in sequence. For each stage: what it produces, what gates the next stage. This stops Claude from skipping ahead and gives you natural checkpoints.

End every stage with a standard completion line so progress is visible across sessions: `[STAGE N COMPLETE — Next: Stage N+1 — what you need to provide]`

### 5. File naming convention

How outputs should be named. Without this, files scatter across the folder under inconsistent names and you can never find anything in three months. With this, every file is locatable by pattern.

### 6. Shorthand commands

Trigger phrases that map to multi-step actions. You type `store this` and Claude knows to save the artefact to the right folder with the right name and log it. You type `honest review` and Claude knows to run a critical retrospective instead of a polite one.

Three to seven commands is the right range. More than that and you stop remembering them.

---

## Worked example — this project's CLAUDE.md

Here is the exact constraints section from the CLAUDE.md governing the project you are reading right now:

```markdown
## Constraints — never violate

1. **No fabricated Claude features.** Every claim about what Claude, Claude Code,
   or Cowork can do must be verifiable in Anthropic documentation or demonstrable
   in the current session. If unsure, label "verify before publishing" and flag it.
2. **No fabricated outcomes, testimonials, or case studies.** If a result was not
   actually achieved, do not write it as if achieved.
3. **No "world number one" claims as fact.** The vision is internal motivation,
   not marketing copy.
4. **No lessons before the curriculum spine slots them.** Lessons written in
   isolation create inconsistent depth and overlap.
```

Notice three things: each rule starts with "No"; each rule has a "why" embedded in it; the language is closer to a legal contract than to a wish list. That tone is what makes Claude take it seriously.

---

## The four mistakes that kill a CLAUDE.md

1. **Aspirations instead of instructions.** "Claude should be helpful and produce great work" is not a CLAUDE.md — it is a feeling. Specific behaviors, specific limits, specific outputs.
2. **No "read this every session" instruction.** Add one explicit line at the top: *"Read this file fully before doing any work in this folder."* Without it, longer CLAUDE.md files get skimmed.
3. **Too long.** Long CLAUDE.md files get skimmed instead of read. In practice, very large files also risk parts being deprioritized as Claude manages its working context — keep it lean. If yours grows past a few hundred lines, split rules into a `rules/` subfolder and keep CLAUDE.md as the index.
4. **Never updated.** Decisions you made in week 1 are wrong by week 6. Treat CLAUDE.md as a living file. When a decision changes, log it in the project's log folder and update CLAUDE.md the same day.

---

## A starter template you can copy

```markdown
# CLAUDE.md — [Project Name]

Read this file fully before doing any work in this folder.

## Project goal
[One paragraph: what this project produces, for whom.]

## Constraints — never violate
1. [Hard rule, starting with "No" or "Do not"]
2. [Hard rule]
3. [Hard rule]

## Master reference
Authoritative sources, in order of precedence:
1. [Most trusted]
2. [Next]
3. [Next]

## Workflow stages
| Stage | Name | Output | Gate to next stage |
|---|---|---|---|
| 1 | [Name] | [What it produces] | [What signals completion] |
| 2 | ... | ... | ... |

End every stage with: [STAGE N COMPLETE — Next: Stage N+1 — what to provide]

## File naming convention
- [Outputs]: `[pattern]`
- [Logs]: `[pattern]`

## Shorthand commands
- "[phrase]" → [what Claude should do]
- "[phrase]" → [what Claude should do]
```

Fill in the bracketed placeholders. Resist the urge to add sections that are not on this list — every extra section dilutes the ones that matter.

---

## What changes the day you ship this

In practice, this means you stop re-explaining your project, Claude stops drifting into generic helpfulness, outputs land in predictable places under predictable names, and decisions you made in week one are still in force in week six. That is the return on a CLAUDE.md.

---

*Next: F-03 — Design a folder structure Claude can navigate.*
