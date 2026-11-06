This is the deeper reference behind the wiki's current-behaviour claims. The public repository contains useful engineering documents written at different stages. Some retain historical tables below later corrections.

The wiki was checked against public commit `d1d85bc47d9fe64f5e1e46f9fd8e87beca0fb6f4`. Where prose and implementation disagree, the explanations use the committed code and current manifests. This page records those differences so a reader following an older source link is not left guessing.

## Important differences from older prose

| Topic | Current source evidence and wiki treatment |
|---|---|
| Software keyboard | Older UI/architecture text describes platform IME or `UIKeyInput` use and replacement with `?`. The current [input policy](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/InputCharacterPolicy.kt) and [architecture guard](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/input-audit/check_input_architecture.py) implement an app-owned keyboard boundary and atomic CP437 conversion. |
| Low arena memory | The runtime specification describes a faulting low guard region. [Arena](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/Arena.kt) permits in-range low memory; `GUARD` names the heap start, not an access prohibition. |
| Memory caps | Historical documents quote 32/64 or other combinations. The [Android adapter](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/app/src/main/kotlin/io/github/templeosmobile/android/AndroidShellEnv.kt) and [iOS adapter](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_swift/App/TempleOSMobile/IOSShellEnv.swift) select 32, 72, or 96 MiB. |
| Native service count | Older architecture/security pages quote 171 or 180. Current boot registers `Natives`, `NativesSys`, `DocumentRuntime`, and `SourceServices`; a documentation verification boot counted 239 table entries. See [Kernel.boot](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/Kernel.kt). |
| Opcode count | The approximate older “110” description is replaced with 116 base declarations and 41 fused forms when exact detail matters. See [Op](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/Op.kt) and [Quicken](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/Quicken.kt). |
| Frame interval | Older prose attributes the original approximately 29.97 Hz constant directly to the mobile scheduler. Current [Kernel](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/Kernel.kt) uses `FRAME_NS = 33_333_333`, about 30 Hz. |
| Signed division overflow | One security paragraph says `I64_MIN / -1` yields `I64_MIN`. [Vm](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/Vm.kt) explicitly raises `DivZero` for this case and the corresponding remainder operation. |
| Registry | Some older compatibility text calls it nonpersistent. [NativesSys](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/NativesSys.kt) implements a registry backed by the virtual `C:/Home/Registry.HC`. |
| Callback cancellation | Early security notes describe callbacks as non-preemptible apart from a final guard. Current [Kernel](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/Kernel.kt) supplies callback-yield and callback-break hooks as well as bounded execution. |
| Engine model | Interpreter-only descriptions predate [NativeRuntime](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/purenative/NativeRuntime.kt), generated modules, stale-source checks, and the restricted [DynExpr](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/dynexpr/DynExpr.kt) evaluator. |
| Document and graphics compatibility | Historical blanket exclusions predate [DocLib](https://github.com/rickyaxel/TempleOS.app/blob/main/shared/runtime/DocLib.HC), [DocumentRuntime](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/DocumentRuntime.kt), [SourceServices](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/SourceServices.kt), the dictionary, and [VgaFramebuffer](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/kernel/VgaFramebuffer.kt). These are selected service restorations, not general PC hardware access. |
| Catalog size and limitations | Old 96-program/35-game inventories are historical. The [current catalog](https://github.com/rickyaxel/TempleOS.app/blob/main/shared/program-manifests/catalog.json) has 246 entries including discovery records; the four partial entries are Talons, Titanium, PredatorPrey, and PoleZeros. |
| Cross-platform maths | Older frame reports attribute differences to separate platform transcendental functions. Current Kotlin uses `StrictMath`; [Swift fdlibm](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_swift/TempleCore/Sources/TempleCore/HolyC/FdLibm.swift) is intended to match it, with stated NaN caveats. |
| iOS build requirements | “Xcode 16+” predates the current [display adapter](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_swift/App/TempleOSMobile/DisplayContextAdapter.swift)'s iOS 27.1 SDK references. Build-tool requirements and the iOS 16 deployment target are different facts. |
| Development-tool languages | Architecture prose calls the tools Python. [The tools tree](https://github.com/rickyaxel/TempleOS.app/tree/main/tools) also contains shell, Swift, and HolyC fixtures; none of these development workflows implies a bundled Python runtime. |
| Test and performance totals | The reference docs contain dated snapshots and subsequent amendments. The wiki describes what the suites test without claiming a fresh full-suite/device pass. |

## Missing reports

Some committed documents mention validation reports that were intentionally excluded because they contained private device or machine details. The wiki does not link to those missing files or reconstruct them. It links to available source, test code, manifests, and sanitized engineering references instead.

Likewise, the source tree contains a translation manifest but not every README/report path named in historical prose. [Execution Engines](Execution-Engines) is grounded in the translator and runtime code themselves.

## What was checked for this wiki

- Drafted against a committed source snapshot, leaving the working checkout's ongoing edits outside the documentation basis.
- Ran the eight short HolyC tutorial snippets through two Kotlin test cases; both passed.
- Inspected the actual `Add` function bytecode used in the compiler walkthrough.
- Checked wiki page links, glossary anchors, and repository paths against the source snapshot before publication.
- Scanned wiki text and reachable Git history for private identifiers and secrets, and verified commit identities.

These are documentation checks. They do not replace a release's app builds, complete test suites, device testing, signing, or store review.

**Return to:** [Home](Home), [Testing](Testing), or [Contributing](Contributing).
