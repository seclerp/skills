# Layer 1 for a refactoring

Goal: change the shape of the code and keep its behaviour.

## Step 1. `1-align/1-pain.md`: the pain

- Show the real code that hurts. At most 20 lines.
- Name one change that is hard today and will be easy after. This is the example for all layers.
- Typical question: is this the pain the user means?

## Step 2. `1-align/2-invariants.md`: what must not change

- List it: public API, output, file formats, error messages, speed.
- For each, name the test that proves it. If there is none, say so.
- Missing tests become the first part of the plan. They describe the behaviour of today.

## Step 3. `1-align/3-scope.md`: how far we go

- Show 2 or 3 sizes, from small to large. For each: what gets better and what stays bad.

## Other layers

- **Layer 2 is the main one.** Show the skeleton before and after, side by side or as a diff.
- **Layer 3:** the tests pass after each part. Do not mix moved code and changed code in one part.
- If you find a bug, do not fix it in silence. Add it to "Later" in `index.md` and tell the user.
