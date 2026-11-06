The rectangle from the HolyC tutorial becomes a picture by changing numbers in an image buffer. Its tone becomes sound by changing a stream of audio samples. Both paths preserve a simple TempleOS model while adapting the final output to a phone.

## A picture made of colour numbers

A [framebuffer](Glossary#framebuffer) is memory containing an image. Program frames are **640×480 pixels**. Each pixel is an index into a [palette](Glossary#palette), a table of 16 colours.

Think of a paint-by-numbers picture: the pixel says “colour 14,” and the palette supplies the actual colour. Changing the palette can change the appearance without changing the stored pixel indices.

The mobile display is a different size. The platform scales the program image into its window while preserving its proportions. The program still reasons in TempleOS coordinates.

## Following `GrRect`

```mermaid
flowchart LR
    A[HolyC GrRect call] --> B[Drawing context: colour, bounds and flags]
    B --> C[Raster operation updates indexed pixels]
    C --> D[Kernel composes text and graphics]
    D --> E[Published frame and palette]
    E --> F[Android Canvas or iOS layers]
```

`CDC`, the drawing context, carries more than a colour. It can describe an off-screen image, clipping boundaries, transforms, and other drawing state. [Clipping](Glossary#clipping) keeps drawing within a permitted region.

Original library routines implement lines, sprites, 3D transforms, and other operations. Frequently used primitives have native fast paths in `Gfx` and `Raster`. These are algorithmic ports; they do not hand arbitrary HolyC pointers to a phone graphics API.

## Text is another layer

A program's basic text grid has 80 columns and 60 rows, using 8×8 character cells. [DolDoc](Glossary#doldoc) supplies colours and other document features. The kernel composes text with graphics and frame callbacks.

The desktop's own text can also need languages outside the TempleOS font. `Surface` uses the original font where it can; otherwise the platform draws shaped text runs above the indexed surface, with clipping and stacking rules. That multilingual UI path is separate from a program's byte-oriented console. See [Languages](Languages).

## Matching the original drawing logic

A [sprite](Glossary#sprite) is a stored graphic or drawing description used by a program. A subtle difference in a sprite operation can break collision detection even if a screenshot looks convincing.

`RasterDiffTest` compares optimized operations with the original HolyC versions retained as `*_HC`. Depending on the operation, it checks pixels, depth data, collision counts, extents, return values, and random-number consumption. Testing more than the visible picture matters: an invisible return-value difference can affect the next frame.

## Following `Snd(60)`

`Snd` takes a note number. The runtime converts it into a PC-speaker setting. `Sleep` or the music-playing code determines how long that setting lasts; `Snd;` switches it off.

The reusable `PcSpeaker` renderer turns timed changes into [PCM samples](Glossary#pcm): numbers describing the audio waveform at successive instants. Android feeds them to `AudioTrack`; iOS uses `AVAudioEngine`.

The sound resembles a square wave, alternating between high and low levels. A focus-aware speaker manager lets the active, unpaused program own the output when sound is enabled. Backgrounding or losing focus must not leave another program's note stuck on.

<details>
<summary>Go deeper: fidelity has several boundaries</summary>

The audio model follows the PC timer's square-wave periods, including the unequal high and low durations of odd timer counts. It timestamps changes so buffer scheduling does not arbitrarily change note lengths. The output adapter smooths waveform edges with a band-limiting technique, reducing unwanted high-frequency artifacts. That is a mobile output choice, not a claim to reproduce the acoustics of every physical PC speaker.

For graphics, the project supports depth buffers, transformations, palette changes, and many original drawing routines. It does not supply a complete PC graphics card. `VgaFramebuffer` implements a bounded arena-backed planar drawing adapter for selected original demos. Its existence should not be mistaken for unrestricted port I/O or general VGA emulation.

Performance and fidelity are separate questions. A frame can be correct but late; two screenshots can match while audio timing is wrong. The test suites treat those as different measurements.

</details>

**Try it:** change the rectangle's colour and position. Then open the Palette and Sound examples. Notice that a colour index, a screen coordinate, and a note number are three different kinds of input.

**Continue:** [Documents and Assets](Documents-and-Assets) explains how sprites, fonts, and image files are stored; [Performance](Performance) explains frame rate and latency.

**Code trail:** [Gfx](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/Gfx.kt), [Raster](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/Raster.kt), [Console](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/Console.kt), [PcSpeaker](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/PcSpeaker.kt), [speaker ownership](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/ProgramHost.kt), [Android audio adapter](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/app/src/main/kotlin/io/github/templeosmobile/android/AndroidShellEnv.kt), [iOS audio adapter](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_swift/App/TempleOSMobile/IOSShellEnv.swift).
