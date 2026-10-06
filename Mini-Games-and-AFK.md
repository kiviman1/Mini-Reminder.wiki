# Mini Games & AFK Adventures

**EN · English** | [TR · Türkçe](Mini-Games-and-AFK-TR)

[Home](Home) · [Class guides](Class-Guides) · [Settings](Settings-Reference) · [Help](Troubleshooting)

**Settings: Mini games**

There are three independent switches, all initially **on**: **Azeroth Air Mail**, **Azeroth Shooting Gallery** and **AFK adventures**. They also require the character reminder master to be enabled.

## Taxi-flight game selection

At the start of a supported taxi journey, the addon randomly selects **one enabled flight game**. With only one game enabled, it selects that game.

**Closing the chosen window dismisses both flight games for that journey.** It does not immediately open the other game. Configure the games before the next trip to change the available selection.

These are flight-master/taxi games, not windows that open whenever you use a ground mount. They close on landing, combat, death or other unsafe/unavailable travel state.

## Azeroth Air Mail

A click-controlled flight game with faction-themed mounts and gates.

Click **Take off**, then left-click the play area to flap and navigate. The window supports pause/resume and retry. Dragging the header moves the window and pauses an active game.

Deliveries contribute to the local best score.

## Azeroth Shooting Gallery

A **60-second** moving wooden-target trial. Click **Begin trial**, aim with the mouse and left-click targets.

It reports score, accuracy and hit streaks, supports pause/resume and retry, and stores a best score. Its scenery and targets are addon-owned artwork, not live enemy units.

Both games save their own window positions per character. Each game's best score is saved account-wide in the addon's local settings; this is not an online leaderboard.

## AFK adventures

While the game's **AFK flag** is active, a transparent pixel adventurer themed for one of the eight supported Classic races can camp, walk, fish, play music or perform fictional battles.

These animations are decorative. They do not move the real character, fish, fight, cast spells, collect rewards or prevent AFK.

The scene hides when AFK ends, or on combat, death and taxi travel. Unsupported/unreadable state is not assumed to mean AFK.

Use **Preview AFK scene** for a **20-second** preview and **Move** to position it. AFK adventures must be enabled for the preview. The position is character-specific.

## Sizing

Game and AFK windows retain their own sizes. They do not follow the shared reminder-size slider.

[Commands & Controls](Commands-and-Controls) · [Troubleshooting](Troubleshooting)

---

**1.19.4 source references:** `Settings.lua:33–39`; `TravelGames.lua:18–68`; `FlightGame.lua:20–25`; `FlightGame.lua:158–196`; `ShootingGameEngine.lua:1–17`; `ShootingGame.lua:26–32`; `AFKScene.lua:21–38`; `AFKScene.lua:129–154`; `README.txt:139–152`. See [scope and source policy](Credits-and-Sources).
