TempleOS.app recreates the **user environment** of TempleOS: the things you can see, type, draw, read, and run. Your phone continues running Android or iOS underneath it.

An [operating system](Glossary#operating-system) normally controls the machine, memory, devices, and applications. TempleOS.app does not take over that job. It is an ordinary mobile application containing a programming language and services that many TempleOS programs expect.

## What actually runs

In the default **Pure Terry** mode, the app reads HolyC source, translates it into [bytecode](Glossary#bytecode)—small instructions invented for this runtime—and executes those instructions in an [interpreter](Glossary#interpreter). This is how your own Terminal commands and Editor programs work.

Bundled programs with a matching translation can also run as **Pure Kotlin** on Android or **Pure Swift** on iOS. Those translations are made while building the app and compiled into it. They preserve the same logical memory and kernel services. [Execution Engines](Execution-Engines) explains the distinction.

## Clear boundaries

| Question | Answer |
|---|---|
| Does it boot the original TempleOS kernel? | No. Its mobile `Kernel` recreates selected services inside the app. |
| Is it a PC emulator? | No. An emulator imitates a machine's processor and devices. This app implements HolyC and its service environment instead. |
| Can it execute arbitrary x86 instructions? | No. Inline assembly is rejected. The phone is not a virtual x86 PC. |
| Is the interface a website? | No. Android and iOS draw it with native platform code; there is no WebView, JavaScript, or WebAssembly runtime. |
| Can I write programs? | Yes. Terminal and Editor run local HolyC through Pure Terry. |
| Can it run every TempleOS file? | No. Some files are readable sources for operating-system components, depend on missing services, or are only pieces of larger programs. |
| Does it download programs or sync files? | No. The Classic app is offline, including first launch. |
| Does “native” mean my HolyC can access the phone? | No. Compiled bundled translations use the same checked arena and restricted services. |

## “Original” does not mean every surrounding layer is unchanged

The bundled drive preserves original sources, with six disclosed content-moderation exceptions. The mobile shell, compiler, interpreter, filesystem adapter, and some compatibility services are project code. Generated runtime libraries select original routines and may rename optimized routines so reference implementations remain available.

Paint is a mobile-authored app using TempleOS image files. The God Words window is a native implementation of the original word-picking approach with a separate display-translation layer. Neither should be confused with booting the original desktop.

## Why this boundary matters

A program asking for a rectangle, a note, or a file can be served by the mobile runtime. A program expecting control of a real PC needs more adaptation. This makes the project smaller in scope than a whole-machine emulator, but it makes compatibility an ongoing engineering job.

Developer Mode and Online Mode are **design documents only**. They do not imply that importing files, downloading programs, account login, purchases, or a community service currently exist.

**Try it:** inspect `C:/Kernel` in Files. Seeing kernel source there does not mean that kernel is running; some files are included so you can study them.

**Read the code:** [README](https://github.com/rickyaxel/TempleOS.app/blob/main/README.md), [engine selection](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/Engines.kt), [parser restrictions](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/Parser.kt), [offline scope](https://github.com/rickyaxel/TempleOS.app/blob/main/docs/offline-release-specification.md), [future developer notes](https://github.com/rickyaxel/TempleOS.app/blob/main/docs/future-developer-mode.md), [future online notes](https://github.com/rickyaxel/TempleOS.app/blob/main/docs/future-online-mode.md).
