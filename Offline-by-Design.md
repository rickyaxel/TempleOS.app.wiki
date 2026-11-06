Everything needed for the Classic experience arrives with the app: programs, documentation, runtime libraries, fonts, and translation catalogs. First launch does not need to fetch a missing piece.

This is a property of the packaged app. Installing development tools, downloading build dependencies, or viewing this GitHub wiki can still require internet access.

## Follow the possible entry points

An app can acquire outside content through more than an obvious download button. The project checks both network access and platform routes such as URL handlers, document pickers, and share extensions.

| Area | Current design |
|---|---|
| Android network permission | No `INTERNET` permission; the main manifest declares no permissions. |
| iOS network code | No networking client or network feature in the app. |
| Program downloads | Absent. |
| File import | No document-picker or external-file import workflow. |
| URL and share handling | No content-opening URL scheme, share extension, or Android content intent route. |
| Accounts, analytics, advertising, purchases | Absent. |
| Translation | Bundled catalogs resolved on the device. |
| Clipboard paste | A user-initiated text-editing action, handled by the app's character policy. |

“Offline” does not mean the phone itself is disconnected. It means the app's intended functions do not depend on network services.

## Why inspect the built app too?

Source inspection can miss something added by a build configuration or dependency. The offline audit checks both source and artifacts: the actual Android package and iOS application produced by the build.

An [artifact](Glossary#artifact) is an output such as an app package. The audit examines manifests, dependencies, classes or symbols, platform configuration, and inbound-content routes. That is stronger evidence than merely searching for the word “internet” in a README.

## What an offline test shows

A useful acceptance run starts with a fresh test installation in airplane mode, opens the desktop, runs Terminal code, opens bundled content, and saves and reopens a file. It checks first-use behaviour rather than only a cached session.

Do that on a disposable test installation. Clearing an existing installation can delete the user's work. An iOS simulator run while the development computer is online is not, by itself, a measured airplane-mode test.

## The trade-off you feel

Your work stays local, but there is no automatic cloud copy or cross-device synchronization. Updates arrive as app updates. A future online catalog would require new code and a new review of permissions, content handling, and trust boundaries.

The Online Mode and Developer Mode documents are proposals. They are useful for understanding possible directions; they are not hidden features waiting for an account to unlock them.

**Continue:** [The C: Drive](The-C-Drive) covers persistence; [Releasing in Plain English](Releasing-in-Plain-English) distinguishes an offline product from an online distribution process.

**Read the checks:** [offline audit script](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/compatibility-validation/offline_audit.sh), [Android manifest](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/app/src/main/AndroidManifest.xml), [iOS Info.plist](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_swift/App/TempleOSMobile/Info.plist), [iOS privacy manifest](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_swift/App/TempleOSMobile/PrivacyInfo.xcprivacy), [offline specification](https://github.com/rickyaxel/TempleOS.app/blob/main/docs/offline-release-specification.md), [online design notes](https://github.com/rickyaxel/TempleOS.app/blob/main/docs/future-online-mode.md).
