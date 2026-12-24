# Space Invaders

Taito / ASCII, 1990 (PC-9801 collection: Original + Heisei Original & Parody).

![Title screen with translated menu](Title.png)

![Heisei edition menu in English](HeiseiMenu.png)

![Original Space Invaders gameplay](Gameplay.png)

![Boss-key screen with translated function bar](BossKey.png)

## What is translated

- Title menu pictures: `ORIGINAL VERSION` and `HEISEI COUNTERATTACK VERSION` (drawn to match the original lettering, with arrow positions adjusted).
- Heisei logo screen picture: `HEISEI VERSION`.
- Boss-key screen across all three games: top status line and all ten function-key labels (`SelLn` = select line, `PstLn` = paste line, `TagJmp` = tag jump).
- All startup and error messages of the loader, title program and three game executables.

The title logo, credits, configuration screen, scores, `ROUND`, `PAUSE`, `GAME OVER` and the boss-key code listing were already in English and are kept as in the original (including original spellings such as `CONFIGRATION` and `initilaize`).

## Good to know

- Controls: left/right arrows move, `Space` fires, `Esc` pauses/resumes, `Help` toggles the boss-key editor, `Stop` returns to the title screen.
- **Saving the high score:** The high score is only saved when `KEEP SCORE` is set to `ON` in `CONFIGRATION` (press `Return` to keep the setting; `Esc` discards it). Exit a live (unpaused) game with `Stop` to write the score — if the game is paused, press `Esc` to resume before pressing `Stop`. Set `KEEP SCORE ON` again after restarting to load the saved high score.
- The three games share one high score (`SCORE.DAT`), with no name entry.
- MS-DOS, its drivers and extra DOS tools remain in Japanese.

## Testing

Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, configuration, Heisei intro and menu, rounds 1–4 of all three games, pause, boss key, game over, startup/error messages (on test copies), and cold-restart high-score reload (`1510` points). All 20 messages were read back from the patched image.
- Checked on a PC-9821Cu10: played past `1500` points (`2090`) with `KEEP SCORE ON`, exited to title with `Stop`, cold-reset and confirmed `HI-SCORE` reloaded cleanly.
- Not tested: rounds beyond round 4 or joystick input.

## Apply the patch

1. Start with an untouched copy of `Space Invaders.hdi` from `Space Invaders [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Space Invaders (English).ips`](Space%20Invaders%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `2c2b8cefb09170784b187b37967d9c47e5b44ddbc37a8e289519b3e8571ef198` |
| English | `33783d24b9e00303900e83bd2e1583d691a1a385b51140ba312d170012b6dc74` |
| Patch | `da869ec6e0f9ea10832e31959256648845e2e11610d22096e8d1a73985a7c9c0` |
