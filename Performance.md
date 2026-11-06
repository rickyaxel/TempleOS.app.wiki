A program can calculate the right answer and still feel slow. Performance is about when the answer arrives, how much work it costs, and whether input remains responsive while it runs.

## Three measurements that answer different questions

| Measurement | Meaning | Example question |
|---|---|---|
| Startup time | Delay before a program is ready. | How long does preparing the prelude and source take? |
| Throughput | Work completed per unit of time. | How many comparable execution ticks happen each second? |
| Frame rate and latency | How often pictures appear, and how long actions wait. | Does steering feel immediate, and are frames delivered evenly? |

[FPS](Glossary#frame-rate) means frames per second. A stable 30 FPS is not the same as averaging 30 while alternating between fast bursts and pauses. [Latency](Glossary#latency) is delay; input and audio can have latency even while the picture looks smooth.

## Where the time goes

Pure Terry spends time parsing source, preparing program data, and interpreting instructions. Graphics and physics can add a large amount of work. Pure Kotlin and Pure Swift remove much of the interpreter dispatch, but keep service calls, arena checks, scheduling, and output work.

Heavy original programs are still heavy programs. Terrain generation, numerical simulations, and full-screen recalculation can take substantial work regardless of which menu opened them.

## Optimizations with a reason

| Technique | Why it helps | What must remain correct |
|---|---|---|
| Quickened bytecode | Fewer interpreter dispatches for common sequences. | Original instruction positions and semantics. |
| Native raster fast paths | Less overhead per pixel or drawing primitive. | Pixels, state changes, return values, and RNG use. |
| Ahead-of-time program translation | Avoid much of the bytecode loop. | Scheduling, arithmetic, exceptions, and source identity. |
| Publish only changed frames | Avoid redundant copies and display uploads. | Palette and frame changes still become visible. |
| Pause hidden/background work | Spend resources on what the user can use. | Correct resume and input/sound release behaviour. |
| Timestamp audio events | Preserve the spacing of notes across buffers. | Ordering, rests, and ownership. |

## Compare the same experiment

A fair engine comparison uses the same program, source version, input sequence, engine settings, memory cap, and build configuration. Alternate runs instead of measuring one engine only when the device is cool and the other after it heats up.

A [benchmark](Glossary#benchmark) is a controlled measurement. Include enough context to reproduce it. A release build can behave very differently from a debug build; a simulator uses the development computer and is not a substitute for a phone measurement.

<details>
<summary>Go deeper: speed and fidelity can pull in different directions</summary>

Using an approximate math function might make a scene faster while changing a collision or simulation. Running a blocking task with different scheduling can change when input is seen. Native translation therefore preserves budget ticks and uses differential tests rather than treating “looks similar” as the only goal.

Some native workloads can spend more time handing execution between task threads. That is why a universal speedup claim would be misleading. The project's performance document contains dated measurements from different stages; those figures are evidence of those runs, not a guarantee for a current build on your device.

</details>

**Try it:** use the program window's frame-rate display, when available, and compare a simple game with a heavy simulation. Then change engine for an unchanged bundled program. Keep the rest of the experiment constant.

**Continue:** [Testing](Testing) explains how deterministic comparisons differ from device measurements.

**Code trail:** [frame statistics](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/FrameStats.kt), [program metrics](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/ProgramApp.kt), [quickening](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/Quicken.kt), [native runtime](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/purenative/NativeRuntime.kt), [performance reference](https://github.com/rickyaxel/TempleOS.app/blob/main/docs/performance.md), [performance tools](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/performance-analysis).
