The Swift package can be tested on a Mac, and the app can be built for an iOS simulator without store signing. A physical-device or store build adds a separate signing step.

[Xcode](Glossary#xcode) includes Apple's compiler, SDKs, simulator tools, and project editor. The source can support older iOS devices while still requiring a newer SDK to compile.

## 1. Use a compatible Mac toolchain

Install Git, Python 3, and Xcode with its command-line tools and a suitable iOS simulator runtime.

For the current app source, use the **Xcode 27.1 / iOS 27.1 SDK toolchain** described by the adaptive-display implementation. It references SDK APIs such as reserved display regions that an older compiler SDK may not know. The older README's “Xcode 16+” statement is insufficient for that app source.

The deployment target—the oldest iOS version the built app targets—is still **iOS 16.0**. `#available` checks protect use of newer APIs when running on older systems; they do not teach an old SDK declarations it does not contain.

Check the selected tools:

```sh
xcodebuild -version
swift --version
```

If Xcode is installed but only standalone Command Line Tools are selected, choose the full Xcode installation in Xcode's settings. Finish any first-run component installation before building.

## 2. Get the source and test the package

```sh
git clone https://github.com/rickyaxel/TempleOS.app.git
cd TempleOS.app
git config core.hooksPath tools/git-hooks
cd temple_os_swift/TempleCore
swift test
```

`TempleCore` contains the runtime and shared UI logic without UIKit. The package also defines `PureSwift`, its tests, and a small C target for atomic coordination. The package uses Swift tools version 6.0 and Swift 5 language mode for these targets.

Normal tests and builds use committed shared assets. Original-ISO diagnostics are optional and separate.

## 3. Build for a simulator

Return to the repository root:

```sh
cd ../..
xcodebuild -project temple_os_swift/App/TempleOSMobile.xcodeproj \
  -scheme TempleOSMobile \
  -destination 'generic/platform=iOS Simulator' \
  -configuration Debug \
  -derivedDataPath build/wiki-ios \
  CODE_SIGNING_ALLOWED=NO build
```

[Derived data](Glossary#derived-data) is Xcode's generated build output. The app is placed under `build/wiki-ios/Build/Products/Debug-iphonesimulator`.

To launch it, open `temple_os_swift/App/TempleOSMobile.xcodeproj`, choose an installed iOS simulator for the `TempleOSMobile` scheme, and press Run. A generic destination builds the app but does not select and boot a particular simulator for you.

## 4. Verify the generated project

From the repository root:

```sh
python3 tools/xcode/gen_xcodeproj.py --check
python3 tools/l10n/gen_platform.py --check
```

The Xcode project comes from a generator. If an intended project change is needed, update that generator rather than leaving an unexplained manual divergence. Display name and language declarations also have a generator.

## 5. Understand device signing separately

For the published app, signing uses **the owner's team, set up locally with `python3 tools/xcode/configure_signing.py`**. Automatic signing stays enabled. Account-specific values belong only in the ignored local configuration and must never enter the project, wiki, or commit history.

Contributors can use their own local development configuration as described in the release guide, with any development identifier override kept local. Never change the published bundle identity to make a build error disappear, and never use a development override for store updates.

<details>
<summary>Go deeper: identity and project structure</summary>

The app's public bundle identifier is `com.digitalcircuitstudios.templeosapp`. Historical code, test, and benchmark names are separate from that store identity. Their different spellings are not an invitation to rename them together.

`AppDelegate` manages app/scene lifecycle and the view controller. `TempleView` draws and routes input. `IOSShellEnv` supplies files, session persistence, and audio. `DisplayContextAdapter` measures the actual view's usable geometry. The shared package contains the language and runtime rather than UIKit-dependent controls.

</details>

**Next:** [Testing](Testing) for UI and parity checks; [Releasing in Plain English](Releasing-in-Plain-English) for archives and owner-only distribution.

**Build sources:** [Swift package](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_swift/TempleCore/Package.swift), [Xcode project generator](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/xcode/gen_xcodeproj.py), [display adapter](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_swift/App/TempleOSMobile/DisplayContextAdapter.swift), [local-signing helper](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/xcode/configure_signing.py), [release instructions](https://github.com/rickyaxel/TempleOS.app/blob/main/docs/releasing.md).
