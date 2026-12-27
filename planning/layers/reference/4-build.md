# Layer 4. Build

Goal: code that matches the decisions. The user reads the diff quickly, because the types, the files
and the flow are already known.

## Write

1. Do the parts in order. Do not stop between parts.
2. After each part, run its "Done when" check. Then mark the part in `index.md`, so a new session can
   continue from there.
3. Follow the rules of the project. Commit only if the user or the project rules say so.

**Stop and ask if:**
- a decision does not work in the real code;
- you need something that is not in the skeleton: a public type or function, a file, a dependency, or
  a new place that branches on the case;
- the code grows more than a third over the plan;
- a test can pass only if the behaviour changes.

Small private functions are fine. Decide small things yourself and put them in the report.

## Check

Start one subagent with a clean context. This skill asks for it, so you need no other permission.
Give it `index.md`, `2-design/`, and the diff. Do not give it the chat. It answers:

1. Is each decision and assumption in the code?
2. What is in the code but not in the skeleton?
3. Which test would not fail if the code were broken?
4. Can something be removed or made simpler?

Fix what it finds. If you cannot start a subagent, do the check yourself and say so in the report.

## Report: `4-build/report.md`

Show it in the chat, on one screen:

```text
Decisions: 9 of 9 done.
Outside the skeleton: 0 items.
Decided without you: 1
  - The Log was silent during a download. Now it says "Downloading 2 libraries".
Size: 560 code, 340 tests. Plan: 530 and 350.
Tests: pass. The example prints Hello.
Not checked: Windows.
Read with care: resolve(). It picks versions.
```

- "Read with care" names 1 to 3 places where a mistake is expensive: data loss, access rights, public
  API, hard logic.
- Say what failed or was not checked. Never leave it out.

## Review

- **Names and style:** fix them.
- **Something fundamental:** this is a gap in layer 2, not only in the code. Go back, decide it with
  the user, then fix the code. Offer to add the missing question to "Learned questions" in
  `2-design.md`, so the next task asks it early.

## Clean up

Do this only when the user says the task is done. If there is a PR, check that it is merged.

1. Find decisions that will matter later. Offer a place for each: `README`, `docs/`, `AGENTS.md`, or
   an issue for each item in "Later".
2. Show the list and wait for approval. `.work` is not in git, so a deleted file cannot come back.
3. Save what the user approved. Then delete `.work/<task>/`. Do not touch other tasks.
4. If `.work` is now empty, delete it too.
