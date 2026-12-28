# Ranma 1/2: Ougi Jaanken

Rumic Soft / Shogakukan Production / Toho, 1995 (PC-9801 / PC-9821).

![Live Jaanken puzzle match in English](Gameplay.png)

![Story mode pre-match dialogue in English](Dialogue.png)

![Opening story cutscene with localized comic SFX and English dialogue](Cutscene.png)

![Main menu with localized Banquet Notice letter and manga SFX](Menu.png)

![Localized title screen](Title.png)

## What is translated

- All Story Mode and ending dialogue: all 33 `640×200` bitmap dialogue sheets, Story Mode opening dialogue, opening lore scroll, and 4 ending staff roll sheets redrawn cleanly in English, with all 18 XOR-encoded scripts updated with exact display column widths and widened victory-quote width caps in `MAIN.EXE`.
- All 78 graphic assets: localized title screen over exact periodic hand wallpaper, Banquet Notice flyers/letters, comic SFX (*Wah!*, *Nngh*, *Hiyah!*, *Wham*, *Crack*), stage signs, all 5 character ending illustrations, menus, Option/Versus screens, Handicap, Versus Records, Score Table, round/result callouts, and special technique shouts.
- Runtime messages in `INIT.EXE`, `MAIN.EXE`, and `NA.COM`.

## Good to know

- **Controls:**
  - Menus & dialogue: Arrow keys to navigate, `Space` to confirm/advance, `ESC` to go back or return to the Title Screen and exit cleanly to `A:\RANMA>`.
  - Story Mode (1P): `Left`/`Right` to move, `Down` to fast-drop, `Space` to rotate, `ESC` to pause (`Q` to fold).
  - Versus Mode (`1P V.S 2P`): 1P uses `D`/`G` (move), `C` (fast-drop), `Z` (confirm/rotate); 2P uses `Left`/`Right`/`Down` and `/`.
- **Sound:** Uses `NA.COM` for PC-9801-86 FM audio (the game has no digital voices).
- **Records:** High scores and Versus Records persist in `A:\RANMA\SCORE.DAT`.

## Testing

Full Story Mode playthroughs and endings were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title screen, Main Menu, Option Mode, V.S Menu/Option/Handicap, Story Mode opening cutscene, character select, pre-match dialogue, live `1P V.S 2P` match through win/Bonus Board saving `SCORE.DAT`, cold-reboot persistence in Versus Records, clean exit unloading `NA.COM` to `A:\RANMA>`, and FM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): opening music matching NP2kai, full two-player match to completion, full reset, and persisted win confirmed in Versus Records.

## Apply the patch

1. Start with an untouched copy of `Ranma 1-2 Ougi Jaanken.hdi` from `Ranma 1-2 Ougi Jaanken [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Ranma 1-2 Ougi Jaanken (English).ips`](Ranma%201-2%20Ougi%20Jaanken%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `5400652e20346613e67fcafb467231f9fcdb49f83dbec612ddd416421e4966cc` |
| English | `0b539df27217adaea69089cf33e31a4fc19df4feeb11c07ff71395dec4cf5a42` |
| Patch | `3b4582cd1785fc4a0e5e23725db0be7873f4600aab5fe9b9264f51c1c64c178c` |
