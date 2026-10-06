# Commands & Controls

**EN · English** | [TR · Türkçe](Commands-and-Controls-TR)

[Home](Home) · [Class guides](Class-Guides) · [Settings](Settings-Reference) · [Help](Troubleshooting)

## Main commands

| Command | Purpose |
|---|---|
| `/fsrsettings` | Open or close the addon's own settings window. |
| `/fsr unlock` | Enter Move mode outside combat; enables the reminder master. |
| `/fsr lock` | Lock reminder positions and end the normal preview. |
| `/fsr test` | Show an **8-second** reminder preview outside combat; enables the reminder master. |
| `/fsr reset` | Reset the positions handled by your class/reminder modules. This is not a factory reset of every saved setting. |
| `/fsr on` | Enable the character's reminder master. |
| `/fsr off` | Disable the character's reminder master. |
| `/fsr status` | Print available class/module status information. |
| `/fsrbags on` / `/fsrbags off` | Enable / disable free-slot counters. |
| `/fsrbags status` | Print bag-counter status and discovered button count. |
| `/fsrlang en` / `/fsrlang tr` | Select English / Turkish interface text. |

`/fwr`, `/fhr` and `/fpr` provide the Warrior, Hunter and Paladin command aliases on their respective classes.

**Use `/fsrsettings` for settings on every class.** The source registers `/fmr` both for settings and as a Mage command alias; it is therefore not documented here as an unambiguous cross-class shortcut.

For Warrior / Druid nameplate-cue troubleshooting, `/fsr charge` exposes extra diagnostic output where the Charge module is loaded.

## Minimap controls

| Action | Result |
|---|---|
| Left-click | Open / close settings. |
| Shift + left-click | Toggle reminder Move / Lock. |
| Right-click | Preview reminders. |
| Shift + right-click | Open the language menu. |
| Drag with the left mouse button | Reposition the minimap button around the minimap. |

There is no built-in “hide minimap button” option in the supplied settings. The previous Wiki's claim about that control was not applicable to 1.19.4.

## What the master switch affects

The character master also gates dependent features such as Active DoTs, combo points, Environment widgets and travel/AFK displays. It is **not** a universal switch for all addon utilities: map-guide settings and bag counters have independent paths.

To hide only one feature, use its page rather than `/fsr off`. Hunter ammunition overlays have a separate switch from free-slot counters.

## Placement and preview

Move, test and reset may enable the reminder master, so use them deliberately. Do not use `/fsr reset` as a synonym for deleting all settings.

Environment previews and Move/Lock controls are under **Environment**. The **Mini games** page offers a separate **20-second AFK preview**.

[Settings Reference](Settings-Reference) · [Bag Bar](Bag-Bar) · [Troubleshooting](Troubleshooting)

---

**1.19.4 source references:** `ForeverShamanReminder.lua:488–537`; `ReminderCore.lua:419–453`; `Controls.lua:187–209`; `Settings.lua:836–838`; `MageReminder.lua:340–342`; `BagSpace.lua:143–155`; `Locale.lua:244–247`. See [scope and source policy](Credits-and-Sources).
