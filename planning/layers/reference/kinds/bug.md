# Layer 1 for a bug

Goal: fix the cause, not the symptom. **Do not propose a fix before you reproduce the bug and prove
its cause.**

## Step 1. `1-align/1-reproduce.md`: reproduce

- Find the smallest way to see the bug. A failing test is best.
- Show three things: what happens, what should happen, and the command with its real output.
- If you cannot reproduce it, say so. List what you tried and ask for the one fact you need.
- If the reproduction is clear and there is nothing to decide, show it together with step 2.

## Step 2. `1-align/2-cause.md`: the cause

- Draw the path from the symptom to the line that causes it. Show that code.
- Say how you proved it: "with this line changed, the test passes". If it is a guess, call it a guess.
- Search for the same mistake in other places. List each place.
- Typical question: do we fix the other places too?

## Step 3. `1-align/3-fix.md`: where to fix

- Show 1 to 3 places or ways to fix it. For each: what it costs and what it can break.
- Say which options remove the cause and which only hide the symptom.
- Say what comes next: "after your ok I write the plan and the code".

## After layer 1

- Open layer 2 only if the fix adds or changes a type, a public signature, a file, a dependency or
  the flow, or if it is longer than about 100 lines. Otherwise write the reason in `index.md` under "Skipped".
- Layer 3 is one part. The reproduction becomes a regression test in it.
- If the plan has one part and no new decisions, do not stop after it. Step 3 already approved it.
