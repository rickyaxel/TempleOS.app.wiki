A program needs more than arithmetic. It needs time, input, drawing, files, and a way to wait without stopping everything else. Its mobile **kernel** coordinates those services.

Here, [kernel](Glossary#kernel) means the runtime object serving one program. Android or iOS still has the actual operating-system kernel underneath the app.

## One program, several tasks

A game might have one task reacting to input and another animating a scene. A [task](Glossary#task) is a unit of execution inside that program. The [scheduler](Glossary#scheduler) decides which task can run next.

```mermaid
stateDiagram-v2
    [*] --> Ready
    Ready --> Running: scheduler selects task
    Running --> Ready: yields or uses slice
    Running --> Waiting: Sleep, Refresh or input wait
    Waiting --> Ready: deadline, frame or input arrives
    Running --> Ended: returns, stops or fails
    Ended --> [*]
```

In Pure Terry, task state is stored by the interpreter. Tasks cooperate by yielding or waiting, and branch-budget checks provide additional opportunities to regain control. In native mode the implementation uses task threads with a controlled handoff; only one executes at a time within that kernel.

Different program windows have different kernels, and their runner threads can operate independently.

## Booting a program's environment

The kernel registers host services, loads the font, and prepares the prelude. A [prelude](Glossary#prelude) is code supplied before your program, so useful names already exist.

`Prelude.HC` includes the generated class layouts and constants, original graphics and math routines, and compatibility libraries for documents, tasks, and graphics. It declares the [native functions](Glossary#native-function) that cross from HolyC into the Kotlin or Swift implementation.

A call such as `Sleep(150)` therefore has two sides: a signature the compiler understands and a host implementation that tells the scheduler when the task can wake up.

## What happens during a step

`KernelRunner` repeatedly gives `Kernel.step` about 12 milliseconds of wall-clock work. Inside that call the kernel:

1. processes pending input and stop requests;
2. updates the clock and wakes eligible tasks;
3. runs ready work within its scheduling budget;
4. performs frame work when due;
5. returns a suggested wait when there is nothing useful to run.

A [callback](Glossary#callback) is a function handed to another part of the system to call later. TempleOS programs use `draw_it` callbacks to draw during a frame. These run at controlled scheduler points, rather than on the mobile UI thread.

## Publishing a frame

The kernel combines its text and graphics state, then publishes a complete image with its palette and version. A lock coordinates the writer and reader, so the desktop can copy a finished frame without executing HolyC itself.

The current mobile scheduler uses `FRAME_NS = 33_333_333`, about **30 frames per second**. Original TempleOS's `WINMGR_FPS` constant is approximately 29.97 Hz and remains in the compatibility constants. Older architecture prose uses that original rate for the mobile scheduler; the current code makes the distinction explicit.

## Pause, stop, and restore

Pausing preserves the running program's state and releases held input. Backgrounding the app pauses runners. Hidden program windows can also pause, avoiding unnecessary work.

Stopping first offers the program a `Break` exception. Closing a window ends its runner. Reopening a saved session restarts program windows from their source; it does not restore an exact snapshot of every instruction and heap byte.

<details>
<summary>Go deeper: deterministic time and nested callbacks</summary>

Tests can replace wall-clock progress with [virtual time](Glossary#virtual-time). The interpreter can charge time per instruction. Four-engine parity uses comparable budget ticks at backward branches and calls, so translated code and interpreted code advance on the same basis. `virtualStopAt` provides a repeatable stopping boundary.

Callbacks entered from host functions need special treatment because they run inside an existing call. The VM checks interruption and a bounded callback budget; the current kernel also supplies callback-yield and callback-break hooks. A historical statement that such callbacks cannot be interrupted no longer describes the full implementation.

A booted current kernel registers 239 native entries across `Natives`, `NativesSys`, `DocumentRuntime`, and `SourceServices`. That number is a source-revision detail, not an extension mechanism: user HolyC cannot add arbitrary host functions with `native`.

</details>

**Try it:** pause a game, switch windows, then resume it. Compare that with closing and reopening the program: continuing state and restarting source are different operations.

**Continue:** [Graphics and Sound](Graphics-and-Sound) follows the output side; [The Desktop](The-Desktop) follows the controls and window lifecycle.

**Code trail:** [Kernel](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/Kernel.kt), [runner and app interfaces](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/App.kt), [program host](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/ProgramHost.kt), [native services](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/Natives.kt), [system services](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/NativesSys.kt), [TempleClock](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/TempleClock.kt).
