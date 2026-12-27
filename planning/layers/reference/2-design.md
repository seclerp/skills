# Layer 2. Design

Goal: the user approves the shape of the code while it is still small. The result is a contract: in
layer 4 the agent may not leave it.

## Steps

**1. `2-design/1-skeleton.md`: types and signatures**
- Show all new and changed types, public functions and their signatures. No bodies.
- One line per item says what it is responsible for.

**2. `2-design/2-structure.md`: where it lives**
- Draw how the data goes through the skeleton. Use the flow from layer 1.
- One table: file, what changes. Name existing code that we reuse.

**3. `2-design/3-edge-cases.md`: what can go wrong**
- One table: case, what happens. Five rows at most. Take the cases that change the code.

**4. `2-design/4-hard-parts.md`: difficult logic**
- Pseudocode for the 1 to 3 functions where the logic itself is a decision.
- Skip the step if there are none.

If the skeleton does not fit on one screen, split the feature into pieces. Do steps 1 to 4 for one
piece, then take the next. Name the files `1a-…`, `1b-…`.

## Questions this layer must close

Go through the whole list. For each line, ask the user, write an assumption, or write "no choice,
because…" in the step file. Never skip a line in silence.

| Topic | Question |
|---|---|
| Responsibility | Who knows about what? Does any part know something it should not? |
| Branching | Where does the code choose between cases? Is it one place? |
| Shared or separate | Does one type or function serve two different flows? Should it? |
| Place | In which file does each new type live? |
| Reuse | Does the project or a library already do this? |
| Errors | Who reports an error, and where does the user see it? |
| Dependencies | Do we add a library? Why not without it? |
| Size | How many lines of code and of tests? Can it be simpler? |

### Learned questions

Questions that a past review showed were missing. See "Review" in `4-build.md`.

- None yet.

## Before you ask

- Look at past decisions first: `AGENTS.md`, `CLAUDE.md`, and similar code in the project.
- Do not recommend an option that breaks a rule the user already gave.

## End of the layer

Show on one screen:

1. The assumptions, so the user can correct them.
2. The size: lines of code, lines of tests. Mark it as an estimate.
3. If the code is over about 400 lines, a way to split it into PRs or to make it simpler.

After approval, the layer is closed. Go to `3-plan.md`.
