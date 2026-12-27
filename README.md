# Skills

A collection of personal, cross-agent skills designed to enhance productivity and streamline developer workflows across **Claude Code**, **Codex CLI**, and **Junie**.

## Structure

```text
skills/
├── git/
│   └── commit-changes/    # Splits local changes into approved, convention-following commits
│       └── SKILL.md       # Analysis, convention discovery, approval gate, commit workflow
├── kotlin/
│   └── kt-add-test/       # Converts Kotlin snippets/issues into compiler testData tests
│       ├── SKILL.md       # Core classification & execution workflow
│       └── reference/     # Directives and testData directory mappings
├── learning/
│   └── explain/           # Explains code on one screen: real example, chain, one rule
│       ├── SKILL.md       # Hard rules, what to show per question, "I don't get it" mode
│       └── reference/     # Two short example answers
├── planning/
│   └── layers/            # Takes a task from idea to code in user-approved layers
│       ├── SKILL.md       # Hard rules, kinds of work, step format, files, writing style
│       └── reference/     # One file per layer and per kind of work, index template, example
└── prompting/
    └── create-prompt/     # Turns raw thoughts into WHAT-only briefs for planning agents
        ├── SKILL.md       # Workflow, hard rules, and brief architecture
        └── reference/     # WHAT-brief templates and WHAT-ness checklist
```

## Catalog

### Git

- **[`git/commit-changes`](./git/commit-changes)**
  - **Purpose:** Turns the current working tree into a clean, reviewable series of commits: analyzes local changes, proposes a logically split commit list, waits for explicit approval, then commits.
  - **Key Features:**
    - **Convention Discovery:** Follows user instructions, repo guidelines (`AGENTS.md`, `CONTRIBUTING.md`, …), commit tooling config and `git log` style; falls back to one-line Conventional Commits without trailers.
    - **No Co-Authorship:** Never adds `Co-authored-by` trailers, even if the repository's guidelines or history use them; only an explicit user request overrides this.
    - **Logical Grouping:** One logical change per commit, each buildable on its own; lockfile hunks follow the manifest changes that caused them; refactors → features/fixes → docs.
    - **Approval Gate:** Nothing is committed until the user approves unconditionally; questions, concerns or "ok, but…" trigger a revised full proposal instead.
    - **Non-Destructive Splits:** Splits files across commits at the index level only, never touching working files; no amend, rebase, push or `--no-verify` unless asked.

### Kotlin

- **[`kotlin/kt-add-test`](./kotlin/kt-add-test)**
  - **Purpose:** Converts an arbitrary Kotlin code snippet (or a `KT-XXXXX` YouTrack issue ID) into a correctly-placed, correctly-annotated compiler test file under `compiler/testData/` within any checkout or worktree of the Kotlin compiler repository.
  - **Key Features:**
    - **Intelligent Classification:** Distinguishes between `codegen/box`, JVM-specific `codegen/boxJvm`, `diagnostics/tests`, `ir/irText`, and bytecode tests, enforcing proper placement rules (such as redirecting away from `js/js.translator/testData`).
    - **Directive Inference:** Automatically infers and injects required header directives (`WITH_STDLIB`, `WITH_REFLECT`, `WITH_COROUTINES`, `TARGET_BACKEND`, `RUN_PIPELINE_TILL`, `FILE`/`MODULE`, etc.).
    - **YouTrack Integration:** Can fetch issue details and derive reproduction snippets directly from YouTrack when only an issue ID is provided.
    - **Mandatory Test Regeneration:** Always runs `./gradlew generateTests` right after writing the test, so the new file is registered in the generated runners.
    - **Safety-First Gradle Gate:** Stops and requests explicit user confirmation before executing the targeted test or any other Gradle command.

### Learning

- **[`learning/explain`](./learning/explain)**
  - **Purpose:** Explains code, a change, a bug or a concept on one screen, starting from a real example instead of a description of the system.
  - **Key Features:**
    - **Check First:** Opens the code and follows the example through it before writing; anything unchecked is marked as a guess.
    - **Small by Design:** At most 200 words and 3 new terms; everything else goes into a "Next" menu.
    - **What to Show per Question:** Before and after, a chain with real values, or expected versus actual, picked by the kind of question.
    - **"I don't get it" Mode:** Finds the unclear part, checks the claim again and shows a smaller, different example instead of repeating the text.
    - **Writing Style:** About 80% ASD-STE100, no analogies or metaphors.

### Planning

- **[`planning/layers`](./planning/layers)**
  - **Purpose:** Takes a coding task from idea to code in four layers (align → design → plan → build), so the user makes every important decision before the code exists and only names and style are left for code review.
  - **Key Features:**
    - **Approval Gate:** Stops after every step; a question or "ok, but…" is not approval. Steps with nothing to decide are merged, so there are no empty "ok"s.
    - **Kinds of Work:** Separate first layers for features, bug fixes (reproduce → cause → where to fix), refactoring and research; bug fixes open the design layer only if the structure changes.
    - **Skeleton as a Contract:** The design layer ends with approved types, signatures, files and flow; the build layer may not add public items, files or dependencies outside it.
    - **Fresh-Session Handoff:** All decisions live in `.work/<task>/index.md`, so a new agent continues from zero with `/layers`; the folder is deleted after the merge.
    - **Learned Questions:** A fundamental problem found in review becomes a new mandatory question for the design layer.
    - **Writing Style:** About 80% ASD-STE100, one screen per step, one example through all layers.

### Prompting

- **[`prompting/create-prompt`](./prompting/create-prompt)**
  - **Purpose:** Turns unstructured thoughts into a structured, self-contained statement of **what** should be done — goal, background, desired outcome, acceptance criteria, scope, constraints, and open questions — for a downstream planning agent to turn into a **how**.
  - **Pipeline Position:** `raw thoughts → create-prompt → WHAT brief → planning agent → plan → review → implementation → review`.
  - **Key Features:**
    - **No Solution Prescription:** Hard rule against step-by-step logic, signatures, file-edit instructions, and build/test commands; user-mandated solution details are demoted to labelled constraints.
    - **Ask, Don't Invent:** Ambiguity is either raised as focused questions or surfaced under *Open Questions for the Planner*, never silently guessed; false premises in the user's input are corrected.
    - **Orientation Recon (read-only):** Grounds subsystem names, entry points, current behaviour, and a verifiability surface — vocabulary, not design; prior art is reference-only.
    - **WHAT-ness Gates:** Rejecting checklist — no prescription, design space left open, observable acceptance criteria, unknowns surfaced — plus a ~40–80 line target to stop volume dragging the brief into HOW.
    - **Zero-Clutter Delivery:** Emits only the brief, inline or written cleanly to a file (e.g. `prompt.md`).

## Installation & Setup

To maximize efficiency and maintain a single source of truth across agents, install skills by creating directory symlinks from your personal agent skill directories to the checked-out skills in this repository.

### Installing `kt-add-test`

```bash
# Canonical location (e.g. for Claude Code)
mkdir -p ~/.claude/skills
ln -sfn ~/Pets/skills/kotlin/kt-add-test ~/.claude/skills/kt-add-test

# Codex CLI
mkdir -p ~/.codex/skills
ln -sfn ~/.claude/skills/kt-add-test ~/.codex/skills/kt-add-test

# Junie
mkdir -p ~/.junie/skills
ln -sfn ~/.claude/skills/kt-add-test ~/.junie/skills/kt-add-test
```

### Installing `commit-changes`

```bash
# Canonical location (e.g. for Claude Code)
mkdir -p ~/.claude/skills
ln -sfn ~/Pets/skills/git/commit-changes ~/.claude/skills/commit-changes

# Codex CLI
mkdir -p ~/.codex/skills
ln -sfn ~/.claude/skills/commit-changes ~/.codex/skills/commit-changes

# Junie
mkdir -p ~/.junie/skills
ln -sfn ~/.claude/skills/commit-changes ~/.junie/skills/commit-changes
```

### Installing `explain`

```bash
# Canonical location (e.g. for Claude Code)
mkdir -p ~/.claude/skills
ln -sfn ~/Pets/skills/learning/explain ~/.claude/skills/explain

# Codex CLI
mkdir -p ~/.codex/skills
ln -sfn ~/.claude/skills/explain ~/.codex/skills/explain

# Junie
mkdir -p ~/.junie/skills
ln -sfn ~/.claude/skills/explain ~/.junie/skills/explain
```

### Installing `layers`

```bash
# Canonical location (e.g. for Claude Code)
mkdir -p ~/.claude/skills
ln -sfn ~/Pets/skills/planning/layers ~/.claude/skills/layers

# Codex CLI
mkdir -p ~/.codex/skills
ln -sfn ~/.claude/skills/layers ~/.codex/skills/layers

# Junie
mkdir -p ~/.junie/skills
ln -sfn ~/.claude/skills/layers ~/.junie/skills/layers

# Keep task files out of git in every repository
echo '.work/' >> ~/.config/git/ignore
```

### Installing `create-prompt`

```bash
# Canonical location (e.g. for Claude Code)
mkdir -p ~/.claude/skills
ln -sfn ~/Pets/skills/prompting/create-prompt ~/.claude/skills/create-prompt

# Codex CLI
mkdir -p ~/.codex/skills
ln -sfn ~/.claude/skills/create-prompt ~/.codex/skills/create-prompt

# Junie
mkdir -p ~/.junie/skills
ln -sfn ~/.claude/skills/create-prompt ~/.junie/skills/create-prompt
```

Symlinking the directory ensures any improvements or updates are immediately available across all agents and worktrees without manual synchronization.
