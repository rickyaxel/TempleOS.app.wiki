`return a+b;` is just text until the compiler works out what `a`, `b`, and `+` mean. A [compiler](Glossary#compiler) turns a program into another representation that can be executed. Pure Terry's output is bytecode for its own virtual machine.

Start with the function from [HolyC in Five Minutes](HolyC-in-Five-Minutes):

```c
I64 Add(I64 a,I64 b)
{
  return a+b;
}
```

## From characters to meaning

```mermaid
flowchart LR
    A[Source bytes] --> B[SourceFile: separate text and attachments]
    B --> C[Lexer: words and symbols]
    C --> D[Parser: structure and types]
    D --> E[CodeGen: bytecode instructions]
    E --> F[Quicken: fuse common sequences]
    F --> G[VM: execute]
```

**1. Keep text and attachments apart.** A TempleOS source file can contain formatted text and binary sprite data. `SourceFile` splits the text at its terminating zero byte and preserves the attachment records. Editing the file as ordinary text all the way to the end could damage those records.

**2. Recognize the pieces.** The [lexer](Glossary#lexer) produces [tokens](Glossary#token), such as the identifier `a`, the plus symbol, and the identifier `b`. It also handles comments, literals, and supported preprocessor directives such as `#include` and `#define`.

**3. Build a structure.** The [parser](Glossary#parser) recognizes a function with two `I64` parameters and a return statement. The expression becomes an [abstract syntax tree](Glossary#abstract-syntax-tree), or AST:

```text
Return
└── Add
    ├── Parameter a : I64
    └── Parameter b : I64
```

The tree says that adding two values happens before returning the result. Type information tells the next stage to use integer addition, rather than floating-point addition.

**4. Emit instructions.** The code generator assigns locations for parameters and emits operations that load them, add them, and return.

## The worked bytecode example

A [stack](Glossary#stack) stores temporary values with the newest value on top. Here is the reachable part of `Add`, before quickening:

| Instruction | Meaning | Temporary stack when called with `2,3` |
|---|---|---|
| `LLD8 0` | Load the 8-byte local value at frame offset 0: `a`. | `[2]` |
| `LLD8 8` | Load the value at offset 8: `b`. | `[2,3]` |
| `ADD` | Remove the two inputs and push their sum. | `[5]` |
| `RET` | Return the top value to the caller. | caller receives `5` |

A function's [frame](Glossary#call-frame) is its area for parameters and local variables. The offsets above are positions inside that frame, not real phone memory addresses.

<details>
<summary>Go deeper: the exact encoded words and quickening</summary>

`Op.kt` assigns `LLD8=20`, `ADD=40`, and `RET=99`. The unquickened instruction words for that reachable body are:

```text
20, 0, 20, 8, 40, 99
```

`Quick.quicken` recognizes the two adjacent loads. It replaces only the first opcode word with `LLD8_LLD8=147`:

```text
147, 0, 20, 8, 40, 99
```

The fused instruction reads both offsets and advances past both loads. The second load remains in the array. Instruction positions, jump targets, and source-location tables therefore stay valid.

The generated function also has an implicit-return tail `PUSHI 0; RET` after the explicit return. It is unreachable in this example. The displayed sequence was checked against the actual compiled function, rather than invented as a generic stack-machine example.

</details>

## Why parsing is more than splitting on spaces

`a+b*2` and `(a+b)*2` need different trees. HolyC has its own precedence rules, chained comparisons, default arguments, packed classes, and function pointers. The parser must preserve those semantics—the meaning of the language—even when another language would make a different choice.

The [preprocessor](Glossary#preprocessor) can bring in more source using `#include`, but it reads through the virtual filesystem. It cannot open an arbitrary host path. The unsupported `#exe` directive and inline `asm` blocks produce explanatory compile errors.

## Programs can grow while they run

A Terminal session keeps its program state between commands. Declaring a function makes it available to later commands. For a source file, top-level declarations and executable chunks are processed in order, so earlier chunks can affect what later ones see.

This resembles TempleOS's interactive compilation model, but Pure Terry never creates machine instructions. The word “JIT” in older documents often refers to that interactive ordering; it should not be read as executable-memory generation in the mobile app.

**Try it:** change `a+b` to `a-b` and predict the result before running it. Then change the function to use `F64` and think about which part of the tree needs a different type.

**Continue:** [How the Virtual Machine Works](How-the-Virtual-Machine-Works) follows the emitted instructions. [Execution Engines](Execution-Engines) takes the alternative route from the same front end to Kotlin and Swift.

**Code trail:** [Source](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/Source.kt) → [Lexer](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/Lexer.kt) → [Parser](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/Parser.kt) and [Types](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/Types.kt) → [CodeGen](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/CodeGen.kt) → [Quicken](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/Quicken.kt). Swift counterparts live in [HolyC](https://github.com/rickyaxel/TempleOS.app/tree/main/temple_os_swift/TempleCore/Sources/TempleCore/HolyC).
