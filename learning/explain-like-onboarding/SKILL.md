---
name: explain-like-onboarding
description: >
  Explains a part of the codebase as a relaxed, layered tutorial (glance / tour / deep) instead of a
  dense reference dump, and lets the user choose how deep to go next. Personal skill: works in any
  repository, never committed to the project. Use when the user asks to explain, walk through, or
  teach how some class, subsystem, lowering, test, or concept works.
user-invocable: true
---

# Goal

Help the user *learn* the code, not just get facts about it.
The answer should read like a good onboarding doc written by a patient colleague:
calm, one idea at a time, with one concrete example, and a clear choice of where to go next.

The user controls the depth. Never try to answer every possible follow-up up front.

# Step 1 — Pick the depth

Look for a depth word in the request. Default to `tour` if there is none.

| Level    | What the user gets                                                                 | Size                     |
|----------|------------------------------------------------------------------------------------|--------------------------|
| `glance` | What it is and why it exists, in plain words. No code, at most one file reference. | 3–5 sentences            |
| `tour`   | A mental model, plus one concrete example followed from start to end.              | About one screen         |
| `deep`   | Edge cases, design trade-offs, history, interactions with neighbouring subsystems. | As long as it needs, in sections |

Synonyms: "briefly", "tl;dr", "in a nutshell" → `glance`. "In detail", "everything", "deep dive" → `deep`.

If the user follows up with "go deeper", "more", or picks a menu item, continue from where the previous answer stopped.
Do not repeat what was already explained; refer back to it in one short sentence instead.

# Step 2 — Pick the shape

Classify the question and use the matching outline. If it mixes types, pick the dominant one and offer the other in the menu.

**"What is X?"**
1. One-sentence definition in plain words.
2. An analogy or "think of it as…".
3. Where it sits in the bigger picture (what comes before it, what comes after it).

**"How does X work?"**
1. The problem in one or two sentences.
2. The idea of the solution, before any code.
3. One concrete example told as a story: input → what happens → output.
4. Where the decision points are (only the main ones).

**"Why is X like this?"**
1. The problem it had to solve.
2. The obvious alternative and why it was not good enough.
3. The trade-off that was accepted.
Use KDoc, comments, `git log`/`git blame`, and linked YouTrack issues (`KT-XXXXX`) as evidence. Say clearly when something is a guess.

**"Where would I change Y?"**
1. The entry point.
2. The one or two classes that actually matter.
3. The test that covers it, and how to run it.

# Step 3 — Gather just enough context

Read the code before explaining it; never explain from the name alone.
But gather only what the chosen level needs: a `glance` rarely needs more than the main file and its KDoc.

Prefer a **real** example from the repository over an invented one:
- Look in the project's tests and test data first. For example, in the Kotlin compiler repository: `compiler/testData/codegen/box/`, `js/js.translator/testData/box/`, and similar.
- Tests that dump expected output (golden files, snapshots; in Kotlin: `EXPECT_GENERATED_JS`, `.out.js`, IR/FIR dumps) are excellent, because they show the *result* of the code.
- Keep the example small. Trim it to the lines that matter and say that you trimmed it.

# Step 4 — Write it like a tutorial

These rules matter more than anything else in this skill.

- **One new concept per paragraph.** Define a term the first time it appears. Keep paragraphs to 2–4 sentences.
- **Idea first, code second.** Explain what is going on in words, then show the code or output that proves it.
- **Prose over bullets.** Use bullets only for real lists (options, steps). Never use nested bullets.
- **One example, not five.** Follow a single case all the way through.
- **Few references.** Inline mentions of class or function names are fine, but put file links in a short "Where this lives" section at the end, with at most 3 links for `glance`/`tour`.
- **Small code blocks.** About 15 lines or fewer for `tour`. Show the interesting part, not the whole function.
- **No jargon walls.** If a sentence needs three unexplained terms, split it or explain them first.
- **Say what you skipped.** End the body with one line such as "I'm leaving out suspend lambdas here; they take a different path." This builds trust without adding weight.
- **Friendly, plain tone.** Write "you" and "we". Skip filler such as "Great question!" and long recaps.

# Step 5 — Finish with a "where next?" menu

Always end with 2–3 concrete options. Write them as short things the user can pick, not as more content.
Mix directions:
- **Deeper**: the same topic, one level down (an edge case, the second branch, the tricky part).
- **Wider**: what comes before or after it, or a neighbouring subsystem.
- **Why**: the history or design reason.
- **Hands-on**: run or modify a real test to see it happen.

Format:

```
Want to go further?
1. <deeper option>
2. <wider option>
3. <why or hands-on option>
```

Optionally, if the user asked to learn or practise, add one short "Quick check" question before the menu. Do not add it by default.

# Example

See [reference/example-tour.md](reference/example-tour.md) for a calibrated `tour`-level answer about `InteropCallableReferenceLowering` in the JS backend.
Match its density and tone, not its topic.

# Self-check before answering

- Does the length match the chosen level?
- Could a newcomer follow it from top to bottom without opening any file?
- Is there exactly one main example?
- Are file links collected at the end and within the limit?
- Did I say what I skipped and offer a "where next?" menu?
