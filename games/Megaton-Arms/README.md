# Megaton Arms: Koutetsu no Butoukai

SystemSoft / Tainyan, 1994 (PC-9821).

![3D robot and pilot profile in English](Profile.png)

![256-color 3D mecha battle](Fight.png)

![Post-match result with two-line move name in English](Result.png)

![Centered stage title in English](Stage.png)

![Title screen with redrawn 3D English logo](Title.png)

## What is translated

- Opening song lyrics and credits.
- Menus, settings and key setup.
- Robot and pilot profiles, world map names and all 20 centered stage titles.
- Winning move names and match result messages (two long move names wrap cleanly onto two lines via a small program patch so they do not overlap the H.P. gauge).
- All ten endings, the ten shorter challenge endings and the staff roll.
- Start-up, sound driver and error messages of the game's programs.
- Five redrawn picture files: title logo, copyright notice, two building texture signs and the `Kana` key in key setup (title/copyright lettering drawn with the Liberation fonts under SIL Open Font License 1.1).

Three ending texts gain one extra page and one crowded opening credit page splits into two so nothing is truncated.

## Good to know

- Requires a PC-9821 (256-color graphics) and expanded memory.
- Controls: menus use arrows, `Space` (confirm / skip opening) and `Esc` (back); Player 1 uses numeric keypad `8`/`2`/`4`/`6` to move, `Z` punch, `X` kick, `Shift` jump, `C` shield; Player 2 uses arrows, `.` punch, `/` kick, `,` jump, `_` shield (configurable via `CONFIG`). `EXIT TO DOS` quits cleanly.
- Saves speed, difficulty, screen mode, key bindings and the last replay per opponent (shipped with original defaults and empty replays).
- MS-DOS and its drivers remain in Japanese.

## Testing

No fight was won by normal play during testing. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: copyright notice, title, full opening, all menus, key setup, all eight selectable robot profiles, world map, 1P and 2P fights, results, replay, exit to MS-DOS, and cold-restart reload confirming speed 4, `HARD`, custom Player 1 keys and a recorded replay persisted cleanly. 19 of 20 stage titles, long move names, alternate results, `OUT OF BOUNDS!`, all endings and the staff roll were verified via memory edits; all 500 texts were read back from the finished disk.
- Checked on a PC-9821Cu10: direct boot without MS-DOS, opening, main menu, robot profile, world map, three fights against King Solomon to completion, result and `CONTINUE` screens, replay, `CONFIG`, `EXIT TO DOS`, speed 4 / `HARD` persistence across a full reset, saved replay playing back after restart, and opening music (microphone recording matched NP2kai clearly at the same tempo; ~17–20 fps at `SPEED 3`).
- Not tested: winning a fight by normal play, endings or two-player fights on physical hardware, voices/fight sound effects in isolation, or building signs/rare driver errors in-game (checked in image files / disk readback only).

## Apply the patch

This hard-disk image is over 16 MB, so the patch is in **BPS** format.

1. Start with an untouched copy of `Megaton Arms - Koutetsu no Butoukai.hdi` from `Megaton Arms - Koutetsu no Butoukai [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Megaton Arms - Koutetsu no Butoukai (English).bps`](Megaton%20Arms%20-%20Koutetsu%20no%20Butoukai%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `618ad1fa0aea3b7ec67fd0281174445bf52d8df4e2f221c8e465846427a7a6fe` |
| English | `78a4725df6a8218670fcad490c789fc1428dd67240fa67dc809e8dbcc0b32ec6` |
| Patch (BPS) | `5e97ec46ce99ba18dc9b569e55131b13f124805ce39ff08ca5a186caf288d57d` |
