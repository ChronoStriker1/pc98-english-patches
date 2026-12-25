# Mahjong Goku Tenjiku

Chatnoir, 1994 (PC-9801).

![Rule settings menu in English](Rules.png)

![Training Journey overworld map in English](Map.png)

![Live mahjong table](Gameplay.png)

![Match preview and resume menu in English](Resume.png)

![Redrawn title screen](Title.png)

## What is translated

- Redrawn crimson calligraphy title screen (`MAHJONG GOKU TENJIKU`), all 17 menu/action buttons (`GRAPH.BIN`), promotion scroll certificates, notice/caution screens and manual-check screen.
- Custom proportional English renderer in `TENJIKU.EXE` / `KNJ.BIN` (preserving exact original file sizes) covering all 236 strings: character select, Beginner/Advanced popup, all 23 Rule Settings and hitboxes, Free Match opponents, Records Room, Training Journey map, match previews, Option menu, Points Held overlay, and `SETUP.COM`.

## Good to know

- Controls: mouse-driven interface for menus, tile selection, calls (`Pon`/`Chi`/`Kan`/`Riichi`/`Ron`/`Tsumo`) and options.
- Saves profile and suspended match progress to `TENJIKU\TEN1.SAV` (shipped with no test saves).
- MS-DOS and its drivers remain in Japanese.

## Testing

A full Training Journey or complete hanchan was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title screen, character select, Beginner/Advanced popup, Rule Settings, Free Match opponent select, Records Room, Training Journey map, match preview, live mahjong play (discards and melds), Option menu, Points Held, suspending to `TEN1.SAV`, and cold-restart match resume.
- Checked on a PC-9821Cu10: started, played a hand, suspended the match, rebooted across a full reset, and resumed with the same points. Sound was not confirmed on the Cu10 (volume was down); in NP2kai sound matches MS-DOS.
- Not tested in live play: full hanchan promotion certificates (verified directly from decoded assets), manual-lookup prompt, forfeit notice, `SETUP.COM`, later kingdoms, or ending credits.

## Apply the patch

1. Start with an untouched copy of `Mahjong Goku Tenjiku.hdi` from `Mahjong Goku Tenjiku [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Mahjong Goku Tenjiku (English).ips`](Mahjong%20Goku%20Tenjiku%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `cb60baa6728f35864b9579c94106b903d31ca5ae0135983aff8c60c8245c0d75` |
| English | `aa3ca7917b5fa828d66ec6b6041835d88b984c78ec8f49546fd26af59d9e216c` |
| Patch | `444c560ac0c326ad2f6cd27cfffef8dfd36590227ad430bc805830340995d7a4` |
