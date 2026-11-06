A pointer mistake in your HolyC program should become an error in that program, not a request to overwrite the phone's memory. The runtime enforces that distinction at several boundaries.

A [sandbox](Glossary#sandbox) is a restricted environment with controlled access to outside resources. Its protection comes from specific checks and limited services, not from the word “sandbox” itself.

## What a program can reach

| Service | Allowed reach |
|---|---|
| Memory and strings | Its own arena. |
| Graphics | Its program's drawing contexts and frame state. |
| Input | Events delivered to its window. |
| Sound | The app's tone-output path, subject to focus and settings. |
| Files | The shared virtual `C:` drive. |
| Tasks | Tasks managed by its kernel. |
| UI requests | Supported requests to the shell, such as opening an editor or a dialog. |
| Runtime source execution | HolyC in the supported engine/environment, not arbitrary host code. |

There is no general host function for opening a network socket, launching a phone process, loading a dynamic library, reading contacts, using the camera, or invoking arbitrary Kotlin/Swift methods.

## Boundary one: checked logical memory

HolyC pointers are integer offsets into a private arena. Bounds checks reject memory ranges outside it. The native translations preserve that same model instead of converting HolyC pointers to unrestricted host pointers.

Inside the arena, programs can still overwrite their own data, including other allocations. This is compatible with the original environment but less protective than a language with per-object memory safety.

## Boundary two: a fixed service table

Only the trusted prelude can declare `native` functions. The parser rejects that keyword in user code. A program cannot invent a declaration such as “give me the phone's files” and have the runtime connect it to a hidden system API.

The catalog's [capability](Glossary#capability) metadata describes expected uses such as graphics or sound. It is not a per-program permission dialog or an enforced grant list. Current programs receive the same fixed service surface.

## Boundary three: scheduling and resource limits

Arena caps, stack limits, branch budgets, input-queue bounds, and callback limits constrain different resources. Stop requests and background pausing prevent ordinary programs from continuing indefinitely without control.

The limits are not one complete resource-accounting system. Some host-side structures, including aspects of runtime compilation and UI requests, are not charged to the arena's byte cap. File-byte quotas also do not account for every empty directory's overhead.

## Boundary four: the mobile app sandbox

The runtime itself runs as a normal Android or iOS application. The platform limits the app's access to other apps and system resources. The app then adds its own stricter logical filesystem and execution model inside that platform boundary.

Separate program kernels are **not** separate operating-system processes. A bug in the Kotlin/Swift host implementation could affect the app. Ordinary HolyC faults are contained by the runtime, but no wiki should turn that into a guarantee against all implementation defects.

## Your files are a shared responsibility

A program cannot open arbitrary host files, but it can change other files on the virtual drive using the available file services. Separate program memory therefore does not mean separate file permissions.

Keep experiments under their own filenames, understand what a program writes, and avoid treating app-data clearing as a routine reset when you have work to preserve.

<details>
<summary>Go deeper: why imports would change the threat model</summary>

The [threat model](Glossary#threat-model) describes what inputs and attackers a design is intended to resist. Classic executes bundled sources and code typed or pasted by the device owner. It has no file-import or program-download workflow.

The future Developer Mode notes discuss stronger validation, fuzzing, provenance, permissions, and review before introducing imported projects. Those are design requirements for possible future work, not implemented security guarantees in today's app.

</details>

**Try it:** compare an ordinary compile error with `1/0;`. One is caught before execution; the other is a runtime fault. Both should be reported through the program environment.

**Continue:** [Offline by Design](Offline-by-Design) follows the network and content-entry boundaries; [Testing](Testing) covers checks that exercise these protections.

**Code trail:** [Arena](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/Arena.kt), [Parser](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/Parser.kt), [VM](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/Vm.kt), [LayeredFs](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/LayeredFs.kt), [security reference](https://github.com/rickyaxel/TempleOS.app/blob/main/docs/security-model.md), [future developer design](https://github.com/rickyaxel/TempleOS.app/blob/main/docs/future-developer-mode.md).
