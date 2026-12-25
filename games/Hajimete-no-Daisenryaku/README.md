# Hajimete no Daisenryaku

SystemSoft / ASCII LOGiN Disk & Book Series, 1988 (PC-9801).

![Tactical combat screen in English](Battle.png)

![Hex map gameplay and status bar in English](Gameplay.png)

![Unit data table in English](UnitData.png)

![Map and saved game selection screen in English](Maps.png)

![Redrawn title screen](Title.png)

## What is translated

- Redrawn title screen (`My First DAISENRYAKU`) and ending credits.
- Main menu, map list and comments, player/side settings, and save/load menus.
- Tactical map HUD, unit production, unit data tables, terrain tables, attack-rate tables, roster, battle screens, city capture prompts and game results.
- Unpacked `HMAIN.EXE` with widened tables and display hooks so full English names and tables fit cleanly.

## Good to know

- Controls: mouse or keyboard (`Return`/arrows) to navigate menus and command units on the hex map.
- Saves games onto disk under the game directory (shipped with no test saves).
- MS-DOS and its drivers remain in Japanese.

## Testing

A full map campaign was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title screen, main menu, map list, settings, unit production, unit/terrain/attack-rate tables, roster, combat, city capture, results/credits, saving, and cold-restart save reload.
- Checked on a PC-9821Cu10: started, saved, rebooted across a full reset, and confirmed the saved game appeared in the list and loaded cleanly. Sound was not confirmed on the Cu10 (volume was down); in NP2kai sound matches MS-DOS.
- Not tested: all maps to victory, multi-player hotseat, or rare disk error prompts.

## Apply the patch

1. Start with an untouched copy of `LOGiN Disk & Book Series - Hajimete no Daisenryaku.hdi` from `LOGiN Disk & Book Series - Hajimete no Daisenryaku [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`LOGiN Disk & Book Series - Hajimete no Daisenryaku (English).ips`](LOGiN%20Disk%20%26%20Book%20Series%20-%20Hajimete%20no%20Daisenryaku%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `2307f29b6458d6dd25def04076a5e534e5d21570606f685b9209c045b81a258c` |
| English | `734ee3e356718547e08385cfd6bb474ca192ff54c7bd62b9b5995f6bdf9523b4` |
| Patch | `bf13020ecb8c1701ec11a8f402589ad0dfa76a206b82e4c34f3a18d368286de8` |
