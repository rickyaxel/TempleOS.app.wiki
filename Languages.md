Changing the interface language changes the app's instructions and controls. It does not translate a HolyC program, rename its variables, or rewrite the original TempleOS documents.

[Localization](Glossary#localization), often shortened to `l10n`, adapts app-owned text and presentation for a language or region. A [locale](Glossary#locale) is a language/region/script choice; several locales can share one translation catalog.

## Follow one label

```text
The UI asks for a key, such as a menu-label key
→ L10n chooses the current catalog
→ it resolves the translated template, falling back when needed
→ arguments are inserted once
→ Surface measures and draws the text
```

A stable key separates an action from its wording. Changing the language does not need to rebuild a menu's callback or throw away a dialog's current input.

The installed app name has one source: `app_name` in `locales.json`. Catalogs insert it with `{app}`; platform generation and brand tests keep the name consistent. “TempleOS.app” remains the app name in every language.

## How the committed resolver chooses

1. Use a supported in-app manual choice, if one exists.
2. Otherwise, consider the device's preferred language list in order.
3. Fall back to `en-US` if nothing matches.

Tags are normalized, aliases and exclusions are applied, and whole-subtag prefixes are considered. The device region helps choose a variant within a supported language family. This uses local settings, not IP geolocation. Bare Chinese without the required script or region is not guessed.

Selecting **Automatic** clears the saved manual choice. An unsupported stored choice is ignored. A language change redraws app-owned UI without restarting programs or discarding drafts.

## What changes and what stays original

| Changes with the app language | Remains original or technical |
|---|---|
| Menus, dialogs, toolbars, settings, toasts, and many accessibility labels. | HolyC source, identifiers, paths, compiler/kernel errors, and program output. |
| App-owned catalog notes and filesystem error wording. | Original program menu strings and executable expressions. |
| God Words display translations. | The chosen word-entry identities and English Bible passages. |

The branded introduction currently remains English by the project's branding contract. Console-bound app text uses `tr8`: it displays the translation when the CP437 font can represent it, otherwise English.

## Drawing a script the original font lacks

The original 8×8 font covers CP437, not all world scripts. If a UI string fits that character set, it can be drawn directly into the indexed surface. Otherwise `Surface` records a text run for the platform text engine.

That engine handles [shaping](Glossary#text-shaping)—how characters join or combine—and [bidirectional text](Glossary#bidirectional-text), such as a right-to-left sentence containing numbers. The desktop supplies clipping and layer information so text behind another window stays hidden.

Right-to-left text is aligned appropriately. The entire TempleOS desktop and HolyC source are not mirrored.

## God Words: same pick, different wording

The word algorithm selects an entry from the canonical vocabulary. The window stores the entry ID, then looks up its display translation. Changing language therefore redraws the same picks rather than drawing new randomness.

The vocabulary has 7,569 indexed entries. Translation files identify the canonical list with a digest. Missing, invalid, or mismatched translations fall back to the English entry. Some preserved names and fragments are explicitly tracked rather than advertised as newly translated words.

<details>
<summary>Go deeper: catalogs, ordering, and validation</summary>

The committed manifest describes 89 locales served by 73 catalogs. These counts are an inventory, not 89 independently reviewed translations. Catalog `$review` fields flag wording that needs native-speaker review.

The language picker shows each language's own name followed by its English name. It sorts using the current UI locale's platform collator—a comparison rule sensitive to language—then uses stable IDs to break ties. Android and iOS can differ where their collation data differs. Selection is stored by ID, never by row number.

`gen_platform.py` generates the platform language declarations and app display name. Validators check catalog keys, placeholders, locale resolution vectors, vocabulary identities, and coverage. English plus the current catalog are loaded rather than retaining every language in memory.

This page describes the resolver in the public source revision listed on Home.

</details>

**Try it:** produce a few God Words picks, then change the interface language. The display can change while the picked entries remain the same. Compare that with an original document, whose text stays unchanged.

**Continue:** [The Desktop](The-Desktop) covers the input character boundary; [Testing](Testing) shows how shared localization vectors are used.

**Code trail:** [locales manifest](https://github.com/rickyaxel/TempleOS.app/blob/main/shared/runtime/l10n/locales.json), [L10n and locale resolver](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/L10n.kt), [language-list ordering](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/LanguageList.kt), [God Words vocabulary](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/ui/GodVocab.kt), [localization guide](https://github.com/rickyaxel/TempleOS.app/blob/main/docs/localization.md), [vocabulary guide](https://github.com/rickyaxel/TempleOS.app/blob/main/docs/localization-vocabulary.md), [generation tool](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/l10n/gen_platform.py).
