# Layer 4. Build

Goal: code that matches the decisions. The user reads the diff quickly, because they have already seen
the types, the methods and the style.

## Write

1. Do not write the code yourself. Give each part, in order, to a subagent on a cheaper model
   than yours. This skill asks for it, so you need no other permission.
2. The subagent gets the part file from `3-plan/`, `index.md` and `2-design/`. Do not give it the chat.
   It solves local coding problems itself. If it has to guess behaviour, the plan has a gap: fix the
   plan first.
3. Tell it to follow the project rules and the `Code rules`, to copy the style of the code in
   `2-design/3-sample`, and not to commit. It must stop and report if one of the cases below happens. It
   cannot ask the user. You ask.
4. After each part, do these checks yourself, with commands:
   - "Done when" passes.
   - **Size:** count the added lines with `git diff --numstat` and compare them with the part file.
   - **Shape:** list the types and files in the diff and compare them with `Names`.
5. If a check fails, stop before the next part. If all pass, mark the part in `index.md` and go on
   without a stop, so a new session can continue from there.
6. Commit only if the user or the project rules say so.

**Stop and ask if:**
- a decision does not work in the real code;
- you need a type, a file or a dependency that is not in the design;
- the code grows more than a third over the plan. Say what grew, and offer a simpler way;
- a test can pass only if the behaviour changes.

Nothing else is a reason to stop. Decide it and put it in the report. If you have more than one question,
finish what does not depend on the answers, then ask all of them at once.

## Check

Start two subagents with a clean context, on a smarter model than the writer's: yours or better. This
skill asks for it, so you need no other permission. Neither of them wrote the code. Do not give them the
chat. One reviewer for both jobs finds bugs and forgets the design, so keep the jobs apart.

Start both at the same time. First save the diff to a file and make two copies of the code outside the
project, one for each reviewer. A reviewer reads and runs only its own copy. So the writer can fix the
project while they work.

**Reviewer 1: the design.** It gets `index.md`, `2-design/`, the project rules and the diff. It returns:
1. A table with every decision, assumption, name and code rule: the `file:line` that follows it, or
   "broken", or "not used". "Yes" without a line is not an answer.
2. Everything in the code that the design does not show: types, methods, ways to return a failure,
   placeholders, habits that repeat.
3. What the author of these decisions would object to, and what can be removed or made simpler.

**Reviewer 2: the behaviour.** It gets the same and the plan. It returns:
1. Cases where the code does the wrong thing.
2. Tests that would not fail if the code were broken. To find them, it breaks the code in many places and
   runs the tests on each. Tell it to do this once, in the background and in one more copy, while it
   checks other things. It lists every break that no test caught, and marks the ones it has no input for
   as "not confirmed". It does not start a second run to confirm them.

**Do not wait for the second report.** When one reviewer is done, send its findings to the writer at once.
Send the findings of the other one when they come. The code may have changed by then, so first check that
each finding still holds.

Check each finding. A broken decision or rule: the writer fixes it everywhere, not only on that line.
Something that the design does not show: remove it, or put it in the report. Never drop such a finding in
silence. When the findings of both reviewers are fixed, run the checks of each part again.
If you cannot start a subagent or choose its model, do the closest thing and say so in the report.

## Report: `4-build/report.md`

Show it in the chat, on one screen, **before** you open a PR or call the work ready:

```text
Decisions: 9 of 9 done.
Not in the design: 1
  - DownloadLock, a new class. Two downloads of one file broke the file.
Decided without you: 1
  - The Log was silent during a download. Now it says "Downloading 2 libraries".
Size: 560 code, 340 tests. Plan: 530 and 350.
Tests: pass. The example prints Hello.
Not checked: Windows.
Read with care: resolve(). It picks versions.
```

- Collect "Not in the design" and "Decided without you" from the reports of all subagents. Leave none out.
- "Read with care" names 1 to 3 places where a mistake is expensive: data loss, access rights, public
  API, hard logic. The user has seen the code of each in layer 2. If not, layer 2 missed it: say so.
- Say what failed or was not checked. Never leave it out.

## CI

After each push, do not make the user wait for CI.

1. Start the wait for CI as a background command.
2. Answer the user at once and say that CI is still running. Do not call it passed.
3. When CI ends, say the result in one line. If it failed, find the cause and fix it.

## Review

A correction by the user is a rule, not a request for one line.

1. Write it to `index.md` under `Code rules`.
2. Fix every place in the branch that breaks it, in one go. Then look for the next thing of the same kind
   and fix that too, before the user finds it.
3. If it is about structure or behaviour, layer 2 missed it. Show the new shape first, then fix the code.
   Add the missing question to "Learned questions" in `2-design.md` and say so in one line. Use general
   words, with no names from the project.

## Clean up

Do this only when the user says the task is done. If there is a PR, check that it is merged.

1. Find decisions that will matter later. Offer a place for each: `README`, `docs/`, `AGENTS.md`, or
   an issue for each item in "Later". `Code rules` usually belong in `AGENTS.md`.
2. Show the list and wait for approval. `.work` is not in git, so a deleted file cannot come back.
3. Save what the user approved. Then delete `.work/<task>/`. Do not touch other tasks.
4. If `.work` is now empty, delete it too.
