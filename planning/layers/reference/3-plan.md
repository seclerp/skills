# Layer 3. Plan

Goal: a plan so complete that an agent with no other context can write the code. The user only skims
it, so it must not contain anything new for them.

## Rules

- **No new decisions.** Each item follows from a decision, an assumption or a step file, and names it.
- **A gap sends you back.** If something is not decided, stop. Ask one question in the layer that owns
  the topic. After the answer, update that step file and `index.md`, then continue the plan.
- **No new types or files.** Each one in the plan is on the `Names` list in `index.md`. If one is missing,
  ask the user first.
- **Every decision reaches the writer.** For each part, go through all of `index.md`, not only the
  decisions that started the part. List each one that its code must follow, and all `Code rules`.
- **One part is one commit.** It builds and its tests pass without the later parts.
- **Check the plan against the real code.** Open each file you name. Run the example by hand if you
  can. This is where gaps show up.

## Level of detail

A weaker model writes the code from this plan. Give it detailed instructions, not code.

| Write in the plan | Leave to the writer |
|---|---|
| What to build and in which file | Small private helpers and names of locals |
| Classes, methods and how failure travels, from 2-design/1-shape | Bodies of the methods |
| How it must behave, also in edge cases | How to reach that behaviour |
| Known traps, and what goes wrong | Test helpers |
| Tests as behaviour with expected results | Test code |

- **Too thin:** "Create the printer." The writer has to guess behaviour.
- **Too much:** file contents to paste. The writer only copies, and mistakes in the plan stay hidden.
- **Right:** "The printer shows the type of the operands, not of the result: for `Less` the result is
  always `Boolean`."

## One file per part: `3-plan/<n>-<part>.md`

```markdown
# Part 3. Find the files
Decisions: D2, D8, A3, all code rules. Needs: parts 1 and 2.
Size: 180 code, 120 tests. Stop above 240 and 160.

Files
- `kbox-libraries/src/resolve.rs` (new)

Do
- Add `resolve` with the signature from 2-design/1-shape. It picks one version of each library.
- A library without a version is an error. The error names the library.

Easy to get wrong
- Versions compare by number, not as text: `1.10` is higher than `1.9`.

Do not
- Add a type or a file that is not in the design.

Tests
- Two versions of one library: the higher one wins.

Done when: `cargo test -p kbox-libraries` passes.
```

## What the user sees

The layer has one step. Show one screen, then stop:

1. A table: part, decisions, lines of code.
2. **New in the plan:** each behaviour that you wrote here and never showed in the chat. One line each.
   Compare with the chat, not with the files of layer 2. If there are none, say so.
3. This summary:

```text
Decisions covered: 9 of 9.
New in the plan: 2, listed above.
Size: 530 code, 350 tests. The estimate was 450 and 350.
```

If you write or rewrite a part later, show what is new in it. If nothing is new and the size holds, say so
in one line and go on without a stop. A list of file names is not enough: the user does not open them.

If the size grew by more than a third, say why and offer a simpler way.
