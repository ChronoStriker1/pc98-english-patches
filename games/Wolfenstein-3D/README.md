# Wolfenstein 3D

id Software / Imagineer, 1994 (PC-9801/PC-9821, all six episodes).

![Main Options menu redrawn in native Wolfenstein 3D font](Options.png)

![Episode selection screen for all six episodes](Episodes.png)

![Read This! quick command reference in English](ReadThis.png)

![Episode 1 Floor 1 3D gameplay](Gameplay.png)

![Title screen](Title.png)

## What is translated

- All 44 Japanese graphic chunks in `WOLF3D\98GRAPH.WL6` (recompressed with an updated optimal Huffman tree in `WOLF3D\98DICT.WL6` and offset table `WOLF3D\98HEAD.WL6`), rendered in the game's original bitmap fonts (`FONT1`/`FONT2`) while preserving all original illustrations, borders, portraits, episode thumbnails and palettes:
  - Main Options menu and in-game menu swaps (`New Game`, `Sound`, `Control`, `Load Game`, `Save Game`, `Change View`, `Read This!`, `View Scores`/`End Game`, `Back to Demo`/`Back to Game`, `Quit`).
  - All six episode titles and four difficulty levels.
  - Sound, Control, Mouse Sensitivity, Customize Controls and Change View Size screens.
  - All 10 pages of `Read This!` (PC-98 controls, story, weapons and tips).
  - Confirmation and joystick calibration dialogs, intermission (`LEVEL CLEAR!!`), Death Cam, Victory (`YOU WIN!!`) and all 12 episode ending pages.
- All 28 Japanese Phar Lap DOS-extender stub error messages in `WOLF3D\WOLF98.EXE`.

The title screen, credits, chrome menu banners, high-score table, save/load slot labels, Sound hardware names and in-game HUD were already in English.

## Good to know

- Controls: cursor keys (or keypad `2`, `4`, `6`, `8`) move and turn; `SHIFT` runs; `GRPH` + Left/Right strafes; `CTRL` fires; `SPACE` opens doors and secret walls; `1`–`4` switch weapons; `F1` Help, `F2`/`F8` Save, `F3`/`F9` Load, `F4` Sound, `F5` View Size, `F6` Controls, `F7` End Game, `F10` Quit.
- Episode 3 uses ASCII `Die, Fuhrer, Die!` matching the original DOS menu text and bitmap font.
- No test saves remain on the patched disk (`WOLF3D\SAVEGAM0.WL6`–`9.WL6`).
- MS-DOS and its startup messages remain in Japanese.

## Testing

No episode was played through to an ending during testing. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: boot, title, Main Options, all 10 pages of `Read This!`, High Scores, Change View, Sound, Control, Mouse Sensitivity, Customize Controls, Episode and Difficulty menus, Episode 1 Floor 1 gameplay (doors, combat, score 100), in-game menus and dialogs, and saving `"Chrono"` to Slot 1 (`SAVEGAM0.WL6`) with exact cold-restart reload into Floor 1. All 44 redrawn graphics were visually inspected and all 28 EXE stub strings were read back from disk.
- Checked on a PC-9821Cu10: title, credits, 3D demo, starting a new game, walking, opening doors, simultaneous keys (300 rapid key holds without fault), shooting, saving, reloading after a full reset, and clean `Quit`.
- Not tested: joystick hardware, playing through all six episodes to the ending screens, or triggering the Phar Lap start-up errors on screen (checked by disk readback only).

## Apply the patch

1. Start with an untouched copy of `Wolfenstein 3D.hdi` from `Wolfenstein 3D [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Wolfenstein 3D (English).ips`](Wolfenstein%203D%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `08e11ae091ca07bba225077ab2aeb3d0174853d050a32ecdd4c1c11824c3a489` |
| English | `5226c50ebad6a0610b9c4f66a224b54048886b9838d64aa1cf9b5471644ac62a` |
| Patch | `b3051c2335f19fc56ef4535d4bbd13cc2b7c9ae898db2c3fdc744ac0bb2260ac` |
