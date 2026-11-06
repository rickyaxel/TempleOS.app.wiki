A test is a repeatable question with an expected answer. The useful question is not just “did the test turn green?” but “which behaviour did it check?”

## Start small, then widen the experiment

```mermaid
flowchart TD
    A[One language rule or function] --> B[Runtime and filesystem integration]
    B --> C[Program replay and engine parity]
    C --> D[Actual app input, layout and lifecycle]
    D --> E[Physical-device performance and usability]
```

A [unit test](Glossary#unit-test) checks a focused piece. An [integration test](Glossary#integration-test) checks pieces working together. A UI test interacts with the app. Each catches failures the others may miss.

## The main kinds of evidence

| Area | Typical checks | Limit of the conclusion |
|---|---|---|
| HolyC rules | Shared source vectors with expected output or expected compile error. | The tested language rules, not every possible program. |
| Memory and limits | Invalid accesses, stack limits, malformed inputs, regression cases. | Tested boundaries, not a security proof. |
| Raster operations | Native routines against retained original HolyC. | The compared inputs and observable outputs. |
| Filesystem | Copy-on-write, whiteouts, path handling, quota, restoration. | Virtual-drive behaviour under those cases. |
| Shell and input | Windows, drafts, keyboard events, menus, rotation, pause/resume. | Tested layouts and event sequences. |
| Engine parity | Interpreter versus translated code, within and across platforms. | Agreement for those replays and checkpoints. |
| Audio | Note events, timing, sample output, lifecycle release. | Measured waveform behaviour; not every listener's experience. |
| Localization | Keys, placeholders, resolver vectors, text layout, vocabulary IDs. | Structure and tested rendering; not native-speaker approval. |
| Packaging | Offline checks, asset identity, moderation and attribution. | What the inspected artifacts contain. |

## Run the ordinary suites

From the repository root:

```sh
cd temple_os_kotlin
./gradlew :core:test :purekotlin:test
cd ../temple_os_swift/TempleCore
swift test
```

These are host tests: they do not require an unlocked phone. Swift tests require a compatible Mac toolchain. Some diagnostic suites are opt-in, and original-ISO comparison cases may require the optional extracted reference material.

The HolyC vector runner reads the `//EXPECT:` or `//EXPECT-ERROR:` part of each shared file. A passing vector must produce the expected result and finish; printing the right text and hanging is not enough.

## Run a catalog comparison

These commands use the bundled drive. Run from the repository root, using the same memory cap on each side:

```sh
cd temple_os_kotlin
./gradlew :core:test --tests '*SweepTest*' \
  -Dtempleos.sweep=Catalog -Dtempleos.memmb=96
cd ../temple_os_swift/TempleCore
TEMPLEOS_MEMMB=96 TEMPLEOS_SWEEP=Catalog \
  swift test -c release -Xswiftc -enable-testing --filter SweepTests
cd ../..
python3 tools/parity/compare_frames.py Catalog
```

A [sweep](Glossary#sweep) runs a collection of programs with bounded synthetic input. `Catalog` reads the shipped content; other selections such as `Games` can use the optional ISO extraction. The catalog includes unsupported discovery entries, so read its per-program results rather than interpreting a completed sweep as universal compatibility.

<details>
<summary>Go deeper: translated-engine parity</summary>

From `temple_os_kotlin`:

```sh
./gradlew :purekotlin:test --tests '*ParityTest.sweepAll' \
  -Dtempleos.parity=all
```

Then from `temple_os_swift/TempleCore`:

```sh
TEMPLEOS_PARITY=all swift test -c release -Xswiftc -enable-testing \
  --filter ParityTests.testSweepAll
```

The differential harness uses matched input and virtual timing, and compares more than the final picture. These runs can be expensive. A targeted failing scenario is usually a better first debugging step than repeatedly launching every diagnostic suite.

</details>

## Check generated files and app boundaries

From the repository root:

```sh
python3 tools/xcode/gen_xcodeproj.py --check
python3 tools/l10n/gen_platform.py --check
python3 tools/l10n/validate.py
python3 tools/input-audit/check_input_architecture.py
python3 tools/public-safety/check_public_tree.py
```

After building the Android release APK and an iOS app into the named derived-data directory:

```sh
tools/compatibility-validation/offline_audit.sh build/wiki-ios
```

Read the whole audit output. The script can print informational messages and skip an artifact when the APK, tools, or iOS bundle is missing. Its final success line alone does not prove both artifacts were examined.

## What still needs human or device judgement

Physical keyboards, assistive technologies, audio routes, thermal load, low-memory behaviour, and long gameplay sessions deserve tests on the relevant devices. A simulator cannot certify all of those.

Historical documents contain several different suite counts and later corrections. This wiki does not turn them into a new full-suite pass. The documentation-specific verification run checked the eight short tutorial snippets through two Kotlin test cases; it did not rerun every device campaign.

**Continue:** [Contributing](Contributing) connects a change to appropriate checks. [Source Notes](Source-Notes) explains how to read conflicting historical reports.

**Code trail:** [Kotlin core tests](https://github.com/rickyaxel/TempleOS.app/tree/main/temple_os_kotlin/core/src/test/kotlin/io/github/templeosmobile/core), [Swift tests](https://github.com/rickyaxel/TempleOS.app/tree/main/temple_os_swift/TempleCore/Tests), [shared vectors](https://github.com/rickyaxel/TempleOS.app/tree/main/shared/test-vectors), [testing reference](https://github.com/rickyaxel/TempleOS.app/blob/main/docs/testing.md), [offline audit](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/compatibility-validation/offline_audit.sh).
