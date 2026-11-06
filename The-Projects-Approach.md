The project aims to make TempleOS programs understandable and usable on mobile devices while preserving their source and behaviour where possible. That aim leads to several deliberate trade-offs.

The explanations below connect the implementation choices to their consequences. They are an engineering reading of the code and design documents, not a claim about every private decision the author made.

## Recreate the language environment

A full PC emulator would need to imitate a processor, devices, and enough of a machine to boot an operating system. This project instead supplies HolyC and the services programs call.

That approach makes touch input, app lifecycle, local storage, and mobile audio direct parts of the design. The cost is that compatibility must be built service by service. Supporting `GrRect` does not automatically support a disk controller or every compiler-internal function.

## Preserve the original logic

When an original HolyC library routine works in the new environment, keeping it avoids guessing how it ought to behave. It also lets readers follow a game into its actual library source.

For expensive drawing operations, a native fast path can do the same work with less interpreter overhead. The project keeps original versions under names such as `GrRect_HC` and compares the native results with them. This is [differential testing](Glossary#differential-testing): ask two implementations the same question and compare their answers.

There are explicit adaptations, too: runtime glue, restored service subsets, the mobile desktop, and content moderation. Preservation is clearer when each adaptation has a name and a reason.

## Use two native apps

Kotlin is used for Android; Swift is used for iOS. The core algorithms are closely matched, while platform adapters handle each system's drawing, audio, lifecycle, text shaping, and accessibility.

This gives direct control over each platform. The cost is duplicated implementation work and the possibility of drift. Shared resources, paired tests, and cross-platform comparisons help control that cost. “One brain” describes a common contract, not a single binary linked into both apps.

## Keep an interpreter and add compiled translations

An interpreter can run code you write on the device. Its dispatch loop—the repeated choice of which bytecode instruction to execute—costs time. [Quickening](Glossary#quickening) reduces some of that overhead by fusing common instruction sequences.

Bundled programs can also be translated at build time into Kotlin or Swift. That removes much of the interpreter work, but creates generated files that must stay consistent with the source. Hash checks prevent an old translation from silently running after you edit a source dependency. Native task coordination also has costs, so a faster engine is not a guarantee for every workload.

## Give each program its own kernel and memory

Separate kernels keep program state, scheduling, and memory organized by window. A normal HolyC exception can be reported without destroying the desktop. However, kernels are not separate OS processes, and programs share the virtual drive. These are useful boundaries, not a proof against every implementation bug.

## Stay offline

The app includes the content it needs. That makes first launch independent of a server and keeps the current permission surface small. The trade-offs are no cloud sync, no downloadable program library, and no file-import workflow. Future ideas are documented separately so readers can tell plans from shipped behaviour.

## Prefer reproducible evidence

A screenshot can show that a game drew something. A deterministic replay can show whether two engines reached the same state after the same inputs. A real device test can reveal problems neither catches. The project uses all these kinds of evidence, and they answer different questions.

**Try it:** open one bundled program in both engine modes, then read its source. The interesting goal is the same program behaviour through different execution machinery.

**Read more:** [architecture](https://github.com/rickyaxel/TempleOS.app/blob/main/docs/architecture.md), [upstream research](https://github.com/rickyaxel/TempleOS.app/blob/main/docs/upstream-research.md), [fast-path tests](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/test/kotlin/io/github/templeosmobile/core/RasterDiffTest.kt), [engine rules](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/Engines.kt), [Testing](Testing).
