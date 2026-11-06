TempleOS.app brings together original TempleOS material, independently written mobile code, and a few separately attributed components. Keeping those origins distinct is part of explaining the project honestly.

[Public domain](Glossary#public-domain) and [license](Glossary#license) are related but different ideas: public-domain status concerns copyright restrictions, while a license gives permission under stated terms. Attribution records who made something even when reuse is permitted.

## The main sources of the project

| Material | Credit and provenance |
|---|---|
| TempleOS and HolyC | Terry A. Davis. The original distribution states that his work is public domain. |
| Mobile runtime, shell, adapters, and tools | TempleOS.app contributors; the repository's own code is released under the Unlicense. |
| Bundled original programs and documents | Derived from the TempleOS V5.03 ISO, with disclosed exclusions and six content-moderation exceptions. |
| Standard 8×8 font | TempleOS's own credits attribute the data in `FontStd.HC` to FreeDOS and describe it as public domain. |
| King James Bible file | The Project Gutenberg text included with TempleOS; its original header is retained. |
| Swift mathematical functions | A port of Sun's fdlibm 5.3 sources, with the required permissive notices preserved in `FdLibm.swift`. |
| PCI device list | Third-party material included with TempleOS, attributed separately in the bundle index. |

A public-domain statement about Davis's work should not erase third-party notices. The licensing reference records remaining attribution and branding questions, including the icon; this table is a map of provenance rather than a blanket conclusion about every asset.

## What was studied without copying code

The research document records TempleOS-Web, HolyC-wasm, HEMU, HolyC-fmt, and a TempleOS source mirror as references. These helped investigate behaviour and possible approaches. It states that their project code was not included in the mobile apps.

The actual shipped TempleOS files came from the ISO extraction. This distinction matters because visible source text is not enough to prove two copies match: original files can include binary sprite attachments affected by text conversions.

## The six edited files

Most original material remains as written. The project's moderation rules make limited changes to offensive wording and disclose those changes as project edits.

| File | Kind of change |
|---|---|
| `Adam/God/HSNotes.DD` | Selected derogatory or offensive passages replaced with visible redaction markers. |
| `Adam/God/Vocab.DD` | One vocabulary entry replaced by “delay,” preserving the entry count and index positions. |
| `Apps/Titanium/Titanium.HC` | An offensive identifier renamed consistently at its uses. |
| `Demo/AcctExample/PersonalNotes.DD` | Selected offensive wording redacted. |
| `Doc/Charter.DD` | A profane name masked so it remains recognizable as a name. |
| `Doc/Strategy.DD` | Selected offensive wording redacted. |

The exact edit manifest identifies original spans with hashes without reproducing the offensive words. Packaging checks those hashes before applying edits. The document viewer labels adapted material and explains that the edits are not Davis's wording.

Religious material, technical explanations, eccentric humour, and much personal commentary remain. Including the work does not mean endorsing every statement. The project's editorial policy is also not a store age rating.

## Why provenance is visible in the app

Readers should be able to tell an original document from an adapted one or a mobile-authored example. The bundle index supplies origin information; `DocProvenance` and the viewer use it to choose the appropriate notice.

The vocabulary substitution illustrates a subtle consequence: preserving the same entry indices preserves the selection algorithm, but substituting a word can change how often a displayed word appears if that word already exists elsewhere in the list. The vocabulary guide explicitly records that distinction.

<details>
<summary>Go deeper: exclusions and reproducible checks</summary>

The packaging rules exclude material with unresolved provenance or privacy concerns, including the original Cyrillic font source and a historical web-server log. Exact policies live in the packaging code and licensing reference.

Tests compare moderated files with original-plus-declared-edits when the optional ISO extraction is available. Ordinary app builds use the committed moderated bundle and do not fetch unmoderated originals at runtime.

The fdlibm notices remain attached to the ported code. Android uses the platform's `StrictMath`; Swift supplies corresponding mathematical routines from the separately attributed source.

</details>

**Continue:** [Documents and Assets](Documents-and-Assets) explains the byte-level preservation problem; [Contributing](Contributing) covers responsible changes to these materials.

**Sources:** [LICENSE](https://github.com/rickyaxel/TempleOS.app/blob/main/LICENSE), [licensing and provenance](https://github.com/rickyaxel/TempleOS.app/blob/main/docs/licensing-and-provenance.md), [upstream research](https://github.com/rickyaxel/TempleOS.app/blob/main/docs/upstream-research.md), [moderation policy](https://github.com/rickyaxel/TempleOS.app/blob/main/docs/content-moderation/CONTENT_MODERATION.md), [edit manifest](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/resource-packaging/moderation.json), [bundle builder](https://github.com/rickyaxel/TempleOS.app/blob/main/tools/resource-packaging/build_bundled_fs.py), [fdlibm notices](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_swift/TempleCore/Sources/TempleCore/HolyC/FdLibm.swift).
