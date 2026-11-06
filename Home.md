Welcome to **TempleOS.app**: a small programming world inside an Android or iOS app. You can open windows, explore files, write HolyC, draw pictures, make speaker tones, and try games from TempleOS without an internet connection.

This wiki explains both the experience and the machinery underneath it. You do not need to know how an operating system works. If you have written a little Python or JavaScript, you already know enough to begin; unfamiliar words are explained as they appear and collected in the [Glossary](Glossary).

## Whose work is this?

**Terry A. Davis (1969–2018)** created TempleOS, including its HolyC language, compiler, kernel, graphics, games, and documentation. He placed his work in the public domain. TempleOS.app is an independent hobby project by Ricky Axel that brings much of that user environment to phones and tablets. It is not an official TempleOS release and is not affiliated with Davis or his estate.

The original material includes religious writing and personal opinions alongside technical documentation. The project preserves that context and discloses its limited editorial changes. See [Credits and Licensing](Credits-and-Licensing).

## Start with something you can do

1. Open **Terminal** from the app's menu and enter `"Hello from HolyC!\n";`.
2. Open **Files**, visit `C:/Home/Examples`, and inspect a short `.HC` program. `.HC` means HolyC source: the instructions a person writes.
3. Open an example in the **Editor**, change its text, save your own copy under `C:/Home`, and press **RUN**.
4. Try **TicTacToe** with another person, or **Maze**, where pointer input matters. Use the on-screen controls to send keyboard and mouse actions.
5. Open **Documentation** to read the original material, or **Paint** to make a 16-colour picture.

The app supplies its own software keyboard. You can also use a hardware keyboard. The virtual `C:` drive belongs to the app; it is not your phone's real system drive.

## Go as deep as you like

Read the first level for a useful overview. Follow the later levels when you want to understand the logic underneath. The deeper pages build on the earlier ideas; expandable sections hold exact implementation details, and code links let you keep investigating.

| Depth | Follow this path |
|---|---|
| **1 · Explore the environment** | [What it is](What-It-Is-and-Isnt) → [The big picture](The-Big-Picture) → [The project's approach](The-Projects-Approach). Then explore [the desktop](The-Desktop), [files](The-C-Drive), and [games](Games-and-Demos). |
| **2 · Follow one program** | [Write a little HolyC](HolyC-in-Five-Minutes) → [follow it through the compiler](How-the-Compiler-Works) → [watch the VM execute it](How-the-Virtual-Machine-Works) → [see the kernel coordinate it](The-Kernel) → [turn results into pictures and sound](Graphics-and-Sound). |
| **3 · Examine the design** | [Compare execution engines](Execution-Engines) → [understand the two native apps](Two-Apps-One-Brain) → [inspect the safety boundaries](Staying-Safe) → [understand performance](Performance) → [see how behaviour is tested](Testing). |
| **4 · Build and contribute** | [Build Android](Build-Android) or [Build iOS](Build-iOS) → [find the development tools](The-Tools-Folder) → [make a contribution](Contributing) → [understand a release](Releasing-in-Plain-English). |

Take a side path into [documents and assets](Documents-and-Assets), [languages](Languages), [offline design](Offline-by-Design), or [credits and licensing](Credits-and-Licensing). Use [Troubleshooting](Troubleshooting), [FAQ](FAQ), and the [Glossary](Glossary) as references rather than required chapters.

## What version does this describe?

This wiki was checked against the public source at [commit d1d85bc](https://github.com/rickyaxel/TempleOS.app/commit/d1d85bc47d9fe64f5e1e46f9fd8e87beca0fb6f4) on **6 November 2026**. Code links point to `main`, which can change after that date. It describes committed features, not experiments in someone's working folder.

A catalog label such as “runs” means the project advertises an executable program; it does not mean someone has completed every game on every phone. Older engineering documents contain historical results that must not be mistaken for today's catalog. [Source Notes](Source-Notes) records the important differences found while writing this guide.

**Sources:** [project README](https://github.com/rickyaxel/TempleOS.app/blob/main/README.md), [current program catalog](https://github.com/rickyaxel/TempleOS.app/blob/main/shared/program-manifests/catalog.json), [contributor rules](https://github.com/rickyaxel/TempleOS.app/blob/main/AGENTS.md).
