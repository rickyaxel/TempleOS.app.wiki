The games are also worked examples of the system. A board game exercises pointer input; a racing game exercises repeated key events and drawing; a physics demo exercises floating-point maths and scheduling.

Use them both to play and to ask, “What services would this program need?” Then open its HolyC source to follow the answer.

## Start with a clear interaction

| Program | What to try or notice |
|---|---|
| TicTacToe | Tap squares; two people take turns. It is not a computer-opponent game. |
| Maze | Draw with pointer input, then use the right-click mode for the solver. |
| BattleLines | Watch how pointer position, button state, and wheel controls influence the simulation. |
| CastleFrankenstein | Explore arrow-key movement and repeated key events. |
| Varoom | Observe a 3D road and try steering/acceleration controls. |
| FlapBat | Try deliberate flap timing; rapid tapping is not necessarily equivalent to spaced presses. |
| Palette | Connect visible colours to indexed graphics. |
| Lines or Cartesian | Connect a short source program to drawing or formula evaluation. |
| ASCIIOrgan or Psalmody | Explore note input and the relationship between keys and sound. |
| Home examples | Start with small project-authored programs before reading a large original game. |

These are useful entry points, not a claim of complete playthrough verification on every device.

## Read the status literally

| Label | What it tells you | What it does not establish |
|---|---|---|
| `runs` | The curated catalog advertises an executable program. | Every original feature has been exercised. |
| `partial` | There is an explicit known limitation. | The same problem occurs at the same moment on every device. |
| `unsupported` | No working launch is advertised for that entry. | Its source is unavailable or uninteresting to read. |
| `translated` | A prepared Kotlin/Swift implementation exists. | That implementation has been exhaustively verified. |

A program can be translated and still partial. Source inventories also contain libraries, fragments, and hardware-oriented code that are not standalone games.

## Current partial entries

The catalog records four particularly useful examples of compatibility limits:

| Program | Recorded limitation | What it teaches |
|---|---|---|
| Talons | Needs at least the 72 MiB program-memory class and spends substantial time generating terrain. | Startup can be real work rather than a frozen menu. |
| Titanium | Starts and plays briefly, then can stop with a drawing memory fault. | Successful launch does not prove sustained play. |
| PredatorPrey | Very slow in interpreted mode. | A valid program can exceed a practical performance budget. |
| PoleZeros | Full-screen recalculation is slow in HolyC mode. | Restored functionality can still have performance limits. |

Treat these as catalog notes at the documented revision, not newly measured benchmarks. [Performance](Performance) explains how to make a fair comparison.

## Controls translate intentions into original events

The original programs were written for a keyboard and mouse. The mobile control layer supplies equivalent messages: D-pad keys, SPACE/ENTER/ESC, menu shortcuts, held modifiers, click modes, and wheel steps where needed.

A button press and a held key are different. Games may read queued events or poll current state once per frame. Press/release latching and repeat handling help both styles work with short touches. The source remains the best guide when a game's instruction is unclear.

## The catalog is larger than the familiar menu

The preserved icon menu, category lists, and discovery inventory answer different browsing questions. `catalog.json` connects entries to paths, controls, provenance, launch details, compatibility, and native implementations. Merely discovering a file does not promote it to a verified game.

<details>
<summary>Go deeper: the catalog snapshot and restored services</summary>

At the wiki's source revision there are 246 catalog entries: 36 games, 6 applications, 51 graphics demos, 5 sound programs, 9 examples, and 139 discovery entries. Across that whole inventory, 110 are marked `runs`, 4 `partial`, and 132 `unsupported`.

The older “96 programs” and “35 games” tables describe previous inventories. Programs previously blocked on document services—including Budget, Psalmody, ToTheFront, and several graphics demonstrations—now have advertised execution paths. The current compatibility map and generated catalog take precedence over those historical lists.

Restoration uses document, source, dictionary, task, and bounded graphics compatibility services. It does not mean the app has become a complete PC or that all original internal APIs are implemented.

</details>

**Try it:** choose one small game, read its menu shortcuts, find its input loop in the source, and identify the point where it draws. That connects UI behaviour to program logic without reading the whole runtime first.

**Continue:** [The Kernel](The-Kernel), [Graphics and Sound](Graphics-and-Sound), or [Execution Engines](Execution-Engines), depending on the part that interests you.

**Sources:** [generated application catalog](https://github.com/rickyaxel/TempleOS.app/blob/main/docs/bundled-app-catalog.md), [catalog data](https://github.com/rickyaxel/TempleOS.app/blob/main/shared/program-manifests/catalog.json), [compatibility decisions](https://github.com/rickyaxel/TempleOS.app/blob/main/shared/program-manifests/compatibility.json), [game controls](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/ProgramHost.kt), [original games menu](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/GamesApp.kt), [program browser](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/ProgramsApp.kt).
