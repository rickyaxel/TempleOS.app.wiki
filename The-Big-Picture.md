Think of TempleOS.app as a workshop. The desktop is the front desk, the kernel manages each workbench, and the execution engine follows a program's instructions. Shared assets are the books and materials on the shelves.

A [layer](Glossary#layer) is simply a part with a defined job and a boundary to the parts around it. The same broad design exists on both platforms.

```mermaid
flowchart TB
    Person[Touch or hardware keyboard] --> Platform[Android or iOS platform adapter]
    Platform --> Shell[Desktop shell and built-in apps]
    Shell --> Host[ProgramApp and KernelRunner]
    Host --> Kernel[One Kernel for each program]
    Kernel --> Terry[Pure Terry: HolyC compiler and bytecode VM]
    Kernel --> Native[Pure Kotlin or Pure Swift: bundled translations]
    Terry --> Services[Graphics, sound, input, documents and files]
    Native --> Services
    Services --> Platform
    Shared[Shared HolyC libraries, font, C drive and catalogs] --> Kernel
    Shared --> Shell
```

The arrows show responsibilities and information flow, not separate operating-system processes. Most of these parts live inside the same mobile app process.

## The life of a tap

Suppose you choose **Maze** from a program list.

1. **The platform receives the touch.** Android's `TempleView` or the iOS `TempleView` turns a screen event into coordinates and sends it to `Shell`.
2. **The shell identifies the action.** It knows which menu or window owns those coordinates. The launch code finds the program's virtual path and selected engine.
3. **A program window is created.** `ProgramApp` owns a `Kernel`. A `KernelRunner` works on a background [thread](Glossary#thread), so program execution does not occupy the thread drawing the desktop.
4. **The runtime is prepared.** Pure Terry compiles `Prelude.HC` and its included libraries. These establish classes, constants, globals, and the allowed host functions. A native engine instead loads its generated setup and program translation.
5. **The source begins running.** Pure Terry compiles and executes top-level chunks in order. Native mode follows the corresponding translated chunks. The kernel schedules the program's tasks.
6. **Maze draws.** Its graphics calls eventually update the program's 640×480 image. The kernel publishes a finished frame under a lock, which coordinates access between threads.
7. **The platform displays it.** The desktop obtains the completed frame and scales the program window into the available space. A version counter helps avoid copying unchanged frames.
8. **Your next touch becomes program input.** A drag on the maze maps back to TempleOS screen coordinates and mouse-button messages. The program reacts on its next execution opportunity.

The [Kernel](The-Kernel) explains scheduling; [Graphics and Sound](Graphics-and-Sound) explains the image; [The Desktop](The-Desktop) explains the controls.

## Where to look in the repository

A [repository](Glossary#repository) is the versioned folder containing the project.

| Area | What you find there |
|---|---|
| `temple_os_kotlin/core` | Language tools, runtime services, desktop logic, and reusable tests without Android UI dependencies. |
| `temple_os_kotlin/app` | Android lifecycle, drawing, hardware input, audio output, accessibility, and storage adapters. |
| `temple_os_swift/TempleCore` | Swift counterparts, compiled translations, and a small C atomic-support target. |
| `temple_os_swift/App` | iOS app, drawing, lifecycle, audio, accessibility, and display-layout adapters. |
| `shared` | The same HolyC libraries, virtual drive, catalogs, images, language data, and test inputs for both apps. |
| `tools` | Build, packaging, audit, and comparison utilities used by developers. |
| `docs` | Detailed engineering references, including historical findings. |

## A useful distinction

**UI** means user interface: what you see and interact with. **Runtime** means the machinery that executes programs. A UI bug might put a button in the wrong place; a runtime bug might calculate an expression incorrectly. Keeping those responsibilities separate makes each easier to test.

**Try it:** run a small program, change the orientation, then switch to another window. Notice the difference between rearranging the desktop and restarting the program.

**Read the code:** [Shell](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/Shell.kt), [ProgramApp](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/ProgramApp.kt), [KernelRunner](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/App.kt), [Android TempleView](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/app/src/main/kotlin/io/github/templeosmobile/android/TempleView.kt), [iOS TempleView](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_swift/App/TempleOSMobile/TempleView.swift), [architecture reference](https://github.com/rickyaxel/TempleOS.app/blob/main/docs/architecture.md).
