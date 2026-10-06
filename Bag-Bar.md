# Bag Bar

**EN · English** | [TR · Türkçe](Bag-Bar-TR)

[Home](Home) · [Class guides](Class-Guides) · [Settings](Settings-Reference) · [Help](Troubleshooting)

**Settings: Bag Bar**

Bag Bar adds counters to the game's existing bag buttons. It does **not** replace your inventory with a new bag-management window.

## Free / total slots

**Bag space counters** is enabled by default and shared across characters.

For example, **`3/16` means three free slots out of sixteen**, not three occupied slots. A full bag is highlighted in red. Unavailable values can appear as `?` rather than being treated as empty or full.

Empty/absent bag slots do not deliberately receive a useful capacity counter.

The addon temporarily suppresses overlapping native counter text while its free-slot overlay is active, and restores that text when the overlay is disabled.

## Hunter ammunition overlay

**Hunter ammunition counters** is another account-wide switch, initially on. For Hunter characters it shows ammunition inside each supported quiver or ammo pouch.

Ammo below **100** is red; ordinary readable counts use the normal highlight colour. It is a count of ammunition, not the bag's free-slot count.

This switch is independent of the free-slot overlay. Disabling free slots does **not** automatically disable the ammo numbers.

## Commands

```text
/fsrbags on
/fsrbags off
/fsrbags status
```

These commands control/report the free-slot counter path. Use the **Hunter ammunition counters** setting to disable the separate ammunition overlay.

The bag module is independent of the character reminder master.

## Compatibility

The implementation attaches to the supported native backpack/bag buttons. If another addon hides or replaces those buttons, do not assume it supplies an equivalent place for the overlays.

Existing labels can update during combat; discovery/creation of new labels is deferred until outside combat.

[Hunter](Hunter) · [Commands & Controls](Commands-and-Controls) · [Troubleshooting](Troubleshooting)

---

**1.19.4 source references:** `BagSpace.lua:20–95`; `BagSpace.lua:108–163`; `Settings.lua:28–32`. See [scope and source policy](Credits-and-Sources).
