# Layer 1 for a feature

Goal: the user and the agent agree on what to build and where it ends. No signatures yet.

## Step 1. `1-align/1-task.md`: the task

- Show what happens today and what will happen after. Use one small, real example.
- This example goes through all layers. Pick one that touches the whole feature.
- Typical question: how does the user of the feature use it?

## Step 2. `1-align/2-flow.md`: the flow

- Draw the path of the data in 3 to 6 steps. Mark what is new.
- Check real facts first: run the tool, read the API, open a real file. Show what you found.
- Typical question: who does the new part, our code or something that exists?
- Show alternatives only if a reasonable engineer could pick them.

## Step 3. `1-align/3-scope.md`: the scope

- List what we do not do now.
- If the work is large, offer to split it into PRs. Each PR must be useful alone.
- Ask about rules the user cares about: safety, permissions, compatibility.

The layer ends when nothing about the behaviour is open. Go to `../2-design.md`.
