# Layer 3. Plan

Goal: a plan so complete that an agent with no other context can write the code. The user only skims
it, so it must not contain anything new for them.

## Rules

- **No new decisions.** Each item follows from a decision, an assumption or a step file, and names it.
- **A gap sends you back.** If something is not decided, stop. Ask one question in the layer that owns
  the topic. After the answer, update that step file and `index.md`, then continue the plan.
- **One part is one commit.** It builds and its tests pass without the later parts.
- **Check the plan against the real code.** Open each file you name. Run the example by hand if you
  can. This is where gaps show up.

## One file per part: `3-plan/<n>-<part>.md`

```markdown
# Part 3. Find the files
Decisions: D2, D8, A3. Needs: parts 1 and 2.

Files
- `kbox-libraries/src/resolve.rs` (new)

Do
1. Create `resolve` with the signature from 2-design/1-skeleton.
2. Follow the pseudocode in 2-design/4-hard-parts.

Do not
- Add a public type or function that is not in the skeleton.

Tests
- Two versions of one library: the higher one wins.

Done when: `cargo test -p kbox-libraries` passes.
```

## What the user sees

The layer has one step. Show one screen, then stop:

1. A table: part, decisions, lines of code.
2. This summary:

```text
Decisions covered: 9 of 9.
New decisions in the plan: 0.
Size: 530 code, 350 tests. The estimate was 450 and 350.
```

If the size grew by more than a third, say why and offer a simpler way.
