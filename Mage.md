# Mage

**EN · English** | [TR · Türkçe](Mage-TR)

[Home](Home) · [Class guides](Class-Guides) · [Settings](Settings-Reference) · [Help](Troubleshooting)

Open **Mage** in `/fsrsettings`.

| Setting | Behaviour | Fresh default |
|---|---|---|
| Conjured food | Reminds when no supported conjured food remains, after the relevant spell is learned. | On |
| Conjured water | Reminds when no supported conjured water remains. | On |
| Mana Gem | Reminds when no supported mana gem remains. | On |
| Arcane Intellect | Checks the supported Intellect family and recognised alternatives. | On |
| Armor buff | Accepts supported Frost, Ice or Mage Armor. | On |
| Low mana | Below 30%, including combat. | On |
| Low health | Below 30%, outside combat. | On |
| Teleport reagents | Missing Rune of Teleportation after a supported Teleport spell is learned. | Off |
| Portal reagents | Missing Rune of Portals after a supported Portal spell is learned. | Off |

## Supplies are not the same as consumable-buff suggestions

The food, water, gem and reagent checks deliberately warn about **missing inventory**. The separate [Consumables](Professions-and-Consumables) module instead offers preparation using items already in your bags.

Recognised food/drink states suppress applicable resource reminders outside combat. No item is conjured or consumed automatically.

## Buff alternatives

Intellect checks accept the catalogue's equivalent Intellect scroll/camping effects. The addon does not treat every food or elixir stat gain as a substitute for Intellect. Armor is a separate buff family.

## DoT tracking

The supplied [Active DoTs](Active-DoTs) catalogue contains the periodic portions of **Fireball**, **Pyroblast** and **Frostfire Bolt**, subject to learned spells and visible aura data.

The remaining-damage estimate concerns periodic damage, not the initial direct hit.

## Settings shortcut

Use **`/fsrsettings`** to open settings. `/fmr` is registered both by the settings module and by the Mage command module; avoid relying on it as an unambiguous settings shortcut.

[Commands & Controls](Commands-and-Controls) · [Troubleshooting](Troubleshooting)

---

**1.19.4 source references:** `Settings.lua:66–73`; `ClassCatalog.lua:35–46`; `ClassCatalog.lua:154–167`; `DotCatalog.lua:77–79`; `MageReminder.lua:340–342`; `Settings.lua:836–838`. See [scope and source policy](Credits-and-Sources).
