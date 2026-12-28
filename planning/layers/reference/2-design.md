# Layer 2. Design

Goal: the user sees the shape of all the code while it is still small, outside and inside. The result
is a contract: in layer 4 the agent may not leave it.

## Steps

Three steps, one screen each. More detail does not mean more stops: ask everything about a screen in one
question.

**1. `2-design/1-shape.md`: the shape of the code**
- Draw a tree by file: the new and changed types, their methods, who calls whom, a few words about each.
  Include internal and nested types. Leave out small helpers. Mark what already exists.
- Under the tree, say how failure travels: what a method returns when it cannot do its job (`null`,
  `Option`, `Result`, an exception, a placeholder), and who turns that into an error.
- Say in one line who calls this code: only this project, or strangers too. Checks, comments and the
  public API follow from it.
- The tree is also the list of new names. A name says what the thing does. Avoid vague words such as
  Builder, Manager, Helper, Order.
- Ask: "What do you want to change: a name, the structure, or how it fails?" After the answer, write the
  types and files to `index.md` under `Names`.

**2. `2-design/2-edge-cases.md`: what can go wrong**
- One table: case, what happens. Five rows at most. Take the cases that change the code.

**3. `2-design/3-sample.md`: real code**
- Show code as it will be in the project, with its comments and checks: the entry point, and the one
  method with the hardest logic. At most 40 lines together. This is one sample for the whole piece, not
  one for each file.
- Before you show it, compare it with every decision in `index.md`.
- The writer copies its style. So it follows the rules of the project, and it has nothing that nobody
  needs: no comment that repeats a name, no check that cannot fail.
- Ask: "What would you correct here at review?" Each correction is a rule for all the code. Write it to
  `index.md` under `Code rules`, and do not ask about the same thing again.
- Skip this step only if the piece has less than about 100 lines of new code. Then say so.

If the tree does not fit on one screen, split the feature into pieces, usually one for each PR. Name the
files `1a-…`, `1b-…`. The largest piece gets a screen of its own: it must not be one line next to two
small ones. Later pieces need step 3 only if their code is of a new kind.

## Questions this layer must close

Go through the whole list yourself. Ask the user only about what is costly to change later. For the rest,
write an assumption, or "no choice, because…" in the step file. Never skip a line in silence.

| Topic | Question |
|---|---|
| Audience | Who calls this code: only this project, or strangers too? Checks, docs and public API follow from it. |
| Responsibility | Who knows about what? Does any part know something it should not? |
| Branching | Where does the code choose between cases? Is it one place? |
| Shared or separate | Does one type or function serve two different flows? Should it? |
| Place | In which file does each new type live? |
| Reuse | Does the project or a library already do this? |
| Failure | What does a function return when it cannot do its job? Is it the same everywhere? |
| Errors | Who reports an error, and where does the user see it? |
| Dependencies | Do we add a library? Why not without it? |
| Size | How many lines of code and of tests? Can it be simpler? |

### Learned questions

Questions that a past review showed were missing. See "Review" in `4-build.md`.

- None yet.

## Before you ask

- Look at past decisions first: `AGENTS.md`, `CLAUDE.md`, and similar code in the project.
- Do not recommend an option that breaks a rule the user already gave.
- Similar code is not proof that the user likes it. If you copy a habit from it, show it in the sample.

## End of the layer

Show on one screen:

1. The assumptions, so the user can correct them.
2. The size per file: lines of code, lines of tests. Count from the tree. Mark it as an estimate.
3. If the code is over about 400 lines, a way to split it into PRs or to make it simpler.

After approval, the layer is closed. Go to `3-plan.md`.
