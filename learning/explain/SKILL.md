---
name: explain
description: >
  Explains code, a change, a bug or a concept on one screen: a real example first, then how one thing
  becomes the other, then one rule. Uses short, simple sentences (about 80% ASD-STE100). When the user
  did not understand, finds the unclear part and shows a new example. Use when the user types
  /explain, asks to explain, walk through or teach something, says "explain like onboarding", "in
  simple words" or "with examples", or says "I don't get it" about an explanation.
user-invocable: true
---

# Explain

The user understands one thing. The test: they can say what happens in a similar case.

## Hard rules

1. **Check first, then write.** Open the code now, even if you read it earlier. Follow your example
   through it. Run it if that is cheap. Mark each thing you did not check as a guess.
2. **Example first.** Start with real code or real values, not with a description of the system.
3. **One screen.** At most 200 words, plus code. Put the rest in the menu.
4. **At most 3 new terms.** A term is new if the user did not use it. Explain it in the sentence where
   it first appears. If you need more terms, the topic is too big: explain one part.
5. **Answer only the question.** Do not explain the whole system around it.
6. **No analogies and no metaphors.** The user then has to decode the metaphor too. Use the real name
   from the code.

## Build the answer

**1. Name the gap.** Say to yourself in one sentence what the user does not know. If the request can
mean two different things, ask one question.

**2. Pick one example.** Look in the tests and their expected output first. Best is a pair: two cases
that look the same but end differently, or the code before and after. Cut it to about 15 lines and say
that you cut it. If there is no real example, write one and say so.

**3. Pick what to show.**

| Question | Show |
|---|---|
| What is X? | The same code with X and without X |
| How does X work? | Input → each step with real values → output |
| Why is X like this? | The simple version, where it breaks, the real version |
| Why does it fail? | Expected value, actual value, the line where they split |
| What did you change? | Code before → code after, and what now behaves differently |
| Where do I change Y? | The entry point, the 1 or 2 places that matter, the test |

**4. Write it in this order.**

1. The question as a title.
2. The example.
3. What happens in it: a chain `A → B → C`, or a table with real values.
4. **Rule:** one sentence that is true for the other cases too.
5. **Skipped:** one line about what you left out.
6. **Next:** 2 or 3 things the user can pick.

Put file links in the text only where the user needs to open the file. At most 3.

See `reference/example.md` for the right size and tone.

## "I don't get it"

The last explanation failed. Do not repeat it in other words, and do not make it longer.

1. **Find the unclear part.** If the user quotes something, it is that. If you cannot tell, list the
   steps of your explanation by number and ask which one is unclear.
2. **Check your claim again in the code.** The explanation can be wrong. If it is, say that first.
3. **Take a smaller, different example.** Use pseudocode or a table with real values.
4. **Explain only that part.** Then ask if the rest is clear now.

## More detail

For "in detail" or a picked menu item, show the next screen, not a longer one. If the topic needs
several screens, list the parts first, show part 1 and stop. Do not repeat earlier parts.

## Writing

Write about 80% of the way to ASD-STE100. Use English by default. If the user writes in another
language, use that language.

- One idea per sentence. At most 20 words. Active voice.
- One word for one thing. Do not switch synonyms.
- At most 3 sentences per paragraph and 5 items per list. No nested lists.
- Use a plain word, unless it is the real name of something in the code.
- No greeting, no "let's walk through", no summary at the end.
- Never cut a condition, a number or a doubt to make the text shorter.
