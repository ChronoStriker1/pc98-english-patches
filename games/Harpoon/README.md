# Harpoon

Imagineer / Three-Sixty Pacific, 1992 (PC-9801 / PC-9821, GIUK Battle Set v1.32).

![Tactical map and surface group panel in English](Tactical.png)

![GIUK scenario selection and briefing in English](Scenario.png)

![Platform encyclopedia entry for the Oslo frigate in English](Encyclopedia.png)

![Platform Display selector in English](Platform.png)

![Title screen](Title.png)

## What is translated

- `HARPOON.EXE`: All 570 UI, status, combat, sensor, weapon, air operations, formation, weather, staff report, and file-dialog strings (with expanded `DGROUP` and widened depth/altitude/speed tables) plus fixed-stride mount, runway, damage, and sea-state tables.
- `HARPOON.RSC` & `GIUKEGA.RES`: All 28 Japanese-bearing LZHUF dialog templates rebuilt and widened in English, plus the full pull-down menu bar (`PC`, `Game`, `Orders`, `Settings`, `Reports`, `Other`, 36 items).
- `GIUK.RES`: All 115 platform encyclopedia entries, all 54 Battle Set and scenario titles/briefings (Scenarios 1.0–13.0), and all 8 victory/result summaries, plus `HARPOON.COM` and `HARP.EXE`.
- Original US EGA artwork (title screen, map controls, unit silhouettes, CIC staff, and combat scenes) is already in English and kept intact.

## Good to know

- **Controls:** Mouse and keyboard shortcuts (`F1`–`F10`, `CTL+...`, `GRP+...` shown beside menu entries). Click `-` / `+` beside the time scale box to adjust time compression (`1 sec` to `30 min`).
- **Sound:** The game plays no sound up through starting the first scenario (matching the Japanese original).
- **Saving & loading:** `Game -> Save Game` (`S` to name up to 8 characters -> `RETURN` -> `[Save]`). Load from `Select Scenario` (`L`) or `Game -> Load Game`. Quit via `Game -> Exit -> [ YES ]`.

## Testing

Victory/defeat screens, intercept/bearing-only attack dialogs, user scenarios, and disk-error dialogs were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, Battle Set / Options / Scenario selection, tactical maps, all 6 menus, group report, platform display, encyclopedia, aircraft launch, Scenario 1.0 Dawn Patrol played through missile combat to draw, save (`chrono.HP1`), cold-reboot reload, clean exit to DOS, and audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): start, scenario entry, save with remote control, full reset, and reload of the saved game.

## Apply the patch

1. Start with an untouched copy of `Harpoon.hdi` from `Harpoon [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Harpoon (English).ips`](Harpoon%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `bd2a6d6b46a4b54bf21c1d8164300815fa9014ea8b03dbef34195f210d681eaa` |
| English v2 | `f25ebde5a65ba3fd09ced34b4a3596f04985671045c2dc82d455428289a87a10` |
| Patch | `269d08a9e33075889dca589d7f02938fd47650d8f211e270399488d5115bce38` |
