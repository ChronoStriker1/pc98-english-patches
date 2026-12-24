# Epic

Digital Image Design / Ocean / Imagineer.

![Mission orders in English](Gameplay.png)

![Opening caption in English](Intro.png)

![Title screen](Title.png)

## What is translated

- All story pages, mission orders, battle reports and endings.
- All 23 captions drawn into the five intro scenes and five animated mission briefings, redrawn in the original colors.
- Login screen, password screen, score-table prompt and startup/error messages.

The credits, cockpit and in-flight messages were already in English.

## Good to know

- Starts directly from the hard disk without the original boot floppy, and fixes the startup CPU check that stopped the game in emulators.
- The intro runs about 3.5 minutes before the login screen. Progress uses mission passwords (first mission password: `AURIGA`); high scores (5,000+) save automatically to disk.
- Steer with mouse or arrow keys, `Space` or right-click fires, `Return` cycles weapons, `M` photon weapon, `P` pause, `F1`/`F2`/`F3`/`F5` views.
- MS-DOS and its drivers remain in Japanese.

## Testing

This game has not been played from start to finish. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: intro, credits, login, story pages, briefings, launch, mission 1 combat, all nine mission passwords, high-score save and cold-restart reload; all story pages, battle reports and both endings verified via test copies.
- Checked on a PC-9821Cu10: saved, cold-reset and reloaded cleanly.
- Missions were not flown to completion by hand.

## Apply the patch

1. Start with an untouched copy of `Epic.hdi` from `Epic [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Epic (English).bps`](Epic%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `2e7cd90d5e10996ff94102d7064da5eaeab530fadc8b2b66e2363f1448aed6e4` |
| English v1 | `f42ae153b249d1291790511a0ca8d83c247a6766871c190cac64394983e4b4c1` |
| Patch | `9ec32532a8be2acd29819d74f22aa89b3b7d6cc8b225fd367c86c970c6f35c72` |
