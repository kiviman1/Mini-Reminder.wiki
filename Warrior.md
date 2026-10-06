# Warrior

**EN · English** | [TR · Türkçe](Warrior-TR)

[Home](Home) · [Class guides](Class-Guides) · [Settings](Settings-Reference) · [Help](Troubleshooting)

Open **Warrior** in `/fsrsettings`.

## Core reminders

**Battle Shout** tracks the buff, rage availability and remaining duration. **Low health** warns below **30% outside combat**.

**Ammunition** checks a suitable ranged setup for low stock below **100**, empty/missing ammunition and mismatched ammo. These are preparation checks, not a ranged rotation.

All three ordinary switches default on.

## Preferred stance and shield equipment

| Preference | Available choices | Default |
|---|---|---|
| Expected stance | Do not track; Battle Stance; Defensive Stance; Berserker Stance. | Do not track |
| Shield equipment | Do not track; Expect a shield. | Do not track |

These are explicit preparation expectations. Choosing Defensive Stance does not infer a tank role, equip a shield or change your action bars.

Use the expectation appropriate to your current playstyle. No stance/equipment action is automatic.

## Nameplate cues

**Charge on target nameplate** and **Intercept on target nameplate** are independent switches, both initially on.

A cue pulses on the current hostile target's visible nameplate only **outside combat**, when the supported ability is learned, usable, in range and off cooldown. It does not need a particular action-bar slot.

Being in spell range does not prove line of sight or a reachable path.

[Charge & Intercept](Charge-and-Intercept)

## Rend tracking

**Rend** is included in [Active DoTs](Active-DoTs). This separate bar can show active duration and an optional periodic-damage estimate.

`/fwr` is the Warrior alias for class controls. `/fsr charge` or `/fsr status` can provide diagnostic information for the nameplate cues.

[Commands & Controls](Commands-and-Controls) · [Troubleshooting](Troubleshooting)

---

**1.19.4 source references:** `Settings.lua:74–80`; `Settings.lua:139–144`; `ClassCatalog.lua:182–191`; `ChargeReminder.lua:137–175`; `WarriorReminder.lua:427–429`; `DotCatalog.lua:65–65`. See [scope and source policy](Credits-and-Sources).
