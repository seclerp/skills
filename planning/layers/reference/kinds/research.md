# Layer 1 for research

Goal: an answer the user can act on. There is no code and there are no other layers.

## Step 1. `1-align/1-question.md`: the question

- Write the exact question. Say what the user will decide with the answer.
- Say how deep you go and what you leave out.
- If the request is already clear, show this step together with step 2.

## Step 2. `1-align/2-facts.md`: the facts

- One table: fact, source. A source is `file:line`, a command with its output, or a link.
- Mark what you did not check yourself.
- Typical question: which of these paths do we follow?

## Step 3. `1-align/3-answer.md`: the answer

- The answer is the first sentence.
- Then the options with their cost, and one recommendation.
- Say what could prove the answer wrong.

If the answer leads to code, change the kind in `index.md` and start its layer 1 in the same folder.
Keep the decisions and facts that still hold.
