# Hunter

**EN · English** | [TR · Türkçe](Hunter-TR)

[Home](Home) · [Class guides](Class-Guides) · [Settings](Settings-Reference) · [Help](Troubleshooting)

Open **Hunter** in `/fsrsettings`.

| Setting | Behaviour | Fresh default |
|---|---|---|
| Ammunition | Below 100, empty/missing ammunition or a mismatch for the equipped ranged weapon. | On |
| Call / revive pet | Warns outside combat if the expected pet is absent or dead. | On |
| Aspect | Warns outside combat when no supported Aspect is active. | On |
| Low health | Player health below 30%, outside combat. | On |
| Low mana | Player mana below 30%, including combat. | On |
| Pet health | Pet health below 40%, including combat. | On |
| Pet happiness / Feed Pet | Warns for an unhappy pet when the relevant ability is learned. | Off |

## Intentionally playing without a pet

**Pet preference** starts at **I use a pet**. Select **I play without a pet** to disable the pet, pet-health and happiness checks together.

The related controls become dimmed. That is intentional and does not mean the addon has lost the pet data.

The happiness check responds to the client's **unhappy** state, not merely any value below maximum happiness. It does not automatically feed the pet.

## Resource suppression

Eating and drinking suppress applicable player resource warnings outside combat. Pet resources have their own checks.

## Ammunition on bag buttons

The separate **Bag Bar → Hunter ammunition counters** option shows the ammunition count in each quiver/ammo pouch. Counts below 100 turn red.

This is independent of both the Hunter low-ammo reminder and the free-slot counter switch.

[Bag Bar](Bag-Bar)

## DoT tracking

The [Active DoTs](Active-DoTs) catalogue contains **Serpent Sting** and a conditional **Lacerate** family. Lacerate requires the supported spell to be actually learned; it is not assumed to be available to every Hunter.

Traps are not included as universal DoT tracking in this release.

`/fhr` is the Hunter alias for class controls.

[Commands & Controls](Commands-and-Controls) · [Troubleshooting](Troubleshooting)

---

**1.19.4 source references:** `Settings.lua:87–94`; `Settings.lua:131–132`; `ClassCatalog.lua:193–196`; `Preferences.lua:72–76`; `ReminderCore.lua:303–307`; `BagSpace.lua:114–123`; `DotCatalog.lua:75–76`. See [scope and source policy](Credits-and-Sources).
