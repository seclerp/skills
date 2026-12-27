# Examples

Copy the size and the tone, not the topic. Both come from the Kotlin/JS compiler.

## "How does it work?"

Request: "Explain how `InteropCallableReferenceLowering` works."

> **How does `InteropCallableReferenceLowering` work?**
>
> ```kotlin
> fun test(x: String?): String {
>     val r = demo { "value: $x" }   // the lambda uses x
>     return r
> }
> ```
>
> A *lowering* is one step of the compiler that rewrites code into a simpler form. Two of them touch
> this lambda:
>
> ```text
> demo { … x … }
>   → JsCallableReferenceLowering:       class test$lambda(x) { fun invoke() = … }
>   → InteropCallableReferenceLowering:  function test$lambda($x) { return function () { … } }
> ```
>
> The first makes a class for each lambda. The second turns that class into a JavaScript function,
> because JavaScript already has functions. The call becomes `demo(test$lambda(x))`.
>
> Our lambda *captures* `x`: it uses a variable from outside. So the result is a *factory*, a function
> that takes `x` and returns the real function.
>
> **Rule:** a lambda that captures something becomes a factory. A lambda that captures nothing becomes
> a plain top-level function.
>
> **Skipped:** suspend lambdas, and the mode that writes the function directly at the call.
>
> **Next:**
> 1. When the compiler writes the function directly at the call
> 2. The real output of this in a test: `deadCodeElimination.out.js`

About 130 words and 3 new terms: lowering, capture, factory.

## "I don't get it"

The first answer explained the whole splitting of a file into classes, in 560 words. The user wrote:
"I still don't get it. Why doesn't the nested class get its own file?"

> **Why does this nested class not get its own file?**
>
> ```kotlin
> class Foo { class `<no name provided>` }           // a real class
> class Holder { val handler = object : Handler {} } // an anonymous object
> ```
>
> The compiler sees them like this:
>
> | | Class in `Foo` | Object in `Holder` |
> |---|---|---|
> | `name` | `<no name provided>` | `<no name provided>` |
> | `localClassName` | empty | `Holder$handler$1` |
>
> **Before:** we check `name`. The names are equal, so the compiler takes the class for an anonymous
> object. It gets no file.
>
> **After:** we check `localClassName`. It is empty, so this is a real class. It gets a file.
>
> **Rule:** a person can write any `name`. Only the compiler sets `localClassName`.
>
> Is this part clear now?

It answers one question, shows two cases that look the same, and uses real values.
