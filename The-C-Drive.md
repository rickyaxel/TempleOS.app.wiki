`C:/Home/WikiHello.HC` looks like a file on a computer drive. Inside the app it is a **virtual path**: a name resolved by the app's own filesystem.

The visible drive combines original bundled files with changes you make. A useful analogy is a printed workbook with tracing paper over it: your edits appear on top while the original page remains underneath.

## Two layers, one view

```mermaid
flowchart TD
    Read[Read C:/Home/Example.HC] --> Overlay{Writable copy exists?}
    Overlay -->|yes| User[Read user's copy]
    Overlay -->|no| Deleted{Hidden by a deletion marker?}
    Deleted -->|yes| Missing[Report missing]
    Deleted -->|no| Bundle[Read bundled original]
```

The bundled layer lives in Android assets or the iOS app bundle. The writable [overlay](Glossary#overlay) lives in app-private storage. `LayeredFs` presents them as one `C:` drive.

## What each action means

| Action | Result |
|---|---|
| Read an unchanged original | Read bytes from the bundled layer. |
| Save changes to an original path | Create or replace its overlay copy. The packaged original stays intact. |
| Create your own file | Write a new overlay file. |
| Delete a bundled file | Record a [whiteout](Glossary#whiteout), a marker hiding the original. |
| Restore an original | Remove the replacement/deletion state so the bundled version becomes visible again. |

This is [copy-on-write](Glossary#copy-on-write): an original needs writable storage only when you replace it. Restoring an original discards your version at that path, so save a separate copy first if you want to keep it.

## A tour of the folders

| Folder | Why you might open it |
|---|---|
| `C:/Home` | Your working area, welcome material, and short examples. |
| `C:/Demo` | Games and demonstrations of language, graphics, sound, and other features. |
| `C:/Apps` | Larger original applications, often with separate load and run files. |
| `C:/Doc` | Original TempleOS documentation. |
| `C:/Adam` | Original libraries and user-environment code. |
| `C:/Kernel` and `C:/Compiler` | Original sources to study; their presence does not mean the app boots or builds the original OS. |
| `C:/Misc` | Supporting material, including the bundled Bible text. |

## Paths are checked

[Path normalization](Glossary#path-normalization) turns equivalent spellings into a consistent logical path. The implementation accepts only drive `C:`, normalizes separators and dot segments, and prevents traversal above the virtual root. It rejects disallowed characters and enforces the original 38-character segment limit.

A request such as `C:/../../../something` cannot become permission to read arbitrary files on the phone. Overlay operations also resolve their destination within the app's storage boundary.

## Saving without half a file

Writes use an [atomic write](Glossary#atomic-write) pattern: prepare the new content in a temporary file, sync it, then replace the destination. The intent is that a reader sees the old complete file or the new complete file, rather than half of each.

The overlay has a **64 MiB byte quota**. That is separate from each program's memory cap. A file can fail to save because storage is full even when its program has free memory.

## Sharing and persistence have limits

Programs have separate arenas but share this virtual drive. A HolyC program with file functions can modify your other virtual files; there is no per-project filesystem permission grant in the current app.

The TempleOS registry is also local text, persisted at `C:/Home/Registry.HC`. It is not the Android or iOS settings database.

There is no file-import/export workflow or cloud sync in Classic. Platform backup is deliberately disabled or excluded for the relevant data. Uninstalling or clearing app data is therefore not a harmless troubleshooting step if you have work to keep.

<details>
<summary>Go deeper: index, quota, and case handling</summary>

`shared/bundled-fs.index` records paths and metadata for the packaged content. It lets the runtime enumerate files without extracting an entire disk image. It also supports provenance notices: where a file came from and whether it was adapted.

Bundled lookups and overlay searches attempt case-insensitive matching. Historical security notes identify case-variant directory handling on case-sensitive storage as an edge case. The quota measures file bytes, not every filesystem object's overhead; empty files and directories are not fully represented by that byte total.

These qualifications matter when assessing resource limits. They do not change the basic separation between logical `C:` paths and host storage.

</details>

**Try it:** save an example under a new name in `C:/Home`, edit the copy, and compare it with the original. You can learn copy-on-write without risking your own only copy.

**Continue:** [Documents and Assets](Documents-and-Assets) looks inside those files; [Staying Safe](Staying-Safe) explains which boundaries programs share.

**Code trail:** [VirtualFs and Paths](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/VirtualFs.kt), [LayeredFs](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/LayeredFs.kt), [filesystem commands](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/FsCommands.kt), [bundled index](https://github.com/rickyaxel/TempleOS.app/blob/main/shared/bundled-fs.index), [filesystem tests](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/test/kotlin/io/github/templeosmobile/core/LayeredFsTest.kt).
