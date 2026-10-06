# Compatibility & Limitations

**EN · English** | [TR · Türkçe](Compatibility-and-Limitations-TR)

[Home](Home) · [Class guides](Class-Guides) · [Settings](Settings-Reference) · [Help](Troubleshooting)

## Release target

This documentation is pinned to the supplied **Forever Mini Reminder 1.19.4** package for **Forever 1.60.1 / Interface 16001**. It does not establish compatibility with Retail, Classic Era, Hardcore or another WoW edition.

The dependency **Blizzard_AuraContainer** is supplied by the target client. Preserve the installation folder **`ForeverShamanReminder`**.

The bundled DoT catalogue identifies source data from **1.60.1.70205**. That is catalogue provenance, not a claim that the user's current client build was independently tested.

## What this release does not provide

| Not provided / not promised | Actual scope |
|---|---|
| Modern / WoW Native theme switching | Large / Compact layouts and the packaged custom appearance. |
| Multi-step onboarding wizard | One-time welcome panel for fresh account data. |
| Universal Tank / Healer / DPS role choice | Explicit class-specific expectation selectors. |
| Configurable health/mana/ammo thresholds | Fixed implemented thresholds and family on/off switches. |
| Built-in minimap hide setting | Button movement, settings, preview and language controls. |
| Specific personal-Blessing selector | A supported Blessing-family check. |
| Click a DoT card to target or cast | Passive enemy cards. |
| Every periodic effect on every class | The bundled learned-spell catalogue; no Paladin family. |
| Guaranteed DoT kill prediction | Cast-based remaining-damage estimates. |
| Fully persistent offscreen aura tracking | Available target/nameplate observations. |
| Official game temperatures | Addon-modelled air/water values. |
| Depth, altitude, vertical speed or elapsed dive timer | Water state and remaining breath when available. |
| Automatic report sending | Copyable email text. |
| Rotation, autobuff, autocast or automatic item use | Information and preparation reminders. |

## Restricted data and combat

Some information becomes unavailable or restricted during combat. The addon uses supported native bindings for relevant active-aura/resource displays and avoids treating unreadable data as a confirmed missing effect.

Preparation checks and Charge cues are not universal in-combat features. Some protected position/layout updates are delayed until combat ends.

This documentation is not a guarantee that the addon is free from Lua/taint errors. Release notes describe intended fixes; reproducing problems still requires the target client.

## Other addons and maps

Map art, instance browsing and waypoint functions are included without requiring an external map-art or waypoint addon. Marker and map coverage is limited to supported data and available client artwork; it is not proof that every route or custom floor is complete.

Bag replacements and nameplate overhauls can change which native UI elements are available. Interoperability with a particular third-party addon has not been tested in this documentation review.

## Validation scope

The Wiki was checked against the supplied TOC, Lua implementation, README and changelog. It was **not tested in a running WoW client**. No screenshots or performance measurements were fabricated.

[Source Policy](Credits-and-Sources) · [Troubleshooting](Troubleshooting) · [Reporting Bugs](Reporting-Bugs)

---

**1.19.4 source references:** `ForeverShamanReminder.toc:1–9`; `README.txt:4–10`; `README.txt:52–57`; `README.txt:79–97`; `README.txt:127–160`; `Settings.lua:15–148`; `DotCatalog.lua:1–12`; `DotTargeting.lua:1–10`. See [scope and source policy](Credits-and-Sources).
