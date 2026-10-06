# Credits & Documentation Sources

**EN · English** | [TR · Türkçe](Credits-and-Sources-TR)

[Home](Home) · [Class guides](Class-Guides) · [Settings](Settings-Reference) · [Help](Troubleshooting)

## Version and evidence policy

This Wiki describes the supplied archive:

```text
ForeverMiniReminder-1.19.4-Forever-1.60.1.zip
```

**Documentation review date: 6 October 2026.**

The package declares **1.19.4**, **Interface 16001**, and the target **Forever 1.60.1** client. The review date is not an inferred release date.

The TOC was used to establish loaded modules and dependencies. Settings, preferences and Lua implementations were used for controls, defaults, data scope and behaviour. The packaged README and changelog provided release explanations. When a general description could imply more than the implementation provides, the Wiki uses the narrower supported scope.

This was **static source/documentation review**, not an in-game test. It does not certify performance, compatibility with every addon, or absence of bugs. No fake gameplay screenshots were added.

## Reading source references

Each content page ends with references in this format:

```text
Settings.lua:15–148
```

The filename is relative to the archive's **`ForeverShamanReminder/`** folder; numbers are one-based lines in that supplied file. They are locators for this version, not links to an assumed public GitHub repository.

The delivery package's separate `maintainer` folder includes source hashes, page-to-source mappings, a comparison report and validation results. Those maintenance files do not have to be published as Wiki pages.

## Attribution found in the release

| Component | Packaged attribution |
|---|---|
| Shooting-gallery scenery / HUD glyphs and combo digits | Kenney artwork; the package includes a CC0 notice and provenance information. |
| Typography | PT Sans / ParaType; the addon package contains the corresponding SIL Open Font License notice. |
| Agony relative tick weights | Credited to Does It Die v0.6.1; MIT notice in `DotCatalog.lua`. |
| Map-coordinate data | MIT attribution in `MapGuideTransitions.lua`. |
| Map and game icons/artwork | Client-provided artwork where the implementation uses it. |

This Wiki package does not redistribute addon assets or font files. These component notices are not a determination of a single overall project license; consult the project's own licensing materials for that.

## Keeping the Wiki accurate

For each release, confirm TOC/version, actual settings and defaults, class catalogue, command registrations, storage scope, new modules and known limitations. Update the changelog only from release evidence.

Add screenshots from the relevant real client/version and update source line references after code changes. Keep proposed features separate from available features.

[Compatibility & Limitations](Compatibility-and-Limitations) · [Feature Requests](Feature-Requests)

---

**1.19.4 source references:** `ForeverShamanReminder.toc:1–73`; `README.txt:162–174`; `DotCatalog.lua:1–16`; `MapGuideTransitions.lua:1–28`. See [scope and source policy](Credits-and-Sources).
