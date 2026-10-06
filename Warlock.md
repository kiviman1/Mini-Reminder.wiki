# Warlock

**EN · English** | [TR · Türkçe](Warlock-TR)

[Home](Home) · [Class guides](Class-Guides) · [Settings](Settings-Reference) · [Help](Troubleshooting)

Open **Warlock** in `/fsrsettings`.

| Setting | Behaviour | Fresh default |
|---|---|---|
| Demon Skin / Armor | Missing supported armor-family effect after it is learned. | On |
| Healthstone | Warns when no supported Healthstone is carried. | On |
| Soul Shards | Warns when no Soul Shard remains in carried inventory. | On |
| Demon | Warns when the expected learned demon preparation is missing. | On |
| Low demon health | Pet-health preparation below 40%, outside combat in the shared core path. | On |
| Soul Link | Checks learned Soul Link on the player/pet. | On |
| Low health | Player health below 30%, outside combat. | On |
| Low mana | Below 30%, including supported combat display. | On |

## Intentionally playing without a demon

**Demon preference** starts at **I use a demon**. Select **I play without a demon** to suppress demon, demon-health and Soul Link checks together.

Soul Link is only considered when learned. The addon does not infer petless talents, choose a demon or summon anything automatically.

## Inventory rules

The Healthstone and Soul Shard checks are missing-supply warnings. Bank holdings are not treated as carried supplies.

The shard reminder means **out of shards**; there is no user-set minimum-shard-stock slider in the supplied settings.

Recognised eating/drinking states suppress applicable player resource warnings outside combat.

## DoT tracking

The [Active DoTs](Active-DoTs) catalogue includes **Corruption, Immolate, Bane of Agony, Siphon Life and Wrack**.

All families are subject to learned spells. The estimate covers remaining periodic damage, not direct impact damage, and does not account reliably for every resist, dispel, heal, talent or other modifier.

Native active icons/timers and cast-based damage estimates are separate. Reloading can clear the estimate history without meaning the aura timer is broken.

[Settings Reference](Settings-Reference) · [Troubleshooting](Troubleshooting)

---

**1.19.4 source references:** `ClassCatalog.lua:114–140`; `Settings.lua:133–134`; `Preferences.lua:72–76`; `ReminderCore.lua:141–151`; `ReminderCore.lua:359–403`; `DotCatalog.lua:56–60`. See [scope and source policy](Credits-and-Sources).
