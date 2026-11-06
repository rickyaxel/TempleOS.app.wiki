Start with a small, observable behaviour: a command that gives the wrong answer, a control that sticks, a translation that clips, or a build step that fails. A concrete example makes a change easier to understand and test.

The repository's [AGENTS.md](https://github.com/rickyaxel/TempleOS.app/blob/main/AGENTS.md) is the binding public-safety and identity policy. Read it before editing or committing.

## Find the right level

| Change | Start here | What else to consider |
|---|---|---|
| HolyC syntax or meaning | `holyc` / `HolyC` and shared vectors. | Both runtimes and the native translator may need corresponding changes. |
| Drawing or sound | Kernel graphics/audio services. | Original-reference and cross-platform comparisons. |
| Desktop interaction | Shared UI logic and input model. | Both adapters, rotation, focus, and lifecycle. |
| Translation wording | Shared localization catalogs. | Placeholders, native-speaker review, and actual text layout. |
| Bundled content | Source provenance and packaging tools. | Binary attachments, declared moderation, and generated catalogs. |
| Build or project structure | Gradle files or the Xcode generator. | Store identity and generated-file checks. |
| Documentation | The source that proves the claim. | Whether the statement is current, historical, or a future design. |

## Work with the existing checkout

Inspect `git status` first. Uncommitted work may belong to someone else. Do not reset, reformat, stage, or commit it merely because it is nearby.

The project has one public source repository. Do not create a private mirror, another remote, a submodule copy, or imported history as a convenience. Work within the authorized repository workflow.

A [commit](Glossary#commit) is a recorded snapshot of a change. Here, treat it as public the moment it is made, even before pushing.

## Keep public identity stable and private identity out

The app's public bundle/application ID stays `com.digitalcircuitstudios.templeosapp`. Historical code-level names also stay in place. Changing all names to “tidy them up” can break updates, saved data, or test configurations.

Never put signing keys, passwords, tokens, store-account details, team identifiers, personal email addresses, machine paths, device identifiers, personal-device captures, or raw validation bundles in a commit. Signing material belongs outside the working tree, even if a path is ignored. Keep necessary local evidence private and publish only a sanitized summary.

Configure Git with your public name and your GitHub noreply address before committing. Do not use a personal email address. For wiki maintenance, commit locally with that identity; do not assume a web edit uses the same Git author configuration.

## Let generators own generated output

- The Xcode project comes from `tools/xcode/gen_xcodeproj.py`.
- Platform display-name and language declarations come from `tools/l10n/gen_platform.py`.
- Pure Kotlin and Pure Swift generated programs come from `temple_os_kotlin/translator`.
- Bundled metadata and selected runtime resources have packaging generators.

Change the relevant source or generator, regenerate, and review the result. Editing generated files alone creates a change that the next generation can erase.

## Make the change reviewable

Describe the trigger, the old result, and the intended new result. For example: “After pausing while holding Left, the game continues steering on resume; releasing held keys on pause makes it resume neutral.” That is more useful than “input improvements.”

Choose checks that test the behaviour you changed. A runtime bug often deserves a shared regression vector. A wording correction may need catalog validation and a layout check, rather than a new test repeating the wording.

## Before committing

```sh
git config core.hooksPath tools/git-hooks
python3 tools/public-safety/check_public_tree.py
```

The pre-commit hook checks staged files and runs gitleaks when installed. Never bypass it with `--no-verify` or weaken it to publish forbidden material. A genuine false positive needs a narrowly justified rule change, documented in the commit message.

Run the relevant checks from [Testing](Testing), review the staged diff, and keep unrelated work out of the commit. Do not publish raw logs merely to prove a test ran.

## Report security defects privately

Use the repository's **Security → Report a vulnerability** flow described in [SECURITY.md](https://github.com/rickyaxel/TempleOS.app/blob/main/SECURITY.md). Public issues are appropriate for ordinary bugs, but not for disclosing an exploitable security problem before it is addressed.

**Continue:** [The Tools Folder](The-Tools-Folder) helps find the right checker; [Releasing in Plain English](Releasing-in-Plain-English) separates contribution work from owner-only distribution.
