# Sid Meier's Civilization

MicroProse Software, 1992 (PC-9801).

![City screen for Rome in English](City.png)

![Founding Rome in 3980 BC](Gameplay.png)

![Civilopedia Alphabet entry in English](Civilopedia.png)

![City Status advisor screen in English](Advisor.png)

![Title screen and main menu in English](Title.png)

## What is translated

- `CIV\CIV.EXE` (resident code and 22 overlays, zero size change): all menus, Customize World, Difficulty, Competition, Tribe and Leader selection, top menu bar (`Game`, `Orders`, `Advisors`, `World`, `Civilopedia`), all 254 city names, 67 advances, 24 improvements, 21 Wonders, 28 unit names, 14 leaders and tribes, governments, commodities, advisors (`F1`–`F10`), city production/buy/rename screens, combat/diplomacy/event messages, and quiz prompts.
- Engine-level English word-order and layout adjustments: swapped `Orders` terrain-change text to `Change to <terrain>`, swapped Advisor headers to `<Title> <Leader>`, and widened the 3-column Civilopedia index so long Wonder names fit cleanly without wrapping.
- All Civilopedia and game text banks (`BLURB0.TXT`, `BLURB1.TXT`, `BLURB2.TXT`, `BLURB4.TXT`, `ERROR.TXT`, `HELP.TXT`, `KING.TXT`, `PRODUCE.TXT`) with rebuilt index tables and unwrapped prose for native proportional word-wrapping.
- Opening story (`STORY.TXT`), HD installer (`FD2HD.EXE`), and setup/launch batch files. Original title, City Screen chrome, and Civilopedia header graphics were already English.

## Good to know

- Controls: mouse (`QMOUSE -z`) for menus, map, City Screen, and Civilopedia; keyboard shortcuts include `b` (Found City), `Space` (No Orders), `F1`–`F10` (Advisors/World), `Shift+S` (Save Game), and `GRPH+G/O/A/W/C` (top menus).
- The original engine disables `Save Game` on Turn 0 (`4000 BC`); advance at least one turn (`3980 BC`) before saving.
- Saves to `CIV\CIVIL*.SVE` and `CIV\CIVIL*.MAP` (shipped with no test saves).
- MS-DOS 6.20 and `VEM486.EXE` remain in Japanese.

## Testing

A full campaign was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening credits, title screen, main menu, Customize World, opening creation story, Difficulty/Competition/Tribe/Leader selection, map tutorial and Civilization Notes, top menus, founding Rome at 3980 BC, City Screen, Production Menu, Advisors (`F1`/`F4`/`F6`/`F9`), Science Advisor research popup, Civilopedia index and entries (`Alphabet`, `Grassland`), saving to `CIVIL0.SVE`/`CIVIL0.MAP`, and cold-restart reload.
- Checked on a PC-9821Cu10: started, played, saved, rebooted across a full reset, and reloaded the saved game. Sound was not confirmed on the Cu10 (volume was down).
- Not tested in live play: `EARTH` preset map, `View Hall of Fame`, combat and diplomacy meetings (`KING.TXT`), palace builder, Wonders movies, spaceship launch, copy-protection quiz, victory/retirement screens, or `FD2HD.EXE`.

## Apply the patch

1. Start with an untouched copy of `Sid Meier's Civilization.hdi` from `Sid Meier's Civilization [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Sid Meier's Civilization (English).ips`](Sid%20Meier%27s%20Civilization%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `ed49a7f58916effb12a98034bd1551d885eb6e4ad760503b17b6c7fb2d1102cb` |
| English | `72233369e23dc872295cc7180507a3bd206e7450df70be7b3d4990a28f54dd2f` |
| Patch | `22713e22c62e5c071732f8b00e847c99bd733838fddde74422a4a1c653176178` |
