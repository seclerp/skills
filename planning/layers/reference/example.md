# Example: libraries in a snippet

A shortened run of one feature in kbox, a desktop tool that compiles Kotlin snippets.
Copy the density and the tone, not the topic. Read only the part for the current layer.

## Layer 1, step 1

> **Layer 1 of 4: align (feature). Step 1 of 3: the task**
>
> Today a snippet sees only its own modules and the stdlib. This code does not compile:
>
> ```kotlin
> import kotlinx.coroutines.delay
>
> suspend fun main() {
>     delay(100)
>     println("Hello")
> }
> ```
>
> After this feature it prints `Hello`.
>
> **D1. Where do you name the library?**
> 1. In a line of the snippet (recommended). You can send the snippet to someone, and it works.
>    `// LIBRARY: org.jetbrains.kotlinx:kotlinx-coroutines-core:1.10.2`
> 2. In a settings panel. The code is cleaner, but the snippet is broken without the settings.

User: 1

## Layer 1, step 2

> **Layer 1 of 4: align. Step 2 of 3: the flow**
> parse → [find and download] → compile → run
>
> D1 gives us the name of a library. Now we need its files. One name gives different files:
>
> | Target | Files |
> |---|---|
> | JVM | `coroutines-core-jvm.jar`, `annotations.jar` |
> | JS | `coroutines-core-js.klib`, `atomicfu-js.klib`, `kotlin-dom-api-compat.klib` |
>
> A library publishes a `.module` file. It says which file each target needs.
>
> **D2. Who finds the files?**
> 1. kbox reads `.module` itself (recommended). There is nothing to install.
> 2. kbox runs Gradle. Less code for us, but each run is slower and needs Gradle.

User: 1

## Layer 2, step 1, with a correction

> **Layer 2 of 4: design. Step 1 of 3: the shape**
> parse → [resolve → compile → run]
>
> Layer 1 said what we do. This is the code, `+` is new:
>
> ```text
> kbox-core
> + LibraryId               name and version of a library
> + parse_libraries         reads LIBRARY lines, does not use the network
> kbox-libraries (new crate)
> + resolve                 entry: library names in, files out
> +   collect               walks the dependencies, reads each `.module`
> +   pick_versions         one version of each library, the higher one wins
> +   download              into `.partial`, then renames
> + LibrariesError
> kbox-compiler
>   JvmOutput               gets `libraries`
> ```
>
> **Failure:** each function returns `Result<_, LibrariesError>`. The first error stops the work, and the
> Log shows it.
>
> What do you want to change: a name, the structure, or how it fails?

User: Compilation must not know how the program runs. And show all errors, not only the first.

> ```diff
> - JvmOutput               gets `libraries`
> + run                     gets `jvm_libraries`
> - collect -> Result<Vec<Library>, LibrariesError>
> + collect -> Result<Vec<Library>, Vec<LibrariesError>>
> ```
>
> Saved as a code rule: "Report all errors of one run."
>
> Is this right?

User: Yes.

## Layer 2, step 3

> **Layer 2 of 4: design. Step 3 of 3: real code**
> parse → [resolve] → compile → run
>
> This is the hardest function. All the other code will look like this:
>
> ```rust
> fn pick_versions(found: Vec<Library>) -> Vec<Library> {
>     let mut picked: BTreeMap<String, Library> = BTreeMap::new();
>     for library in found {
>         match picked.get(&library.name) {
>             Some(other) if other.version >= library.version => {}
>             _ => { picked.insert(library.name.clone(), library); }
>         }
>     }
>     picked.into_values().collect()
> }
> ```
>
> What would you correct here at review?

User: ok

## Layer 2, end

> **Decided without you. Correct me if I am wrong:**
> - A1. `// LIBRARY:` applies to the whole snippet. `compile_modules` already works this way.
> - A2. The line stays in the code. Without it, line numbers in errors would be wrong.
>
> **Size, estimate:** 450 lines of code, 350 lines of tests.

User: ok

## Layer 3 finds a gap and goes back

> The plan does not match D2. Our example needs `annotations.jar`, but that library has no `.module`
> file. It has only the older `.pom`.
>
> **D9. What do we do with such libraries?**
> 1. Read `.pom` too, for the JVM (recommended). About 80 more lines. `gson` will work as well.
> 2. Skip them. Coroutines will probably work, `gson` will not.

User: 1

## A bug, layer 1, step 3

> **Layer 1 of 4: align (bug). Step 3 of 3: where to fix**
> start kbox → [delete old downloads] → load compilers
>
> Step 2 proved the cause: at start, kbox deletes the whole `.partial` folder. Another kbox may still
> write to it. We need to delete only abandoned downloads.
>
> **D1. How do we know that a download is abandoned?**
> 1. By age: older than one hour (recommended). The network timeout is 10 minutes. About 15 lines.
> 2. By process: check that its kbox still runs. More exact, but more code for each OS.
>
> After your ok I write the plan and the code.

User: 1
