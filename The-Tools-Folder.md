The tools prepare resources or ask repeatable questions about a build. They run on a developer's computer; they are not a Python interpreter hidden in the mobile apps.

Most are Python, with shell scripts, a Swift accessibility helper, and HolyC reference fixtures. Some are command-line entry points; others are helper modules imported by those entry points. Read a tool's header and arguments before running it.

## Find the right area

| Folder | Job |
|---|---|
| [app-icon](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/app-icon) | Build, compose, size, and validate the app icon artwork. |
| [asset-extraction](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/asset-extraction) | Read original ISO/font data into development resources. |
| [audio](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/audio) | Model speaker behaviour and compare captured sound with reference traces. |
| [compatibility-validation](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/compatibility-validation) | Inspect built apps and sources for offline boundaries. |
| [fidelity](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/fidelity) | Assemble source-derived scenarios and compare behaviour with the reference system. |
| [foldable](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/foldable) | Drive simulator posture and rotation tests through desktop accessibility. |
| [games-preservation](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/games-preservation) | Build original-menu, dictionary, and home-profile data; check restored programs. |
| [git-hooks](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/git-hooks) | Run public-safety and secret checks before commits. |
| [input-audit](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/input-audit) | Enforce the custom-keyboard architecture and exercise real input flows. |
| [l10n](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/l10n) | Resolve, validate, generate, and exercise localization data. |
| [native-validation](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/native-validation) | Compare translated-engine checkpoints and device benchmarks. |
| [paint-restoration](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/paint-restoration) | Inspect original image/editor behaviour and exercise the mobile Paint wrapper. |
| [parity](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/parity) | Compare Android/Kotlin and iOS/Swift images. |
| [performance-analysis](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/performance-analysis) | Run and summarize controlled program-performance comparisons. |
| [program-discovery](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/program-discovery) | Turn source and original-menu inventories into explicit catalog metadata. |
| [provenance](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/provenance) | Check document origins and declared adaptations. |
| [public-safety](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/public-safety) | Reject secrets, signing data, private identities, and local evidence in public files. |
| [reference-vm](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/reference-vm) | Run original TempleOS in a separate development VM for selected comparisons. |
| [resource-packaging](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/resource-packaging) | Generate the bundled drive, runtime libraries, catalog, and moderated copies. |
| [store-audit](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/store-audit) | Exercise the Android release app through a review-style smoke test. |
| [system-chrome](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/system-chrome) | Check how the app background meets the platform navigation region. |
| [ui-audit](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/ui-audit) | Check typography, UI rules, and localized test labels. |
| [xcode](https://github.com/rickyaxel/TempleOS.app/tree/main/tools/xcode) | Generate the project and configure private signing values locally. |

## Ordinary builds versus specialized investigations

You normally build from committed assets. ISO extraction, reference-VM captures, simulator campaigns, and report-generation tools are specialized workflows with additional inputs. A missing historical report does not mean the ordinary app build is incomplete.

Device automation can install apps, send input, and produce captures. Select the intended test target, follow the tool's guards, and keep evidence local. Do not run an entire folder as a batch just because its files are executable.

The reference VM is a separate development comparison tool. It does not change the fact that the shipped mobile app is not a PC emulator.

<details>
<summary>Browse the individual tools and fixtures</summary>

The descriptions below follow the committed tool headers and code. Configuration JSON and reference data support these tools but are not separate commands.

| File | Purpose |
|---|---|
| [app-icon/build_app_icon.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/app-icon/build_app_icon.py) | Build the TempleOS.app app icon for iOS and Android from TempleOS.png. |
| [app-icon/compose.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/app-icon/compose.py) | Icon composition: the sword runs out of the frame so the TempleOS wordmark can be large. |
| [app-icon/layout.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/app-icon/layout.py) | Icon geometry: launcher masks, placement of the pixel art, clearance measurement. |
| [app-icon/reconstruct.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/app-icon/reconstruct.py) | Reconstruct the source artwork as logical pixel art for the icon build. |
| [app-icon/render.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/app-icon/render.py) | Exact rendering of logical pixel art to any raster size. |
| [app-icon/validate.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/app-icon/validate.py) | Validation, previews and reports for the app icon build (called by build_app_icon.py). |
| [asset-extraction/extract_font.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/asset-extraction/extract_font.py) | Extract the TempleOS 8x8 system font from Kernel/FontStd.HC (public domain). |
| [asset-extraction/extract_templeos_iso.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/asset-extraction/extract_templeos_iso.py) | Extract the official TempleOS V5.03 distribution (TempleOS.ISO) byte-exactly. |
| [audio/analyze_capture.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/audio/analyze_capture.py) | Checks a recording of the device speaker against the TempleOS reference trace of the Sound example. |
| [audio/build_audio_matrix.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/audio/build_audio_matrix.py) | Builds the sound compatibility matrix of every sound-using program. |
| [audio/check_android_sound.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/audio/check_android_sound.py) | Runs a program on an Android device or emulator with the debug sound capture and checks what it played. |
| [audio/check_ios_sound.sh](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/audio/check_ios_sound.sh) | Run the iOS sound-check workflow and collect its local results. |
| [audio/compare_sweeps.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/audio/compare_sweeps.py) | Compares the Kotlin and Swift sound sweeps. |
| [audio/sound_inventory.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/audio/sound_inventory.py) | Inventory of the catalog programs that use TempleOS sound, by API. |
| [audio/templeos_snd.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/audio/templeos_snd.py) | TempleOS V5.03 sound semantics, ported line by line from the original HolyC, for reference fixtures. |
| [audio/vm_semantics.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/audio/vm_semantics.py) | Measures TempleOS V5.03's own sound and timing semantics in the reference VM. |
| [audio/vm_sound_trace.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/audio/vm_sound_trace.py) | Runs the Sound example on the original TempleOS V5.03 (reference VM) and records what it plays. |
| [compatibility-validation/offline_audit.sh](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/compatibility-validation/offline_audit.sh) | Inspect Android/iOS artifacts and source for network and import capabilities. |
| [fidelity/build_docs.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/fidelity/build_docs.py) | Generates the data-driven parts of docs/fidelity-audit from the audit records. |
| [fidelity/build_status.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/fidelity/build_status.py) | Builds docs/fidelity-audit/data/status.json, the per-program scoring table, from evidence only. |
| [fidelity/compare_vm_frames.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/fidelity/compare_vm_frames.py) | Side-by-side images of the original TempleOS (reference VM) and the app, shot by shot. |
| [fidelity/extract_scenarios.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/fidelity/extract_scenarios.py) | Builds shared/fidelity/scenarios.json from the audit's per-program specs. |
| [foldable/axctl.swift](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/foldable/axctl.swift) | Accessibility helper that finds and operates simulator-control UI elements. |
| [foldable/duo.sh](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/foldable/duo.sh) | Select simulator postures and orientations, and collect local measurements. |
| [foldable/lit.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/foldable/lit.py) | Identify the active illuminated display in a simulator capture. |
| [foldable/posture_server.sh](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/foldable/posture_server.sh) | Coordinate requested simulator posture changes with UI tests. |
| [foldable/run_duo_campaign.sh](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/foldable/run_duo_campaign.sh) | Run the posture test campaign and retain its evidence locally. |
| [games-preservation/analyze_simulator_audio.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/games-preservation/analyze_simulator_audio.py) | Check the real simulator mixer captures against the original WaterFowl opening notes. |
| [games-preservation/android_simulator.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/games-preservation/android_simulator.py) | Simulator-only preservation workflow using the app's real accessibility, input and audio adapters. |
| [games-preservation/audit.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/games-preservation/audit.py) | Evidence inventory of every V5.03 Games/Snd/Graphics/Apps file and Demo Index source. |
| [games-preservation/build_dictionary.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/games-preservation/build_dictionary.py) | Package the exact V5.03 dictionary in bounded, independently compressed blocks. |
| [games-preservation/build_home_profile.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/games-preservation/build_home_profile.py) | Recover omitted per-user directories from original application installers. |
| [games-preservation/build_menu.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/games-preservation/build_menu.py) | Derive historical metadata and previews from V5.03 DolDoc + canonical runtime rasters. |
| [games-preservation/capture_android_audio.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/games-preservation/capture_android_audio.py) | Capture actual AudioTrack samples before a subsequent idle burst overwrites the last-burst WAV. |
| [games-preservation/capture_ios_audio.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/games-preservation/capture_ios_audio.py) | Capture both real simulator mixer outputs and resolve the current app container after each install/run. |
| [games-preservation/compare_runs.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/games-preservation/compare_runs.py) | Compare real four-engine checkpoints, PCM samples and additional-program indexed images. |
| [games-preservation/restored_android_simulator.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/games-preservation/restored_android_simulator.py) | Actual simulator UI checks for the restored historical entries. Never targets physical devices. |
| [games-preservation/sound_keyboard_android.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/games-preservation/sound_keyboard_android.py) | Exercise original sound programs through the custom keyboard on an Android emulator only. |
| [games-preservation/validate.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/games-preservation/validate.py) | Validate shared identities, immutable source provenance, icon bytes, native bindings and reference pixels. |
| [games-preservation/validate_bundles.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/games-preservation/validate_bundles.py) | Compare built simulator bundles with canonical metadata, runtime assets and catalog sources. |
| [git-hooks/pre-commit](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/git-hooks/pre-commit) | Run staged public-tree checks and gitleaks when installed. |
| [input-audit/android_keyboard_ui.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/input-audit/android_keyboard_ui.py) | Exercise the actual side-by-side bench app without changing device settings or the user's app. |
| [input-audit/check_input_architecture.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/input-audit/check_input_architecture.py) | Fail builds when a new application-owned platform text client or software-keyboard request appears. |
| [input-audit/ios_keyboard_ui.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/input-audit/ios_keyboard_ui.py) | Run the actual bench bundle's keyboard UI tests without changing global device settings. |
| [input-audit/test_architecture_guard.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/input-audit/test_architecture_guard.py) | Test that the input architecture checker catches forbidden platform clients. |
| [l10n/census.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/l10n/census.py) | Reproducible localization census, including data-driven UI outside tr() calls. |
| [l10n/gen_platform.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/l10n/gen_platform.py) | Writes the platform language declarations from shared/runtime/l10n/locales.json. |
| [l10n/god_words_android.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/l10n/god_words_android.py) | Exercise God Words localization through the Android UI. |
| [l10n/hardcoded_audit.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/l10n/hardcoded_audit.py) | Finds user-visible English text that bypasses the catalogs. |
| [l10n/language_order.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/l10n/language_order.py) | Language-list order on a device, and Android/iOS parity. |
| [l10n/resolver.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/l10n/resolver.py) | Reference UI-locale resolver for TempleOS.app. |
| [l10n/run_logged.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/l10n/run_logged.py) | Run a real audit command with its output and machine-readable completion status. |
| [l10n/runtime_android.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/l10n/runtime_android.py) | Localization smoke checks on the explicitly selected Android hardware bench app. |
| [l10n/test_validate.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/l10n/test_validate.py) | Regression fixtures for defects that the former catalog validator could miss. |
| [l10n/validate.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/l10n/validate.py) | Validates the TempleOS.app UI localization. |
| [l10n/vocab.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/l10n/vocab.py) | God Words vocabulary localization. |
| [native-validation/android_device_ui.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/native-validation/android_device_ui.py) | App-level native checks on an Android device, through the accessibility tree (android_ui.Device). |
| [native-validation/bench_regress.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/native-validation/bench_regress.py) | Flag benchmark regressions between two bench result files (BenchMode .jsonl). |
| [native-validation/compare_checkpoints.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/native-validation/compare_checkpoints.py) | Compare checkpoint files of the same scenario across engines and machines. |
| [native-validation/device_bench.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/native-validation/device_bench.py) | Run the app's headless benchmark mode on a physical device and collect the results. |
| [native-validation/device_vs_host.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/native-validation/device_vs_host.py) | Compare a device bench run's checkpoint files with the host references. |
| [native-validation/summarize_bench.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/native-validation/summarize_bench.py) | Summarize BenchMode .jsonl results: one row per (program, engine, memory, duration). |
| [paint-restoration/ReferenceGR.HC](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/paint-restoration/ReferenceGR.HC) | Original-system reference fixture for GR image behaviour. |
| [paint-restoration/android_tools_workflow.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/paint-restoration/android_tools_workflow.py) | Exercise all five current mobile-wrapper tools on a real Android UI. |
| [paint-restoration/android_workflow.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/paint-restoration/android_workflow.py) | Real Android UI regression for the mobile Paint wrapper. Never clears application data. |
| [paint-restoration/compare.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/paint-restoration/compare.py) | Exact checkpoint comparison for indexed-frame replay traces; no screenshot tolerance. |
| [paint-restoration/source_inventory.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/paint-restoration/source_inventory.py) | Inventory the bundled original editor's menu surface and function boundaries. |
| [parity/compare_frames.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/parity/compare_frames.py) | Compare final indexed program frames from the Kotlin and Swift sweeps. |
| [parity/compare_ui_shots.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/parity/compare_ui_shots.py) | Compare the shell screenshots written by the Kotlin and Swift ShellUiTest(s). |
| [performance-analysis/android_ui.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/performance-analysis/android_ui.py) | Drives the Android app through its accessibility tree (uiautomator dump), like a user. |
| [performance-analysis/build_perf_report.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/performance-analysis/build_perf_report.py) | Per-program before/after table from two PerfTest JSON files. |
| [performance-analysis/engines_matrix.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/performance-analysis/engines_matrix.py) | Build compatibility tables from the translation and program records. |
| [performance-analysis/engines_tables.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/performance-analysis/engines_tables.py) | Format engine benchmark evidence into reviewable tables. |
| [performance-analysis/menu_android.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/performance-analysis/menu_android.py) | Menu-layer run on an Android device or emulator. |
| [performance-analysis/perf_android.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/performance-analysis/perf_android.py) | Plays a program on an Android device or emulator and collects the app's perf log. |
| [performance-analysis/perf_engines_android.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/performance-analysis/perf_engines_android.py) | Pure Terry vs Pure Kotlin on an Android device: the same program, input and duration on each engine. |
| [program-discovery/android_simulator.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/program-discovery/android_simulator.py) | Menu UI checks on an emulator, or an explicitly authorized hardware bench app. |
| [program-discovery/android_target.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/program-discovery/android_target.py) | Explicit Android test targets; hardware uses only the side-by-side bench app. |
| [program-discovery/build_reports.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/program-discovery/build_reports.py) | Generate reviewable inventories from the reconciled ISO and runtime manifests. |
| [program-discovery/collect_verification.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/program-discovery/collect_verification.py) | Collect actual run evidence without turning partial coverage into a global pass. |
| [program-discovery/discover.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/program-discovery/discover.py) | Reconcile every RedSea manifest entry; generate mobile discovery metadata offline. |
| [program-discovery/menus.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/program-discovery/menus.py) | Source-backed menu definitions, call sites and semantic edges. |
| [program-discovery/models_simulator.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/program-discovery/models_simulator.py) | Generated-model View/animation/exit checks, with explicit opt-in for hardware. |
| [program-discovery/test_android_target.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/program-discovery/test_android_target.py) | Hardware automation guards; mocks ensure these tests never contact a device. |
| [program-discovery/test_discovery.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/program-discovery/test_discovery.py) | Test the source-discovery and metadata reconciliation logic. |
| [provenance/doc_attribution_audit.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/provenance/doc_attribution_audit.py) | Check bundled document hashes, origin labels, and declared edits. |
| [public-safety/check_public_tree.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/public-safety/check_public_tree.py) | Keep private material out of this public repository (AGENTS.md). |
| [public-safety/test_public_tree.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/public-safety/test_public_tree.py) | Regression checks for signing identifiers and local configuration in public commits. |
| [reference-vm/capture_catalog.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/reference-vm/capture_catalog.py) | Reference captures of every catalog program in the original TempleOS (QEMU). |
| [reference-vm/fixtures.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/reference-vm/fixtures.py) | Reference fixtures from the original TempleOS V5.03 (reference VM) and their comparison with the app. |
| [reference-vm/harness/AppIO.HC](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/reference-vm/harness/AppIO.HC) | HolyC reference scenario for AppIO. |
| [reference-vm/harness/Cartesian.HC](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/reference-vm/harness/Cartesian.HC) | HolyC reference scenario for Cartesian. |
| [reference-vm/harness/EvalOrder.HC](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/reference-vm/harness/EvalOrder.HC) | HolyC reference scenario for EvalOrder. |
| [reference-vm/harness/Rng.HC](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/reference-vm/harness/Rng.HC) | HolyC reference scenario for Rng. |
| [reference-vm/harness/RoundTrip.HC](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/reference-vm/harness/RoundTrip.HC) | HolyC reference scenario for RoundTrip. |
| [reference-vm/harness/Talons.HC](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/reference-vm/harness/Talons.HC) | HolyC reference scenario for Talons. |
| [reference-vm/harness/TalonsUnmodified.HC](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/reference-vm/harness/TalonsUnmodified.HC) | HolyC reference scenario for TalonsUnmodified. |
| [reference-vm/harness/VmIO.HC](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/reference-vm/harness/VmIO.HC) | HolyC reference scenario for VmIO. |
| [reference-vm/harness/X87Probe.HC](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/reference-vm/harness/X87Probe.HC) | HolyC reference scenario for X87Probe. |
| [reference-vm/harness/XCaliberLcg.HC](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/reference-vm/harness/XCaliberLcg.HC) | HolyC reference scenario for XCaliberLcg. |
| [reference-vm/harness/XCaliberPhysics.HC](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/reference-vm/harness/XCaliberPhysics.HC) | HolyC reference scenario for XCaliberPhysics. |
| [reference-vm/measure_speaker.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/reference-vm/measure_speaker.py) | Measures the PC speaker pitch of the original TempleOS (reference VM). |
| [reference-vm/templeos_harness.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/reference-vm/templeos_harness.py) | Fast, exact I/O channels into and out of the original TempleOS V5.03 (reference VM). |
| [reference-vm/templeos_vm.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/reference-vm/templeos_vm.py) | Drive an original TempleOS V5.03 in QEMU as a behavioural reference. |
| [resource-packaging/build_bundled_fs.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/resource-packaging/build_bundled_fs.py) | Build the read-only bundled C:/ drive for both apps. |
| [resource-packaging/build_catalog.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/resource-packaging/build_catalog.py) | Generate shared/program-manifests/catalog.json - the bundled program registry. |
| [resource-packaging/build_kernel_classes.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/resource-packaging/build_kernel_classes.py) | Generate shared/runtime/KernelClasses.HC from TempleOS Kernel/KernelA.HH. |
| [resource-packaging/build_prelude_defines.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/resource-packaging/build_prelude_defines.py) | Extract TempleOS #define constants (public domain) for the system prelude. |
| [resource-packaging/build_runtime_lib.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/resource-packaging/build_runtime_lib.py) | Assemble shared/runtime/GrLib.HC from the original TempleOS graphics library. |
| [resource-packaging/gen_catalog_doc.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/resource-packaging/gen_catalog_doc.py) | Write docs/bundled-app-catalog.md from shared/program-manifests/catalog.json. |
| [resource-packaging/moderation.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/resource-packaging/moderation.py) | Content moderation of the bundled TempleOS files. |
| [store-audit/android_release_smoke.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/store-audit/android_release_smoke.py) | Store-readiness smoke test of the Android *release* build (com.digitalcircuitstudios.templeosapp), like a reviewer. |
| [system-chrome/android_nav_check.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/system-chrome/android_nav_check.py) | Checks that Android's navigation region continues the TempleOS screen. |
| [ui-audit/typography_matrix_android.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/ui-audit/typography_matrix_android.py) | Typography matrix on an Android device or emulator. |
| [ui-audit/ui_policy_check.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/ui-audit/ui_policy_check.py) | TempleOS UI policy check. |
| [ui-audit/ui_strings.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/ui-audit/ui_strings.py) | Prepare localized UI labels for tests running through a device adapter. |
| [xcode/configure_signing.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/xcode/configure_signing.py) | Configure this clone's Apple signing team without changing the public Xcode project. |
| [xcode/gen_xcodeproj.py](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/xcode/gen_xcodeproj.py) | Generate temple_os_swift/App/TempleOSMobile.xcodeproj/project.pbxproj. |

</details>

**Next:** [Testing](Testing) gives a small set of useful starting commands; [Contributing](Contributing) explains how generated output should be reviewed.
