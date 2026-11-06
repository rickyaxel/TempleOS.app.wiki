First identify the boundary that failed: build tools, program compilation, runtime execution, input, rendering, or saving. The same symptom—“nothing happened”—can have very different causes.

## While using the app

| Symptom | Check first | Where to go deeper |
|---|---|---|
| A game ignores a tap | Is the correct window focused, and does the game expect left click, right click, or a key? | [The Desktop](The-Desktop) |
| A key seems stuck | Release controls, change focus, and check whether the problem follows a particular pause/rotation sequence. Record that sequence. | [input and kernel lifecycle](The-Kernel) |
| No phone software keyboard appears | The app uses its own TempleOS keyboard. Use its keyboard controls. | [The Desktop](The-Desktop) |
| Pasting text is rejected | Source/editor input must convert fully to CP437. Unsupported characters do not silently turn into `?`. | [Languages](Languages) |
| Native engine is unavailable | The program may lack a translation or its source dependencies may have changed. Use the explained Pure Terry route. | [Execution Engines](Execution-Engines) |
| `undefined identifier` | Check spelling, required includes, and whether the original API is implemented. | [compiler](How-the-Compiler-Works), [catalog](Games-and-Demos) |
| `BadMem` | The program attempted an invalid arena access. Preserve the source and exact action leading to it. | [VM memory](How-the-Virtual-Machine-Works) |
| `OutMem` | The program exceeded its arena limit; a memory-heavy title may need a larger device class. | [partial entries](Games-and-Demos) |
| Talons appears busy at startup | Terrain generation is substantial work, and the catalog records a memory requirement. | [Games and Demos](Games-and-Demos) |
| Sound is silent | Check the app's sound setting, focus, pause state, and the device's output route/volume. | [Graphics and Sound](Graphics-and-Sound) |
| Saving reports full storage | Check virtual-drive usage; its byte quota is separate from program RAM. | [The C: Drive](The-C-Drive) |
| A bundled file disappeared or changed | Look for a writable replacement or deletion state; restore only after keeping any edits you want. | [The C: Drive](The-C-Drive) |
| A restored game starts over | Session restoration reruns source; it is not a live-memory snapshot. | [The Desktop](The-Desktop) |
| Some text stays English | Original content and technical output stay unchanged; some console text also falls back to English. | [Languages](Languages) |

Stopping and reopening a single program is different from deleting app data. Do not clear or uninstall an installation containing work you need just to try a reset.

## While building

| Message or failure | Likely next check |
|---|---|
| JDK/toolchain not found | Check JDK 21 and the local `JAVA_HOME` selection. |
| Android SDK location or platform missing | Check Android Studio's SDK configuration, `ANDROID_HOME`, and installed platform/build-tools 36. |
| Gradle cannot fetch a dependency | The development build may need network access even though the finished app is offline. |
| Android install has an incompatible signature | Use a test emulator or intended separate build; do not uninstall a user's existing app to force replacement. |
| `bundleRelease needs the upload key` | The guard is working. Store signing is the owner's step. |
| Xcode does not know reserved-region or newer geometry APIs | Use an SDK containing those declarations; the current app uses the Xcode 27.1 toolchain. |
| Xcode selected Command Line Tools instead of Xcode | Select the full Xcode developer tools and complete its first-run setup. |
| A requested simulator is unavailable | Choose one installed in Xcode. A generic build destination does not install a simulator runtime. |
| Device build needs a signing team | Follow the local-signing helper and owner/contributor rules; do not write private identifiers into tracked files. |
| Generator `--check` reports a difference | Review whether the generator or generated output needs updating; do not suppress the check. |

## Missing reference material is not necessarily a broken clone

Normal app builds use committed resources. Optional tests that compare with an original ISO extraction need separate reference material. Historical documents also cite reports intentionally excluded from the public repository. Those reports are not build dependencies and should not be recreated from personal device logs.

## Make a useful bug report

Include the public source revision or app version, selected engine, program path, a short reproduction sequence, expected result, and actual result. If possible, reduce a programming problem to a small HolyC example.

Keep account details, device identifiers, personal files, and raw machine logs out of a public report. A sanitized explanation and minimal example usually help more than a large dump.

**Next:** [Testing](Testing) helps turn a repeatable failure into a regression check; [Source Notes](Source-Notes) identifies older documentation that can otherwise send you in the wrong direction.
