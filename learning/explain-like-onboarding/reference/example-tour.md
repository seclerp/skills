# Example: a `tour`-level answer

Request: "Explain how `InteropCallableReferenceLowering` works."
Level: `tour` (the default). Shape: "How does X work?".

---

### The problem

By the time this lowering runs, every Kotlin lambda in the JS backend has become a small class.
An earlier lowering, `JsCallableReferenceLowering`, did that. Each captured variable became a field, the lambda body became an `invoke` method, and the place where the lambda was written became a constructor call.

That shape suits the compiler's middle stages, but JavaScript already has first-class functions.
Shipping a whole class for every `{ ... }` would be slow and bloated.
So `InteropCallableReferenceLowering` turns those lambda classes back into plain JS functions.

### The idea

For each lambda class, the lowering picks one of three cheaper shapes. It then rewrites every place where the class was constructed to use that shape.

If the lambda captures nothing, it is **lifted**: it becomes an ordinary top-level function, and the use site just references it. Nothing is allocated at runtime.

If the lambda captures something, the default is a **factory**: a function that takes the captured values and returns a fresh JS closure.

There is also an opt-in **inline** mode. Here the closure is written directly at the use site as `function () { ... }`. That only happens when it is safe, and we'll see when below.

### One example, start to finish

Take this test (trimmed): `js/js.translator/testData/box/jsAstOptimizations/deadCodeElimination.kt`.

```kotlin
fun demo(f: () -> String) = f()

fun test(x: String?): String {
    val r = demo {
        val z = x ?: run { return@demo "OK" }
        "Fail 1: $z"
    }
    return r
}
```

The lambda captures `x`, so lifting is not possible. In the default mode we get a factory. The test checks it in `deadCodeElimination.out.js`:

```js
function test$lambda($x) {
  return function () {
    var tmp0_elvis_lhs = $x;
    // ...
    return 'Fail 1: ' + z;
  };
}
```

Inside `test`, the old constructor call turns into `test$lambda(x)`. The captured field became the factory's parameter `$x`.

Now turn on inline mode (`GENERATE_INLINE_ANONYMOUS_FUNCTIONS`). The same lambda is written right where it is used, as `deadCodeElimination.inlineAnonymousFunctions.out.js` shows:

```js
function test(x) {
  var r = demo(function () {
    var tmp0_elvis_lhs = x;
    // ...
  });
  return r;
}
```

Same behaviour, one function fewer. The closure now reads `x` directly.

### When inline mode is allowed

Inline mode is used only if the lambda is constructed in exactly one place, and it does not capture a variable declared inside a loop.

The loop rule exists because these variables are lowered to JS `var`, which is scoped to the whole function. Closures created in a loop would all share the same variable, a classic JS gotcha. The small `ClosureUsageAnalyser` class inside the lowering detects this case.

### How the code is organised

The work happens in two passes over a file. The first pass, `CallableReferenceClassTransformer`, replaces each lambda class with its new declarations. It also records "this constructor now means *that*" in three maps, one per shape.

The second pass visits every constructor call that created a lambda and swaps it for the new form: a function reference, an inline function expression, or a factory call.

I'm leaving out suspend lambdas and `::function` references here. They always go through the factory path, with some extra wrapping (`orPromise`, `constructCallableReference`).

### Where this lives

- `compiler/ir/backend.js/src/org/jetbrains/kotlin/ir/backend/js/lower/InteropCallableReferenceLowering.kt`
- `compiler/ir/backend.js/src/org/jetbrains/kotlin/ir/backend/js/JsLoweringPhases.kt` (where it is registered)
- `js/js.translator/testData/box/jsAstOptimizations/deadCodeElimination.kt` (the example above)

Want to go further?
1. Walk through the suspend lambda path and what `orPromise` does
2. See what `JsCallableReferenceLowering` produces right before this lowering
3. Run the `deadCodeElimination` test in both modes and compare the output yourself
