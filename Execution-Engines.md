A bundled program can follow two routes to the same services. In **Pure Terry**, HolyC becomes bytecode on the device. In **Pure Kotlin** or **Pure Swift**, its translation was compiled into the app before installation.

An [execution engine](Glossary#execution-engine) is the machinery that carries out program instructions. Changing it changes that machinery, not the virtual drive's identity or the intended meaning of the original program.

## Choose by what you want to run

| | Pure Terry | Pure Kotlin / Pure Swift |
|---|---|---|
| When translation happens | On the device as HolyC is used. | Ahead of time, during development/building. |
| What executes | The project's bytecode interpreter. | Generated Kotlin or Swift compiled with the app. |
| Your own HolyC and Terminal commands | Supported. | Not arbitrary new compiled programs. |
| Bundled source you have edited | Runs as HolyC. | An old translation is rejected when its source closure no longer matches. |
| Main benefit | Interactive programming and broad language support. | Less interpreter overhead for prepared programs. |
| Main cost | Parsing, compilation, and instruction dispatch. | Generated code, build work, size, and translation-consistency checks. |

“Pure Terry” is the engine's name. It still uses the mobile compiler, sandbox, and native host services; it is not the original TempleOS compiler binary executing on a virtual PC.

## The build-time route

```mermaid
flowchart LR
    HC[HolyC source and prelude] --> Front[Shared parser and typed AST]
    Front --> Capture[Capture chunks, symbols and initial data]
    Capture --> Lower[Lower to explicit intermediate operations]
    Lower --> KP[Kotlin printer]
    Lower --> SP[Swift printer]
    KP --> KC[Compile into Android app]
    SP --> SC[Compile into iOS app]
```

An [intermediate representation](Glossary#intermediate-representation), or IR, is a form between the source language and the final output. The translator makes tricky decisions there: arithmetic widths, evaluation order, frame bookkeeping, exceptions, and scheduling ticks.

The printers then spell those decisions in Kotlin or Swift. This is why the generated programs should not be maintained as hand-written game ports. Fix the translator or shared service, regenerate, and compare results.

## Both routes meet at the same boundaries

Translated code still uses the program's checked arena, kernel, graphics, sound, files, and input model. A native-mode kernel installs `NativeRuntime` as the execution engine; the ordinary bytecode compiler and interpreter refuse their execution path in that kernel.

Cooperative tasks remain cooperative. The native implementation uses a thread per task and hands execution back to the kernel at the same kinds of slice boundaries. This preserves call stacks across blocking operations without secretly returning to the bytecode VM.

## Why an edit changes availability

A program often includes several files. Its [source closure](Glossary#source-closure) is the set of source dependencies used to build it. The translator records their hashes. Before launching a prepared translation, the app checks that those sources still match.

If you edit a dependency, the previously compiled translation represents different code. The app explains that native execution is unavailable and offers the Pure Terry route rather than displaying a native label over interpreted execution.

<details>
<summary>Go deeper: runtime formulas are a restricted third piece</summary>

Some original programs ask for a formula or build an expression string during execution. Native mode has `DynExpr`, a bounded expression evaluator for supported cases. It lexes, parses, checks, and walks an expression tree rather than producing bytecode or machine code.

Its documented subset includes scalar operations, selected program globals, and allowed math calls. Arbitrary declarations, loops, pointers, and unsupported calls do not become a general-purpose compiler through this route. Limits include an 8,192-byte source bound, 4,096 tokens, tree/nesting bounds, an evaluation budget, and a small cache per kernel.

Other prepared source-loading behaviours use generated modules and recorded variants. The existence of these mechanisms does not mean arbitrary edited files can run as newly compiled Kotlin or Swift on the phone.

</details>

## Availability is not proof of correctness

A generated module proves that the translator produced an implementation. A parity test checks what that implementation actually did. A playable session checks more of the user experience. Keep those conclusions separate when reading catalog statuses.

**Try it:** run an unchanged bundled program in both modes. If you later experiment with its source, save a copy and observe why the original native translation cannot stand in for your edited code.

**Continue:** [Two Apps, One Brain](Two-Apps-One-Brain) explains comparison across both platforms and both engines; [Performance](Performance) explains why speed varies.

**Code trail:** [engine selection](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/Engines.kt), [native runtime](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/purenative/NativeRuntime.kt), [native catalog checks](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/purenative/NativeCatalog.kt), [translator](https://github.com/rickyaxel/TempleOS.app/tree/main/temple_os_kotlin/translator/src/main/kotlin/io/github/templeosmobile/translator), [DynExpr](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/dynexpr/DynExpr.kt), [translation manifest](https://github.com/rickyaxel/TempleOS.app/blob/main/shared/native-translation/manifest.json).
