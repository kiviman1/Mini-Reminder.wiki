# Rogue

**EN · English** | [TR · Türkçe](Rogue-TR)

[Home](Home) · [Class guides](Class-Guides) · [Settings](Settings-Reference) · [Help](Troubleshooting)

Open **Rogue** in `/fsrsettings`.

## Poison preparation

| Setting | Behaviour |
|---|---|
| **Main-hand poison** | Checks supported poison preparation for the main-hand weapon. |
| **Off-hand poison** | Checks the off-hand separately when an applicable weapon is equipped. |
| **Poison stock** | Warns when no supported poison item remains in carried inventory after Poisons is learned. |

The hand checks and stock check are separate. An occupied but unrecognised temporary enhancement is not labelled as a confirmed poison, nor simply treated as an empty enchant slot.

The addon does not apply poisons or choose a poison loadout.

## Health and ammunition

**Low health** warns below **30% outside combat**.

**Low ammo** checks applicable ammunition, including the low-stock threshold of **100** and missing/mismatched preparation. It does not require every ranged weapon type to use ammunition.

Ordinary Rogue preparation switches start on.

## Combo points

**Combo points on target nameplate** is enabled by default. It shows **1–5** above the current hostile target's visible nameplate, including combat.

It is not attached to the fixed target portrait/unit frame. Zero points do not leave a permanent number.

[Combo Points](Combo-Points)

## Bleed tracking

**Garrote** and **Rupture** are listed in [Active DoTs](Active-DoTs).

Rupture estimates use public combo-point information captured around the cast when available. Missing or ambiguous cast information can reduce estimate accuracy. Proc-only poison damage is not presented as universal poison-DoT support by this Wiki.

[Commands & Controls](Commands-and-Controls) · [Troubleshooting](Troubleshooting)

---

**1.19.4 source references:** `ClassCatalog.lua:75–92`; `ReminderCore.lua:165–205`; `Settings.lua:117–119`; `ComboPointReminder.lua:130–168`; `DotCatalog.lua:66–67`; `DotTracker.lua:177–213`. See [scope and source policy](Credits-and-Sources).
