# Janpuu

Softec (PC-9801).

![Ron win yaku breakdown in English](Gameplay.png)

![Mahjong table with redrawn wind marker](Table.png)

![Settings menu over redrawn title screen](Settings.png)

![Final hanchan standings in English](Results.png)

![Title screen with redrawn brush lettering](Title.png)

## What is translated

- Title lettering, main menu, opponent list, settings, records and quit message.
- In-game menu, all call and result messages, score panels and final results.
- All 43 yaku names, limit names from Mangan to Septuple Yakuman, and fu/han/point lines.
- Wind markers beside the table (`E`, `S`, `W`, `N`), round name and tile counter.
- Hard disk installer (`INSTHD.BAT`, `INSTHD2.BAT`), sound driver messages and file error messages.

Mahjong tiles keep their original faces, and opponent names were already in Roman letters.

Longer strings move into new space inside `J.EXE` with widened boxes and columns so nothing is truncated. Large brush-style graphic messages and results are redrawn letter-by-letter in a serif font matching the original colors (hands with more than five yaku use a smaller size so every line fits). Redrawn lettering uses Liberation Serif Bold and Yuji Mai under the SIL Open Font License.

## Other changes

The original hard-disk image stops at the MS-DOS prompt and required its own boot floppy. This patch adds autostart so the image boots directly into the game:

- `CONFIG.SYS` loads the game's mouse driver and FM sound driver (`OPNDRV.SYS`).
- `AUTOEXEC.BAT` starts the game directly (disabling the conflicting pre-loaded mouse driver).
- Copies `FM_TONE.SND` to the root directory where the sound driver expects it.

## Good to know

- Played with the mouse: click a tile to discard; right-click to open the action menu (`Tsumo`, `Riichi`, `Ron`, `Kan`, `Pon`, `Chi`, `Scores`, `Settings`, `Display Mode`, `Quit`); right-click a blinking tile to call it or left-click to pass; right-click closes Settings.
- Writes records to `SOFJAN\J.DAT` and settings to `SOFJAN\J.ENV` (shipped with the original empty records and defaults; player name is `You`).
- MS-DOS and its memory driver remain in Japanese.

## Testing

Tested in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: one complete 10-hand hanchan played without memory edits (including ron/tsumo wins, draws, and opponent calls), plus saving three changed settings and hanchan records via `Quit` and reloading them after a cold restart. Player calls/wins, Furiten, Chombo, all yaku and limit names, and abortive-draw messages were verified via memory edits; installer and quit messages were verified on test copies; file error messages were verified by disk readback only.
- Checked on a PC-9821Cu10: direct boot without MS-DOS, title, menu, settings, opponent selection, dice, dealing, discards against three opponents, in-game menu and `Quit`, changing two settings and verifying both persisted across a full restart, and FM title music (70-second microphone recording matched NP2kai clearly).
- Not tested on physical hardware: playing a full hanchan to completion (records file save tested in NP2kai only) or voices/tile sound effects in isolation.

## Apply the patch

1. Start with an untouched copy of `Janpuu.hdi` from `Janpuu [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Janpuu (English).ips`](Janpuu%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `a0add68211e2625a39707973d54165bdf5c1f86376ad9ca59e5feecc5abffb38` |
| English | `17fde82d5893861f712230bc9e51d8407e3ae00f47fe2b4f45f6100ec7937ba6` |
| Patch | `a033750e1444f3f08787343a25c5f428f0ce3c25c864410e6db9af9842345c2d` |
