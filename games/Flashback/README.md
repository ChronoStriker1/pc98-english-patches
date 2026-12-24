# Flashback

Delphine Software / U.S. Gold / DATAPLUS, 1994.

![Hologram cutscene in English](Hologram.png)

![In-game dialogue in English](Dialogue.png)

![Titan jungle gameplay](Gameplay.png)

![Title screen](Title.png)

## What is translated

- All conversations and in-game messages.
- All animated cutscene subtitles: hologram, memories, job offers, diary and ending.
- The missing-data disk prompt.
- The setup program (`INSTALL.COM`), `README.TXT` and video driver messages.

The title screen, menus, options, password screen, item names and room signs were already in English. This is a fresh translation of the Japanese PC-98 script, so wording differs from the Western DOS release.

## Good to know

- Controls: arrow keys or numpad `4`/`6`/`8`/`2` move/climb/crouch, `Shift` operate/talk/pick up/run/fire, `Space` draw/holster gun, `Return` use item or advance text, `Tab`/`BS`/`Help` inventory or skip scene, `Esc` options/`ABORT GAME`.
- **Important — saving:** After using a `SAVE` station in a level, press `Esc`, choose `ABORT GAME`, and then choose **`QUIT`** on the title menu before resetting or powering off. The game only flushes `FLASH\DATA\DATA.PAQ` to disk when you choose `QUIT` (matching the Japanese original). Level passwords from the Japanese version also work under `PASSWORD`.
- Configured for 16-color graphics and FM music; run `INSTALL` from DOS to change settings.
- MS-DOS and its drivers remain in Japanese.

## Testing

A complete playthrough from start to finish was not done. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening, title, menus, all 7 level starts, combat, inventory, options, setup program, disk prompt, all 75 animated scenes and all 45 conversations (later scenes opened via memory edits), and cold-restart `CONTINUE` reload after saving at a level 3 `SAVE` station and exiting with `QUIT`. All 136 game texts, 34 setup texts and 9 driver messages were read back from the patched image.
- Checked on a PC-9821Cu10: picture verified on the real CRT monitor; saved at a level 7 `SAVE` station, exited via `ABORT GAME` -> `QUIT`, cold-reset and reloaded cleanly with `CONTINUE`.
- Not tested: a complete playthrough, 256-color modes, or video driver messages on non-standard graphics cards.

## Apply the patch

1. Start with an untouched copy of `Flashback.hdi` from `Flashback [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Flashback (English).ips`](Flashback%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `21ff0589b911f684ab67bbbdaafae13e0b9fb4aede0758c3aa80d75bfbd95aae` |
| English | `c3be13be137e3ab3bacccf702d9e66fc8bfa6480292ab05111886b1d58703167` |
| Patch | `93a787a7cfc0c188124f3d1c96e060ad14332013403fcf9d6cdb084f2c455d68` |
