Building turns the repository's source and assets into an Android app package. You can build and test a local copy without access to the owner's store accounts.

An [SDK](Glossary#sdk) supplies platform tools and APIs. A [JDK](Glossary#jdk) supplies Java tools used by the Kotlin/Gradle build. [Gradle](Glossary#gradle) coordinates the modules and build steps.

## 1. Prepare the tools

For this source revision, install:

- Git and Python 3.
- JDK 21.
- Android Studio or command-line Android SDK tools, with platform 36 and build-tools 36.x.
- An Android emulator if you want to run the app without a physical phone.

The repository includes the Gradle wrapper, which selects Gradle 8.13. Its build files select Android Gradle Plugin 8.12.3 and Kotlin 2.2.10. You do not need to install a separate global Gradle version.

Check `java -version`. If it is not the intended JDK, configure `JAVA_HOME` in your local environment. Let Android Studio record the SDK location in the ignored `temple_os_kotlin/local.properties`, or configure `ANDROID_HOME`. These are machine settings; do not commit them.

## 2. Get the source

```sh
git clone https://github.com/rickyaxel/TempleOS.app.git
cd TempleOS.app
git config core.hooksPath tools/git-hooks
```

This is the project's public repository. Ordinary builds use the committed resources in `shared`; no ISO extraction, secondary source repository, or secret is required.

## 3. Test the core and build a debug app

```sh
cd temple_os_kotlin
./gradlew :core:test
./gradlew :app:assembleDebug
```

The APK appears at:

```text
temple_os_kotlin/app/build/outputs/apk/debug/app-debug.apk
```

An [APK](Glossary#apk) is an installable Android package. A debug build is intended for development and uses local development signing.

The app's minimum Android API level is 24, and its target/compile SDK is 36. The target SDK describes which Android platform behaviour the app opts into; it does not make API level 36 the minimum device level.

## 4. Run it on an emulator

Create and start an emulator in Android Studio's Device Manager, then run the `app` configuration. Alternatively, from `temple_os_kotlin`, with one intended emulator connected:

```sh
./gradlew :app:installDebug
```

Open TempleOS.app, run a Terminal expression, open a bundled example, and save a new file. If you already have a store-signed installation, avoid replacing or uninstalling it to solve a signature mismatch: it may contain work you need. Use an emulator or the project's separate benchmark variant where appropriate.

## 5. Try the release configuration

```sh
./gradlew :app:assembleRelease
```

The release APK is under `app/build/outputs/apk/release`. It uses optimization and resource shrinking. Without the owner's configured upload key, local release APKs use debug signing; they are not store-upload artifacts.

The **App Bundle** task, `:app:bundleRelease`, deliberately refuses an ordinary store bundle without release signing. Do not disable that guard to prepare a release. [Releasing in Plain English](Releasing-in-Plain-English) explains the owner-controlled step.

<details>
<summary>Go deeper: what the build includes</summary>

`core` contains the platform-neutral runtime and desktop. `purekotlin` contains generated translations. `app` depends on both and supplies Android adapters. `translator` is a development tool, not an on-device compiler for Kotlin.

`syncTempleAssets` packages shared runtime files, the virtual drive, index, and catalog. The pre-build input audit rejects accidental native software-keyboard clients in application-owned source. Runtime dependencies use the platform and the project's modules rather than a web runtime.

</details>

**Next:** [Testing](Testing) for broader checks, or [Troubleshooting](Troubleshooting) for SDK, JDK, and signing-mismatch errors.

**Build sources:** [Android README](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/README.md), [app build configuration](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/app/build.gradle.kts), [root plugin versions](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/build.gradle.kts), [Gradle wrapper configuration](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/gradle/wrapper/gradle-wrapper.properties), [module settings](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/settings.gradle.kts).
