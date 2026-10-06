# Frequently Asked Questions

**EN · English** | [TR · Türkçe](FAQ-TR)

[Home](Home) · [Class guides](Class-Guides) · [Settings](Settings-Reference) · [Help](Troubleshooting)

## Why is a buff card visible when the buff is already active?

Some modules show useful **active duration/charges**, not only missing effects. Shields, Seal and placed totems are examples. Preview/Move mode can also show samples.

## Why do my reminders disappear in a city or on a mount?

General's mounted, resting-area and dead/ghost hide switches all start on. The resting check includes inns. Taxi travel has additional suppression. Check those settings before assuming a class module is broken.

## Is there a WoW Native theme?

Not in **1.19.4**. Large and Compact are layouts, not Modern/WoW Native themes.

## Does Water Shield work?

The shipped Shaman preference family includes **Any learned shield, Lightning Shield, Water Shield and Off**. The effect must be learned/supported by the client. Changing the preference reloads the UI outside combat.

## Why is a consumable missing even though I own one?

It may be in the bank, unusable at your level, unsuitable for the weapon, blocked by an existing temporary enchant/equivalent effect, or suppressed by combat/travel/resting state. Camping checks also require recognised campfire context.

## Why does a consumable show in Preview with empty bags?

Preview deliberately uses samples. Normal tracking remains bag-only. Missing class-supply warnings such as runes/shards are a different feature.

## Can I click a DoT card to select the enemy?

No. The cards are passive in this release.

## Does “May finish” guarantee the target will die?

No. It compares estimated remaining periodic damage with current health. Healing, dispels, resists and other modifiers can invalidate it.

## Why does DoT damage show a dash after a reload?

Cast-estimate history is not preserved. Apply a supported DoT to establish a fresh estimate. Native active-aura timers are independent.

## Why are there no combo points above my target portrait?

The number attaches to the **target's visible nameplate**, not the fixed target portrait. It needs Rogue or Cat Form Druid, an eligible target and relevant combo points.

## Why is Charge missing in combat?

Charge, Intercept and Feral Charge cues are designed for **outside combat**. Combo points are a separate feature that can run in combat.

## Is the temperature an official game value?

No. Weather/time use public client data; temperatures come from the addon's climate model. Unsupported input can show a dash.

## Why is the water panel not showing depth?

Depth, altitude, vertical speed and elapsed dive time are not implemented. The panel focuses on water state, temperature and remaining breath when available.

## Why did closing a flight game stop both games?

Closing dismisses flight games for the current taxi journey. A new journey can choose one of the enabled games again.

## Does the AFK animation move my character or keep me logged in?

No. It is decorative artwork driven by the game's AFK flag, not gameplay or anti-AFK automation.

## Are settings per character?

Class/consumable switches and expectations are per character. General appearance and utility switches are shared. See the [storage table](Settings-Reference).

## Does Report bug send an email?

No. Generate the report, copy it and send it yourself. Drafts disappear on reload.

## Does it work on another WoW edition?

This package targets **Forever 1.60.1 / Interface 16001**. Other editions are not promised.

[Troubleshooting](Troubleshooting) · [Reporting Bugs](Reporting-Bugs)

---

**1.19.4 source references:** `README.txt:12–57`; `README.txt:59–97`; `README.txt:99–160`; `Settings.lua:335–349`; `WaterState.lua:1–20`. See [scope and source policy](Credits-and-Sources).
