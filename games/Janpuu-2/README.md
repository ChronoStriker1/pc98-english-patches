# Janpuu 2

Softec (PC-9801).

![Ron win yaku breakdown with redrawn table medallions in English](Gameplay.png)

![Rule settings window in English](Rules.png)

![Player records table in English](Records.png)

![Main menu over redrawn title screen](Menu.png)

![Title screen with redrawn brush lettering](Title.png)

## What is translated

- Title lettering, main menu, player registration, opponent list, rule settings, yaku settings, preferences and quit message.
- Records table, per-player detail page, score history, score trends and yaku trends windows.
- In-game menu, all call and result messages, score panels and final results.
- All 50 yaku names, limit names from Mangan to Septuple Yakuman, and fu/han/point lines.
- Wind markers (`E`, `S`, `W`, `N`), round name, tile counter, and the two side medallions (`Jan` and `Puu`).
- Hard disk installer (`INSTHD.BAT`, `INSTHD2.BAT`), sound driver message and file error messages.

Mahjong tiles keep their original faces, and opponent names were already in Roman letters (preserving original spellings such as `Yokomaya`).

Longer strings move into new space inside `P.EXE` with widened boxes, columns and click areas so nothing is truncated. Large brush-style graphic messages and results are redrawn letter-by-letter in a serif font matching the original colors, with a narrow font for compact tables and a smaller size when a hand has more than five yaku. Redrawn lettering uses Liberation Serif Bold, Open Sans Condensed and Yuji Mai under the SIL Open Font License.

## Other changes

- The original hard-disk image stops at the MS-DOS prompt and required its own boot floppy. This patch adds autostart (`CONFIG.SYS` loads the game's mouse and FM sound drivers, `AUTOEXEC.BAT` starts the game directly, and `FM_TONE.SND` is copied to the root directory).
- Name entry defaults to the alphabet page (hiragana and katakana pages remain available; up to 14 half-width or 7 full-width characters).
- An unused blank entry at the end of the original yaku settings list is no longer drawn.

## Good to know

- Played with the mouse: click the title to open the main menu, register a player in `Player Registration` (right-click to exit), click tiles to discard, and right-click for the action menu (`Tsumo`, `Riichi`, `Ron`, `Kan`, `Pon`, `Chi`, `Nine Terminals`, `Scores`, `Preferences`, `Display Mode`, `Quit`).
- **Saving a new player:** finish a full game, or press `OK` in `Rule Settings`, so `JANPU2\JP2.DAT` is written — simply registering a player and immediately choosing `Quit` updates only the player count in `JP2.ENV`, leaving the original uninitialized slot name on restart (original game behavior). Note that `OK` in `Rule Settings` clears all player records, matching the original.
- Writes `JANPU2\JP2.DAT` (players and records) and `JANPU2\JP2.ENV` (settings), shipped clean as on the original image.
- MS-DOS and its memory driver remain in Japanese.

## Testing

Tested in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: player registration (`Chrono`), rule and preference edits, one complete 8-hand hanchan played without memory edits, cold-restart reload verifying every byte of settings and records, plus player calls/wins (`Pon`, `Chi`, `Kan`, `Riichi`, `Ron`, `Tsumo`, Chombo, Noten Riichi, Nine Terminals, Yakuman, Double Yakuman) via arranged walls. Furiten, Four Kans, Four Winds, Nagashi Mangan, and the full yaku/limit lists were verified via memory edits; installer and quit messages were verified on test copies; file error messages were checked by disk readback only.
- Checked on a PC-9821Cu10: direct boot without MS-DOS, title, menu, player registration, rule settings, preferences, opponent selection, one full 8-hand game played to completion, pixel-identical records table and preference persistence after `Quit` and full restart, and FM title music (62-second microphone recording matched NP2kai clearly).
- Not tested on physical hardware: player calls/wins during the Cu10 game, or voices/tile sound effects in isolation.

## Apply the patch

1. Start with an untouched copy of `Janpuu 2.hdi` from `Janpuu 2 [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Janpuu 2 (English).ips`](Janpuu%202%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `b4601c599dd60e493467967ce50a6438e8693a5b65ef00ce464f61fb434771ba` |
| English | `b99bedad272c744f20270cdafb2843ce5747dc646328dba189a727368a35d87e` |
| Patch | `41cf99275989cf59a19bbbda8ddf1b92c3dff57701f1a406760f8b48f2c4ede8` |
