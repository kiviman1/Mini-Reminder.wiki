# Priest

**EN · English** | [TR · Türkçe](Priest-TR)

[Home](Home) · [Class guides](Class-Guides) · [Settings](Settings-Reference) · [Help](Troubleshooting)

Open **Priest** in `/fsrsettings`.

| Setting | Behaviour | Fresh default |
|---|---|---|
| Fortitude | Power Word: Fortitude / Prayer-family coverage and recognised equivalents. | On |
| Inner Fire | Active/missing effect, native duration and charge display where available. | On |
| Divine Spirit | Learned Spirit-family preparation and recognised equivalents. | On |
| Low health | Below 30%, outside combat. | On |
| Low mana | Below 30%, including combat. | On |
| Shadow Protection | Optional preparation after the relevant spell is learned. | Off |
| Shadowform preference | Do not track, or Expect active. | Do not track |

## Inner Fire charges

Inner Fire is an active tracker as well as a preparation reminder. Compact retains its **numeric charge counter**. The final charge is emphasised.

An active timer/card is not evidence that the buff is missing. During combat, native positive-aura rendering is kept separate from missing-state inference.

## Buff alternatives

The catalogue accepts specified Fortitude and Spirit equivalents, including corresponding scroll/camping families. It does not replace these checks with arbitrary food, elixir or unrelated stat gains.

Checks for spells you have not learned are suppressed.

## DoT tracking

[Active DoTs](Active-DoTs) includes **Shadow Word: Pain**, **Devouring Plague** and the periodic portion of **Holy Fire**.

Availability follows learned spells; listing a family is not a promise that every Priest can use it. The catalogue does **not** include Vampiric Touch in this package.

Damage estimates exclude the initial direct hit and are not guaranteed kill predictions.

[Appearance & Themes](Appearance-and-Themes) · [Troubleshooting](Troubleshooting)

---

**1.19.4 source references:** `ClassCatalog.lua:35–73`; `Preferences.lua:5–15`; `ReminderCore.lua:359–403`; `README.txt:59–64`; `DotCatalog.lua:1–9`; `DotCatalog.lua:61–63`. See [scope and source policy](Credits-and-Sources).
