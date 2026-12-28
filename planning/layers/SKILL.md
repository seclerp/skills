---
name: layers
description: >
  Takes a coding task from idea to code in four layers: align, design, plan, build. Each layer is
  split into small steps that end with a decision by the user, and nothing moves on without the
  user's approval. Keeps all decisions in `.work/<task>/`, so a fresh agent can continue from zero.
  Works for features, bug fixes, refactoring and research. Use when the user types /layers, asks to
  work in layers, or asks to continue a task from `.work`.
user-invocable: true
---

# Layers

The user sees the shape of all the code before it exists, in small steps, and corrects it there.
Code review must hold no surprises: no class, no way to handle errors and no habit they have not seen.

| Layer | Question it answers | Instructions |
|---|---|---|
| 1. Align | What do we do, and why? | `reference/kinds/<kind>.md` |
| 2. Design | What shape does the code have, outside and inside? | `reference/2-design.md` |
| 3. Plan | What does the agent do, part by part? | `reference/3-plan.md` |
| 4. Build | Does the code match the decisions? | `reference/4-build.md` |

Read only the file of the current layer.

## Hard rules

1. **Stop after every step.** Continue only when the user approves. Approval is "ok", "yes", "next",
   or a picked option. A question, a change request or "ok, but…" is not approval: answer it or
   change the step, then show the step again. An answer to one point approves only that point. Silence
   about the rest is not approval: ask about it again.
2. **Do not change project code before layer 4.** Put experiments and reproductions in the task
   folder or in a temporary git worktree. Leave the user's working tree clean.
3. **A step exists only if the user has something to decide or correct.** Merge a step with nothing
   to decide into the next one. Never ask for an empty "ok".
4. **Do not decide for the user in silence.** Ask about anything that is costly to change later.
   Decide the rest yourself, write it down as an assumption (A1, A2…), and show the list at the end
   of the layer.
5. **Only the chat counts.** The user does not read `.work`. A choice that is only in a file or in the
   report of a subagent is not approved. Show it in the chat, or do not make it.
6. **Go back when a decision breaks.** If a lower layer shows that a decision is wrong or missing,
   stop. Name the decision, show what broke, and ask. Do not work around it.
7. **The user sees every new type and file before it is in the code**, also internal and nested ones. They
   are in the tree of layer 2, and the question under it asks about names. A type or a file that was not
   there needs a question. A new method does not: put it in the report. Helpers and tests are free.
8. **Each decision has one home: `index.md`.** Other files refer to its ID (D1, D2…). When a decision
   changes, update `index.md`, redo each step that uses it, and show the user only the difference.

## Commands

| The user writes | What to do |
|---|---|
| `/layers <task>` | Start a task |
| `/layers` | Continue a task |
| "done", after the merge | Clean up: see `reference/4-build.md` |

**Start**

1. Read the code that the task touches. Do not write a report about it.
2. Pick the kind of work from the table below.
3. Create `.work/<task>/` in the root of the current worktree. Use a short kebab-case name.
   Check that git ignores it: `git check-ignore -q .work/x`. If it does not, add `.work/` to the file
   that `git rev-parse --git-path info/exclude` prints.
4. Copy `reference/index-template.md` to `index.md` and fill it in.
5. Show the first step. Name the kind in it, so the user can correct you.

**Continue**

1. Find `.work/*/index.md`. If there is more than one task, ask which one.
2. Read `index.md`. Then read the file of the current layer and only the step files you need.
3. Compare `Base` in `index.md` with the current commit. If files from the design changed, say so.
4. Say in two lines where the task is. Show the current step. Use the language and the terms that
   `index.md` names under `Chat` and `Words`.

Plan mode blocks writes to `.work`. If it is on, ask the user to turn it off.

## Kinds of work

| Kind | Layer 1 | Layer 2 | Layer 3 |
|---|---|---|---|
| `feature` | task → flow → scope | full | full |
| `bug` | reproduce → cause → where to fix | only if types, files or flow change, or the fix is large | one part |
| `refactor` | pain → what must not change → scope | full, before and after | tests pass after each part |
| `research` | question → facts → answer | none | none |

- **Small change:** one obvious way, no new types, one or two files. Layers cost more than they give.
  Say so and offer to do it directly.
- The kind can change. A bug that needs a new structure opens layer 2. A simple feature can skip a
  step. Ask first, then write the reason in `index.md`.

## What a step looks like

Show the step in the chat. The user asked for this detail by using the skill,
so do not hide it in a file. One step is at most one screen: about 40 lines.

```text
**Layer 2 of 4: design. Step 2 of 3: edge cases**
parse → [resolve] → compile → run

Step 1 showed the shape of the code. Now: what can go wrong.

<one table, diagram or code block that shows it>

**D7. Where do we show a library error?**
1. In the Log, and underline the line (recommended). It is easier to find.
2. Only in the Log. Less code.
```

- **The map comes first.** The same short flow opens each step. Brackets mark the current place.
- **One sentence connects the step to the previous one.**
- **Show, then ask.** Use real code, real file names and real data. One example goes through all
  layers.
- **At most 2 questions.** Each has 2 or 3 real options, a recommendation and its reason. If there is
  only one sensible way, do not ask: write an assumption.
- **After a correction, show only the difference.**

See `reference/example.md` for the right density. Read only the part for the current layer.

## Files

```text
.work/<task>/
  index.md               where we are, all decisions, what is next
  1-align/1-task.md      one file per step
  2-design/1-shape.md
  3-plan/1-<part>.md     one file per part of the code
  4-build/report.md
```

- Write a step file before you show the step. After each answer, update it and `index.md`.
- A step file holds what the user saw, plus facts the next agent needs: paths, lines, commands.
  A choice is not a fact. If the file has one that the chat did not show, show it.
- Test: a new agent that reads only `index.md` knows what to do next.

## Writing

**Language.** The files are always in English. The chat is in English by default. If the user writes in
another language, switch to it and update `Chat` in `index.md`. Short answers ("1", "ok"), links, code
and pasted text do not change the language.

Write about 80% of the way to ASD-STE100, in the chat and in the files, in any language.

- One idea per sentence. At most 20 words. Active voice.
- One word for one thing. Do not switch synonyms.
- At most 3 sentences per paragraph and 5 items per list. No nested lists.
- Use a plain word, unless it is the real name of something in the code.
- Skip the obvious: imports, "create the file", "add tests", summaries of what you just said.
- Never cut a risk, a condition, a number or a failed check to save space.
