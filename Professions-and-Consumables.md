# Professions & Consumables

**EN · English** | [TR · Türkçe](Professions-and-Consumables-TR)

[Home](Home) · [Class guides](Class-Guides) · [Settings](Settings-Reference) · [Help](Troubleshooting)

**Settings: Consumables**

These are **bag-aware preparation reminders**. During ordinary tracking, a usable supported item must be in your carried bags and its matching/equal-or-better effect must be missing.

Banks are excluded. The addon does not buy, craft, equip or use an item automatically.

## Weapon enhancements

| Setting | Notes |
|---|---|
| Sharpening Stones | Highest usable owned rank for a compatible weapon. |
| Weightstones | Highest usable owned rank for a compatible weapon. |
| Wizard Oils | Supported usable weapon oils. |
| Mana Oils | Supported usable weapon oils. |

Main-hand and off-hand weapon suitability are checked where applicable. **Any occupied temporary-enchant slot suppresses competing enhancements**, including a poison or Shaman imbue. A permanent enchant is not itself an occupied temporary slot.

Unknown item/enchant state is not treated as proof of a free slot.

## Elixirs, flasks and food

**Elixirs** selects usable owned candidates for missing buff families. **Flasks** accepts any recognised active flask as sufficient. **Well Fed foods** accepts a recognised Well Fed effect.

When several suitable choices remain, the reminder can show an options count. Hover to inspect the choices.

The addon does **not** decide which food/flask stat is best for a guessed class role. Highest rank means the highest usable owned rank **within the supported family**, not a universal ranking across all consumables.

## Camping effects

Camping preparation also requires the appropriate recognised campfire state and readable buff information.

| Setting | Family / recognised class-buff equivalent |
|---|---|
| Mana Regen | Mana Well / Blessing of Wisdom |
| Strength | Sharpening Wheel / Strength of Earth |
| Intellect | Incense Candle / Arcane Intellect |
| Attack Power | Lodestone / Blessing of Might |
| Critical Strike | Camp Chair / Moonkin Aura |
| Spirit | Faction Banner / Divine Spirit |
| Stamina | First Aid Kit / Fortitude |
| All Stats | Fish Bowl / Enchanted Lute; matching Kings / Mark counterparts |

The equivalents listed are catalogue rules, not a claim that unrelated buffs with any shared stat are interchangeable. Owning a camping item alone is not enough to force a reminder away from a valid campfire context.

## Defaults and character scope

The four weapon-enhancement switches, elixirs, flasks, food and the eight camping groups start **on**. These switches are **character-specific**, even though they share a Consumables settings page.

Preparation is suppressed in combat, on taxi travel and by applicable General hide rules.

## Why does Preview show something I do not own?

Move mode and the eight-second reminder test use samples, including consumables with empty bags. Lock the displays and allow the preview to end to return to live bag-only checks.

Class missing-supply warnings—such as out of poison, runes or shards—are separate and intentionally do not require the missing item to be present.

[Smart Reminders](Smart-Reminders) · [Settings Reference](Settings-Reference) · [Troubleshooting](Troubleshooting)

---

**1.19.4 source references:** `Settings.lua:95–115`; `ProfessionConsumables.lua:94–160`; `WeaponConsumables.lua:69–121`; `WeaponConsumables.lua:197–237`; `Preferences.lua:72–96`. See [scope and source policy](Credits-and-Sources).
