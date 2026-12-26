# Might and Magic: World of Xeen (16-color)

New World Computing / StarCraft, 1995 (PC-9801 / PC-9821 16-color).

![Mayor Gunther dialogue in Vertigo in English](Dialogue.png)

![4-column Character Sheet in English](CharacterSheet.png)

![Norman's Ironworks weapons shop in English](Blacksmith.png)

![Vertigo Automap showing North compass direction](Automap.png)

![Might and Magic: World of Xeen 16-color title screen](Title.png)

## What is translated

- All `4,454` text entries (`6,091` unique locations), `11` Borland C++ suffix-merged DGROUP constants (`Sorcerer`, `katana `, `rod `, `Armor Class`, `open`, `Poor`, `Low`, and shared format tails), and `3` full-width punctuation format strings across `WOX01\XEEN.EXE`, `WOX01\XEEN.DAT`, `WOX01\DARK.CC`, `WOX01\XEEN.CC`, and `WOX01\INTRO.CC`.
- **Display upgrades in `WOX01\XEEN.DAT`:** Installed a 76-byte word-wrap hook for clean English dialogue paragraphs and adjusted the 4-column Character Sheet layout tables (icon positions, highlights, hitboxes, and tabs).
- **Startup free-space lockout fix (`WOX01\XEEN.EXE@0x6736`):** Changed 6 bytes to zero the startup free-space threshold (`666,000` / `390,000` bytes -> `0`). The original executable checked free space at launch without counting the existing `*.CUR` work files it overwrites, which could lock players out after filling save slots. In-game save free-space checks stay intact so overwriting an existing slot works while an out-of-space `Save As` cleanly warns `"Not enough space on hard disk to save."`.

## Good to know

- **Memory under MS-DOS:** Runs in standard 16-color PC-9801 mode with extended memory (`VEM486.EXE /U`). Under MS-DOS with 127 MB of extended memory, pressing `Esc` during the spoken opening can hang on a black screen or trigger a VEM486 protection fault (this also occurs on the Japanese original); use 13–63 MB in NP2kai.
- **Controls & intros:** Press `Esc` to skip the opening intro to the World of Xeen title screen; `O` opens `Other Options` to view either the Darkside or Clouds intro at any time. To quit from the Control Panel, press `Q` and click the raised thumb on `"Are you sure you want to quit?"`.
- **Patch format:** Uses **BPS** because the original hard-disk image is 20 MB, beyond IPS's 16 MB limit.
- MS-DOS and its drivers remain in Japanese.

## Testing

A full campaign across both sides of Xeen was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: Darkside and Clouds intro subtitles, `Other Options`, `World of Xeen` title and options menu, `Start Game Menu`, Slot 1 `Chrono`, Vertigo 3D exploration, `Game Info`, 4-column Character Sheet, Weapons Inventory, Quick Reference Chart, Spellbook, Quest Items, Vertigo Automap across all four compass directions (`North`, `East`, `South`, `West`), live `Slime` combat, Blacksmith, word-wrapped `Mayor Gunther` dialogue, Control Panel, saving combined `DARK01.SAV` + `XEEN01.SAV`, low-free-space startup (`573,440` bytes free) with slot-1 overwrite and `Save As` warning, clean Quit to MS-DOS, cold-reboot reload, and live FM music.
- Checked on a PC-9821Cu10: saved a new game in Vertigo, rebooted across a full reset, and `Load` brought back the exact same view; opening music matched NP2kai at the same tempo, `Q` + raised thumb exited cleanly, and the monitor picture was clean.
- Not tested in live play: cross-side pyramid travel into Darkside Castleview, late-game quests, or the combined World of Xeen ending.

## Apply the patch

1. Start with an untouched copy of `Might and Magic - World of Xeen (16-color version).hdi` from `Might and Magic - World of Xeen (16-color version) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Might and Magic - World of Xeen (16-color version) (English).bps`](Might%20and%20Magic%20-%20World%20of%20Xeen%20%2816-color%20version%29%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `ab682425e26c16f8f47270f0507ddde7f8d8c7b90a42ea4d1e393ed4d9852420` |
| English | `abcd4bc55c43830bead30f94c34b8442017d2609d5faaafb65b73a886acfd8bf` |
| Patch | `3ce1e5b667ed135d2767f1337d5128494f99f72766f42309c5df46afb0c7b951` |
