If the same HolyC program receives the same input, it should mean the same thing on Android and iOS. The project pursues that goal with matched implementations and shared evidence.

There are still two codebases: Kotlin on Android and Swift on iOS. “One brain” means one behavioural contract, not that the phone apps execute a shared JavaScript layer.

## Shared data removes one source of disagreement

Both clients package the same HolyC libraries, bundled drive, catalog, font, localization data, and test vectors. A [test vector](Glossary#test-vector) is a specific input with an expected answer.

For example, a HolyC vector can contain an expression and the exact console output expected from it. Each runtime reads the same file. If their answers differ, the disagreement is visible without relying on two people manually typing the same experiment.

## Port the meaning, not just the spelling

The Swift core closely follows the Kotlin reference algorithms. A [port](Glossary#port) adapts an implementation to another language or platform while preserving its behaviour.

| Difference between the host languages | Why the port must handle it |
|---|---|
| Kotlin's integer overflow wraps; ordinary Swift arithmetic can trap. | HolyC requires the intended 64-bit behaviour on both. |
| Kotlin bytes and Swift byte representations differ. | Image data and CP437 source must preserve all eight bits. |
| Collection ordering is not universally the same. | Any order that affects program execution must be explicit. |
| Names such as `Type` or `Task` collide with Swift conventions. | Some corresponding types are called `HType` and `HTask`. |
| Platform text and lifecycle APIs differ. | Keep these in adapters while preserving the shared UI contract. |

The result is close correspondence, not a promise that every file is textually identical. iOS's adaptive display code and platform-specific audio handling are examples of justified differences.

## Four combinations to compare

```text
Android / Kotlin          iOS / Swift
Pure Terry                Pure Terry
Pure Kotlin               Pure Swift
```

[Parity](Glossary#parity) means agreement for the behaviour being compared. Comparing these four combinations can reveal a translator error, a porting error, or a shared runtime problem.

A screenshot is only one possible observation. The native differential harness can compare frames, palettes, sound events, console output, budget ticks, and program globals at controlled checkpoints.

## Give the experiment the same clock and randomness

A game receiving a random number from a different sequence may draw a different scene even if both implementations are correct. Tests therefore control the random seed and input sequence.

Likewise, a fast laptop and a slow phone should not be compared after “whatever work happened in three real seconds.” Virtual time and matched budget ticks define a comparable amount of progress.

For mathematical functions such as sine and cosine, Kotlin uses `StrictMath`; Swift includes a port of fdlibm 5.3 designed to match those results. This addresses a source of older cross-platform differences. It does not claim exact reproduction of original x87 hardware arithmetic, or identical NaN payloads in every case.

<details>
<summary>Go deeper: what matching results cannot establish</summary>

Two implementations can share the same bug. Comparing Kotlin with Swift checks agreement between the ports; comparing a fast path with original HolyC checks a different relationship. Reference-VM tools can check selected behaviour against original TempleOS, but they cover selected scenarios rather than the entire operating system.

Timing tests also have a boundary. Deterministic scheduling checks semantics under a model; device tests check whether real scheduling and audio buffers meet practical deadlines. Both are useful, and neither replaces the other.

</details>

**Try it:** read one shared HolyC test vector, predict its output, and locate the Kotlin and Swift vector runners. The same input file is the bridge between them.

**Continue:** [Testing](Testing) describes how to run the relevant checks and what conclusions they support.

**Code trail:** [porting conventions](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_swift/PORTING.md), [HolyC test vectors](https://github.com/rickyaxel/TempleOS.app/tree/main/shared/test-vectors/holyc), [Kotlin math calls](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/Natives.kt), [Swift fdlibm](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_swift/TempleCore/Sources/TempleCore/HolyC/FdLibm.swift), [Kotlin native differential harness](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/purekotlin/src/test/kotlin/io/github/templeosmobile/purekotlin/Differential.kt), [frame comparison tool](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/parity/compare_frames.py).
