# Mobile Suit Gundam 0083: Stardust Operation

Family Soft, 1995 (PC-9801 / PC-9821).

![Live tactical combat with battle log and pilot quotes in English](Combat.png)

![Kou Uraki unit action menu on Stage 1 tactical map in English](Gameplay.png)

![Unit Stats screen with unabbreviated weapons in English](UnitStats.png)

![In-game Quick Manual 15-skill reference table in English](Skills.png)

![Federation Stage 1 state restored after cold reboot](Reloaded.png)

![Localized title screen in English](Title.png)

## What is translated

- **All `1,960` audited strings across `GAME.EXE`, all `43` `TALK/*.TP` scenario scripts, `MACH.BIN`, `PILOT.BIN`, and `WEAPON.BIN`:** Complete Federation and Zeon campaign briefings, cutscenes, stage titles, objectives, battle banter, endings, unit/pilot/weapon/skill tables, pre-combat comparison cards, battle logs, save/load slots, system settings, and the full interactive in-game Quick Manual (`TALK042.TP`, including Types of Skills, 15-skill table, Battle Calculations, and Manual Notes).
- **Engine enhancements (`GAME.EXE`):** Added x86 far-pointer helpers for full unabbreviated weapon names (`120mm Machine Gun`, `Mega Particle Gun`, `Missile Launcher`) and full 8-character skill names (`Sure Hit`, `Suppress`, `Defend`), widened even-width window borders, and proper `%,` / `%%` escaping for the engine's comma pause control code.
- **Localized graphics (`CG100.PAC[1]`):** Title screen overlay localized cleanly (`MOBILE SUIT GUNDAM 0083` + copyright line) using original palette indices.

## Good to know

- **Controls:** Arrow keys or numpad `8/2/4/6` to move cursor/highlight; `Enter`, `Space`, or left-click to confirm; `Esc`, `HOME/CLR`, or right-click to cancel or toggle between unit menu and free map cursor.
- **Saving & loading:** Press `Esc` for free-map mode, move onto an empty tile, and press `Enter` for the **Main Menu** -> **Save** (`32` slots). On subsequent boots, the title menu automatically defaults to **Continue** when save data exists.
- **Exiting:** Open **Main Menu** -> **Settings** -> **Quit game** -> **Return to DOS**.
- **Sound:** Uses `PMD.COM` for `PC-9801-86` FM/OPNA audio; Roland GS MIDI (`MMD`) remains available.

## Testing

Federation Stage 2 beyond its first menu, Zeon Scenario beyond its first menu, campaign endings, and Roland GS MIDI were not played through on real hardware. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: localized title screen, Federation opening and Stage 1 (`Gundam Arrives`), Unit Action Menu, Unit Stats, Attack Weapons, Field Skills (`Defend`), Unit List, Objectives, Quick Manual (TOC, Types of Skills, 15-skill table, Battle Calculations), live Heat Hawk combat, save in slot 1, Return to DOS, cold-reboot reload restoring exact Stage 1 state, 10 random-input runs without a fault, and exact `PC-9801-86` FM/OPNA opening audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): full Federation opening, Stage 1 won (Heat Hawk, 120mm Machine Gun, enemy attacks), post-stage story, Stage 2 (`Gundam Stolen`) start, save in slot 1, Return to DOS twice, reload after a full reset with matching positions and HP, Zeon Scenario opening up to the first map, and matching FM battle music.

## Apply the patch

1. Start with an untouched copy of `Mobile Suit Gundam 0083 - Stardust Operation.hdi` from `Mobile Suit Gundam 0083 - Stardust Operation [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Mobile Suit Gundam 0083 - Stardust Operation (English).ips`](Mobile%20Suit%20Gundam%200083%20-%20Stardust%20Operation%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `9417ecdef5351189e40dbad1f6ce50222fedd3f8ebc5e98bccde215ac8e56586` |
| English | `562cfb9e78f09f9c44ca9235aa747fad23591ceb52611f93dfa303e40ba15324` |
| Patch | `5044561d7a2cdee77ad084171a80a448236c8861b4c23402ae538f4801c55a6e` |
