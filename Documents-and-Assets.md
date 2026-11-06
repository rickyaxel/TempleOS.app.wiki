Some TempleOS files contain more than the text you can read. A source file can carry a sprite; a document can carry links and formatting; a `.GR` file carries image data.

An [asset](Glossary#asset) is supporting content such as a font, picture, or data table. Preserving the exact bytes of these files is part of preserving program behaviour.

## DolDoc: text with instructions for presentation

DolDoc is TempleOS's document format. Commands surrounded by dollar signs can change colours, create links, or refer to embedded content. Its markup is not HTML, and the document viewer is not a web browser.

The same format can appear inside a HolyC source file. The lexer understands which formatting to skip, which text to keep, and when a command refers to a binary attachment. Formatting in a printed string has a different purpose from formatting between source-code tokens.

## The zero-byte boundary

```text
Readable text and DolDoc commands
NUL byte: end of text
Attachment header + attachment bytes
Attachment header + attachment bytes
...
```

[NUL](Glossary#nul) means a zero byte. The attachment records describe numbered binary data, including sprites. A text editor or line-ending conversion that rewrites everything after the NUL can corrupt a picture even though the visible source still looks normal.

That is why `SourceFile` explicitly separates text and attachments, and why the Editor preserves attachments. The provenance documents also explain why ISO-derived files were preferred over a source mirror whose binary sections differed.

## Reading documents versus implementing document APIs

The desktop document viewer displays original documentation and follows supported links. Programs can also call a [document API](Glossary#api)—functions for creating or manipulating documents.

Those are related but separate capabilities. The current runtime includes `DocLib.HC`, `DocumentRuntime`, and additional source services for restored programs. That supports much more than the early console-only implementation. It does not imply that every function in TempleOS's original DolDoc implementation is available.

A program needing an absent function can still fail even if the app can display its `.DD` documentation perfectly well.

## Images and fonts

The `GRImage` code reads and writes TempleOS graphics data. The mobile Paint wrapper saves uncompressed `.GR` images and can use an outer TempleOS archive wrapper for `.Z` paths. Archive compression and a graphics file's own encoding are separate layers.

The basic font is `font8x8.bin`: 256 glyphs, eight rows per glyph, extracted from `Kernel/FontStd.HC`. A [glyph](Glossary#glyph) is the visible shape used to draw a character. The font provides the familiar small TempleOS lettering; platform fonts supplement it for app-owned multilingual UI.

## How assets reach both apps

Developers package a shared directory rather than maintaining separate content copies by hand. Android's asset-sync build task copies the required resources. The Xcode project includes the shared runtime, drive, index, and catalog as resources.

The generated runtime is a curated environment: class layouts, defines, selected original library routines, and project compatibility code. It is not a byte-for-byte copy of the entire original operating system.

<details>
<summary>Go deeper: reproducibility and provenance</summary>

[Provenance](Glossary#provenance) records where content came from. Hashes—compact fingerprints of file bytes—help compare packaged files with known originals. The moderation manifest describes precise edits and the expected original-byte hashes, so packaging fails if an edit no longer matches its input.

Asset extraction, runtime generation, moderation, and catalog generation are different steps. Rebuilding generated assets from the wrong source can break either behaviour or attribution. Normal app builds use the already-committed shared resources; they do not require obtaining or booting an ISO first.

</details>

**Try it:** inspect a short `.HC` example and an original `.DD` document. Then open a sprite-heavy program in the Editor without treating the invisible attachment tail as disposable text.

**Continue:** [Execution Engines](Execution-Engines) explains another kind of generated artifact: translated program code. [Credits and Licensing](Credits-and-Licensing) follows the origin of the bundled content.

**Code trail:** [source-file reader](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/Source.kt), [Editor](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/EditorApp.kt), [document viewer](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/DocViewerApp.kt), [document runtime](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/DocumentRuntime.kt), [DocLib](https://github.com/rickyaxel/TempleOS.app/blob/main/shared/runtime/DocLib.HC), [GRImage](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/GRImage.kt), [resource packaging](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/resource-packaging).
