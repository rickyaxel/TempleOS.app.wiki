A successful build gives you an app. A release also needs a stable identity, a new version, authorized signing, testing, and a store upload by the owner.

These are distinct steps. A contributor can prepare and validate the code without having the owner's credentials.

## The terms behind the buttons

| Term | Meaning |
|---|---|
| Version name | The human-facing release number, such as a major/minor/patch label. |
| Build number / version code | A sequence used to distinguish uploaded builds. |
| Bundle or application identifier | The public identity linking updates to the installed app. |
| Code signing | A cryptographic signature showing that a build was authorized by the expected signer. |
| Certificate and provisioning profile | Apple-managed records used in the signing/distribution process. |
| Upload key | The Android credential used to authorize an uploaded release bundle. |
| Archive | Xcode's packaged build and associated distribution information. |
| AAB | Android App Bundle, a store-upload format from which device packages are produced. |

The published iOS bundle identifier and Android application ID are both `com.digitalcircuitstudios.templeosapp`. Keep them unchanged for updates.

## Prepare the release in the public repository

1. Review the intended source changes and release scope.
2. Increase the appropriate version/build values. iOS stores them in the Xcode project; Android uses `versionName` and `versionCode` in the app build file.
3. Run the relevant tests, generated-file checks, and unsigned/local build checks.
4. Inspect the actual packaged resources and offline audit results.
5. Commit only public source/configuration changes with a GitHub noreply author address and the required hook enabled.

The build numbers must be appropriate for the store's existing upload history. Public source alone cannot tell a contributor every number already uploaded.

## The owner completes iOS distribution

The owner uses the existing app's team, configured locally with `python3 tools/xcode/configure_signing.py`, and Xcode automatic signing. A generic iOS-device Release archive is then distributed through Xcode's Organizer to App Store Connect.

The helper's `--check` mode verifies local signing setup without displaying its value. Do not put a team identifier into the tracked project by selecting it in the project editor. The repository's release guide gives the detailed owner workflow.

## The owner completes Android distribution

The upload keystore stays outside the repository. The owner supplies it through Android Studio's signing wizard or an appropriate local environment setup, then builds the signed release bundle and verifies its signature before upload.

Google Play's app-signing key and the owner's upload key are different roles. The upload key authorizes the submission; Play App Signing manages the signing of delivered app packages.

The build intentionally blocks an ordinary `bundleRelease` without upload signing. A leftover or locally debug-signed bundle is not made upload-ready merely because its filename contains “release.”

## Keep private material private

Never commit or copy signing files, passwords, store service-account credentials, access tokens, personal account details, or device evidence into the public source or wiki. An ignored path is not permission to place secrets in the working tree.

The release document describes several historical configuration mechanisms. Under the contributor rules, prefer the owner-controlled wizard or external environment setup; do not create a credential-bearing properties file in the repository for someone else.

<details>
<summary>Go deeper: recovery follows the credential's role</summary>

A changed source filename does not repair a leaked key. Recovery means restoring access through the relevant account or replacing the compromised credential using the store's authorized process. The owner keeps the necessary recovery and backup arrangements outside the repository.

Likewise, changing the app identifier creates a different update identity. It does not fix authorization to update the existing app. Ask the owner to resolve account-level problems; keep public code changes separate from that private workflow.

</details>

**Next:** [Contributing](Contributing) explains what is safe to commit; [Troubleshooting](Troubleshooting) separates local build failures from owner-only signing issues.

**Sources:** [release workflow](https://github.com/rickyaxel/TempleOS.app/blob/main/docs/releasing.md), [binding contributor rules](https://github.com/rickyaxel/TempleOS.app/blob/main/AGENTS.md), [Android signing guard](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/app/build.gradle.kts), [signing configuration helper](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/xcode/configure_signing.py).
