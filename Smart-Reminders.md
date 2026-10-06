# Smart Reminders

**EN · English** | [TR · Türkçe](Smart-Reminders-TR)

[Home](Home) · [Class guides](Class-Guides) · [Settings](Settings-Reference) · [Help](Troubleshooting)

## Two kinds of display

**Preparation warnings** draw attention to a missing effect, supply or expected state. **Active trackers** show useful ongoing information such as a Seal timer, shield charges or placed totems.

A visible card does not always mean something is wrong. Likewise, disabling preparation warnings does not make the independent map and bag utilities disappear.

## What determines a reminder?

Checks use the character's learned spells, enabled families and explicit preferences. The addon does not infer a talent role and choose a build for you.

Equivalent effects are recognised for selected buff families. For example, documented Intellect, Fortitude and Spirit alternatives can satisfy those checks; an arbitrary stat increase is not treated as interchangeable with every class buff.

Unreadable game data is not deliberately interpreted as proof that an effect is missing.

## Fixed resource thresholds

| Check | Trigger |
|---|---|
| Player health | Below 30%, normally outside combat. |
| Player mana | Below 30%; supported displays also work in combat. |
| Pet health | Below 40%; Hunter's dedicated pet-health display includes combat. |
| Ammunition | Below 100, or missing / empty / incompatible ammunition as applicable. |

These are implementation thresholds, **not user-adjustable percentage sliders** in 1.19.4. Pet and resource coverage varies by class.

Eating or drinking suppresses applicable player resource warnings outside combat. It does not suppress every feature.

## Hiding while travelling, resting or dead

**General** contains three independent switches, enabled by default:

- **Hide while mounted**
- **Hide in cities / resting areas**
- **Hide while dead / ghost**

“Resting” uses the client's resting state, including inns; it is not merely a check of the zone name. The shared hide rules also apply to Active DoTs and combo points. Taxi travel has additional suppression.

Other utilities have their own visibility rules and settings.

## Combat is module-specific

Most inventory, equipment, consumable and preferred-state preparation checks run outside combat. Supported active-aura displays, mana warnings, DoTs and combo points can run in combat. Totems have a special rule: placed timers can remain outside combat, while missing-totem warnings run in combat.

Charge / Intercept / Feral Charge cues are **outside-combat** features.

## Preview versus live tracking

Right-click the minimap button or use `/fsr test` for a short preview. Preview can show consumable samples even with empty bags. This does not change the live bag-only rule.

Supply reminders such as “create food” or “out of Soul Shards” deliberately appear when something is absent. Do not confuse them with profession-consumable reminders, which require an owned usable item.

[Class Guides](Class-Guides) · [Consumables](Professions-and-Consumables) · [Troubleshooting](Troubleshooting)

---

**1.19.4 source references:** `Context.lua:5–24`; `README.txt:52–67`; `ReminderCore.lua:226–307`; `ReminderCore.lua:359–404`; `ProfessionConsumables.lua:108–160`. See [scope and source policy](Credits-and-Sources).
