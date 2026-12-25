# Mahjong Plus

dB-SOFT, 1990 (PC-9801).

![Mahjong table with redrawn round sign and English HUD](Gameplay.png)

![Haneman yaku breakdown and score box in English](Yaku.png)

![Rule settings menu in English](Rules.png)

![Hanchan final results table in English](Results.png)

![Title screen with redrawn MAHJONG PLUS logo](Title.png)

## What is translated

- Title menus, name, member, rule and game settings screens, and record tables.
- All yaku names and the yaku panel, score windows, riichi, draw and abortive-draw messages.
- Key bar, wind letters, tile counter and error messages.
- Drawn Japanese lettering: the `MAHJONG` title logo, round signs (`East 1`–`South 4`) and dealer wind markers.
- Default player name and all ten computer opponent names (`JANG.RES`).

`JANG.EXE` is unpacked from EXEPACK so longer strings move to new space with widened/wrapping windows and yaku panel; no yaku, rule or menu text is abbreviated to fit.

## Good to know

- Choose `Begin Game` to start with default settings, or `Resume Game` to load saved settings and an in-progress game.
- Keys `A`–`N` discard the tile under that letter; `F1`–`F5` are Riichi, Pon, Kan, Chi, and Tsumo/Ron.
- Pressing `ESC` quits to MS-DOS and saves settings/records (`JANG\JANG.ENV` and `JANG\JANG.RES`). **Note:** pressing `ESC` while still inside the `Change Name` list discards the new name (close the list first, then quit — matching the original).
- Save-file name fields hold up to 10 characters, so computer opponents appear as initial + surname (e.g., `I.Sakurada`; `Y.Konosawa` is a best-guess reading).
- The rule `先付け` stays as `Sakizuke`; MS-DOS and its drivers remain in Japanese.

## Testing

Testing was done in the NP2kai emulator and on a PC-9821Cu10. Sound was not checked (the game is silent during normal play aside from a brief speaker beep).

- Checked in NP2kai: title, all menus and settings screens, name entry, changing members, hands with riichi and calls, score windows, draws, short yaku lists, a full hanchan played to completion, record table, and cold-restart reload verifying the saved name, records and game state persisted. Long/yakuman yaku lists, abortive draws and the highlighted `F5` key were verified via memory/throwaway patches.
- Checked on a PC-9821Cu10: direct boot without MS-DOS, changing the player name and a setting, playing a full hand to a draw with computer riichi and score changes, saving via `ESC`, restarting, and reloading the next hand via `Resume Game` with matching tiles, scores and name, plus clean exit via `ESC` and mouse `Quit`.
- Not tested: player calls/wins or a full hanchan on physical hardware, the nine-terminals void-hand prompt, the chombo screen, settings-file/EMS errors, or speaker beeps.

## Apply the patch

1. Start with an untouched copy of `Mahjong Plus.hdi` from `Mahjong Plus [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Mahjong Plus (English).ips`](Mahjong%20Plus%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `492753168b9089482239130e7d30fc3d1800d6b6e4f77612904ea1f311d363cd` |
| English | `94e3bb8326595873f315bd69979fc98aaee19306e7eb5dc1c05064039359c9de` |
| Patch | `0e64eb47c2c7d45bb2240d05a0aa70a3c00879e1451147a863372323cdae5c6a` |
