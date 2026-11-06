The desktop keeps programs, documents, and tools usable on screens with very different shapes. Its central object, `Shell`, owns the window list, focus, menus, dialogs, keyboard state, and saved session.

A [shell](Glossary#shell) is the interface through which you work with the environment. Here it is a graphical desktop with a Terminal inside it.

## Space decides the layout

On a narrow screen, the shell shows a **window deck**: one main window at a time, with tabs or a window list to switch between them. With more room, it can show overlapping windows that you move, resize, maximize, or tile.

Portrait often gives the deck and landscape often gives overlapping windows. On iOS, usable dimensions and reserved display regions also influence the choice. Rotation changes the layout; it does not inherently recompile the program or discard an editor draft.

The desktop is drawn largely into a logical-pixel surface. A [logical pixel](Glossary#logical-pixel) is a layout unit before the platform scales it to physical screen pixels. This keeps the original small font and borders consistent across display densities.

## Choose the tool for the job

| Window | What you use it for | What is happening underneath |
|---|---|---|
| Terminal | Try HolyC statements and filesystem commands. | A persistent Pure Terry kernel keeps declarations between commands. |
| HolyC Editor | Write, save, and run source; undo and redo edits. | An editor buffer keeps text and preserves original binary attachments. |
| Files | Browse, create, rename, copy, move, delete, and restore. | Operations go through the layered virtual filesystem. |
| Games and Programs | Discover original menu entries and catalog programs. | Metadata maps each action to a source path or launch expression. |
| Documentation | Read original documents and follow links. | DolDoc is interpreted with provenance notices. |
| God Words | Pick words or Bible passages. | The word-selection algorithm chooses entry identities; localization changes their display. |
| Paint | Draw with pen, line, rectangle, fill, and eraser tools. | A mobile-authored image editor writes TempleOS `.GR` images. |
| Settings and Language | Adjust presentation, sound, engine choice, and UI language. | Shell settings are persisted locally. |
| About | Read project attribution and disclosures. | App-owned explanatory text, translated through the UI catalogs. |

Paint is not the original TempleOS sprite editor. The engine selector applies to executable bundled programs, not to whether the desktop's Paint window suddenly becomes HolyC.

## Input belongs to a focused window

[Focus](Glossary#focus) identifies the window receiving keyboard input. A touch on a program frame is mapped back to TempleOS mouse coordinates. Program controls can send arrow keys, action keys, menu shortcuts, and mouse-wheel steps.

The mouse mode can choose left click, right click, or movement without a pressed button where offered. This matters for a program such as Maze: drawing and asking it to solve are different mouse actions.

Held keys generate a press, repeats, and a release. The repeat model starts after about 250 milliseconds and then repeats around 30 times per second. Focus changes, pause, and lifecycle changes release held input so a game does not keep steering after you switch away.

## The software keyboard is part of the app

Both clients render a custom TempleOS keyboard and key controls. Android does not expose a native software `InputConnection`; iOS does not conform to `UIKeyInput` or `UITextInput`. Hardware adapters still translate physical key events.

Paste and the character picker use the same application-owned editing model. External text is normalized and converted to CP437 as a complete operation. If it contains unsupported characters, it is rejected without silently replacing characters or partially changing the draft. UI translation does not make HolyC source Unicode text.

## What survives closing the app?

The session records open windows, relevant positions, settings, editor drafts and cursor information, and Terminal history. Program windows restart from source after session restoration. A saved game file may survive through the virtual drive; arbitrary live program memory does not.

A draft is useful protection, but saving a named file is still how you make it available to Files and other programs.

<details>
<summary>Go deeper: the platform still has important work</summary>

The shell supplies rendering state and actions. Android's and iOS's adapters handle display updates, safe areas, hardware keys, audio devices, app lifecycle, and accessibility nodes. Multilingual text can use the platform text engine even though window borders and most graphics are pixels in the shared surface.

The iOS display adapter also models reserved regions and occlusions for adaptive layouts. Simulator-specific foldable test tools exercise those transitions; their presence is not evidence of testing every physical device.

Accessibility adapters expose controls from the custom view, but that alone does not establish that every original game is accessible with a screen reader.

</details>

**Try it:** create a draft, switch to Files, return to the Editor, and rotate the device. Then save the file and reopen the app. Observe what is persisted and what is rerun.

**Continue:** [The C: Drive](The-C-Drive) explains storage; [Languages](Languages) explains readable text across scripts.

**Code trail:** [Shell](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/Shell.kt), [Surface](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/Surface.kt), [Keyboard](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/Keyboard.kt), [character policy](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/InputCharacterPolicy.kt), [built-in small apps](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/SmallApps.kt), [iOS layout policy](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_swift/TempleCore/Sources/TempleCore/UI/DisplayLayout.swift), [Android accessibility](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/app/src/main/kotlin/io/github/templeosmobile/android/AccessibilityAdapter.kt), [iOS accessibility](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_swift/App/TempleOSMobile/AccessibilityAdapter.swift).
