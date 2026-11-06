The compiler has turned `Add(2,3)` into small instructions. The **virtual machine**, or [VM](Glossary#virtual-machine), follows those instructions and keeps track of their state: where it is, which values it is using, and where functions should return.

This VM is an interpreter for the project's bytecode. It does not pretend to be an entire PC.

## The execution loop

```text
Read instruction at the program counter
→ perform its operation
→ move the program counter
→ check whether execution should continue or yield
→ repeat
```

The [program counter](Glossary#program-counter) is the index of the next instruction. Most operations advance it. A jump changes it to a target; a function call saves a return location; `RET` restores one.

The `Add` example uses two loads, an addition, and a return. Larger programs combine the same basic ideas with branches, loops, memory access, conversions, and calls into runtime services.

## Three different kinds of storage

| Storage | What it holds | Why it is separate |
|---|---|---|
| Operand stack | Temporary values such as the `2` and `3` being added. | Expression evaluation needs quick scratch space. |
| Call and handler state | Return locations, frame positions, and exception-handler information. | Calls and errors must resume at the right places. |
| Arena | The program's byte-addressed data: globals, strings, heap allocations, and task frame storage. | HolyC pointers need a consistent logical address space. |

Every VM value travels as a 64-bit word. For `F64`, those bits represent a floating-point number. Loads from smaller integer types widen the value with the appropriate sign or zero extension; stores use the destination width.

## Pointers stay inside an arena

An [arena](Glossary#arena) is the program's private memory area. Imagine a numbered row of lockers. A HolyC pointer is a locker number, not permission to walk into the phone's memory.

Before an exposed memory operation reads or writes data, the runtime checks that the requested range fits inside the arena. An address outside it raises `BadMem`. This is a check of the whole arena: it does **not** stop a program from overwriting another allocation inside its own arena.

The first 64 KiB is ordinary zero-filled arena memory. Although the source names the heap's starting boundary `GUARD`, it is not a faulting guard page. Older versions of the runtime specification say otherwise.

## Giving control back

A loop could run forever without calling `Sleep`. The VM therefore charges a branch budget at backward branches and HolyC calls. When the slice runs out, it returns control to the kernel. The kernel can process input, publish a frame, schedule another task, or stop the program.

This is why a runaway loop should leave the app's controls usable. It is a practical cancellation mechanism, not a proof that every possible native-function bug is harmless.

## Errors are part of the execution model

A [runtime exception](Glossary#exception) reports something that went wrong during execution. Examples include division by zero, invalid memory access, an invalid free, and stack exhaustion. HolyC `try`/`catch` can handle ordinary VM faults; an unhandled one ends the task and produces a report.

A catch block must mark the exception handled, for example through `PutExcept`, or it can propagate outward. Strong termination requests and callback-budget limits use a separate uncatchable path, so endlessly catching errors cannot defeat every stop mechanism.

<details>
<summary>Go deeper: limits and implementation details</summary>

At the documented source revision, `Op` declares **116 base opcodes**, and `Quick` adds **41 fused forms**. “About 110 opcodes” in older prose is an approximation of an earlier table.

Each task allows 2,048 call frames, 8,192 operand-stack words, 256 nested handlers, and 256 KiB of arena storage for its local/frame stack. The arena starts at 1 MiB and grows up to a device-selected cap of 32, 72, or 96 MiB.

`MAlloc` reserves heap blocks; `CAlloc` also clears them; `Free` validates allocation metadata. These checks catch many invalid frees, but do not create per-object memory protection. Freed contents can remain readable within the same arena, matching behaviour some original programs rely on.

Signed division by zero **and** the unrepresentable signed operation `I64_MIN / -1` raise `DivZero` in the current VM. Integer wrapping, shift counts, and floating-point conversion behaviour are explicitly implemented rather than delegated blindly to Swift's default arithmetic.

Bytecode and its constant tables are held outside the HolyC-addressable arena. A HolyC program cannot overwrite its instructions by writing through a pointer. Function pointers are tagged logical values that the runtime validates and dispatches; they are not host code addresses.

</details>

**Try it:** run `1/0;` in Terminal. Read the report, then enter a normal expression. You are testing how a program-level failure differs from losing the desktop.

**Continue:** [The Kernel](The-Kernel) explains who receives control when the VM yields. [Staying Safe](Staying-Safe) explains the limits of this isolation.

**Code trail:** [Vm](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/Vm.kt), [Arena](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/Arena.kt), [Program](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/Program.kt), [Op](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/Op.kt), [Swift Arena](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_swift/TempleCore/Sources/TempleCore/HolyC/Arena.swift), [Swift VM](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_swift/TempleCore/Sources/TempleCore/HolyC/Vm.swift).
