# SimEarth: The Living Planet

Maxis / Imagineer, 1991 (PC-9801 / PC-9821).

![Geosphere Model panel and live planet simulation in English](Gameplay.png)

![New Planet scenario and difficulty selection dialog in English](NewPlanet.png)

![Atmosphere Model panel with redrawn English bitmap labels](Atmosphere.png)

![Welcome and Help window with fixed English word wrapping](Help.png)

![SimEarth splash screen over localized desktop](Title.png)

## What is translated

- All `492` banked resource items across `SHARED`, `HCEGAIA`, `NEC8IA`, `MONOIA`, and `INSTALL.EXE` plus `171` active unbanked DGROUP strings in `SIMEARTH.EXE` (unpacked from Maxis's double-packed LZSS+ROR1 and Microsoft EXEPACK layers): menus, New Planet / Scenario dialogs, Help & Glossary, TimeScale, Geologic Reports, Gaia Window, Air Sample and History graphs, and save/load prompts.
- Redrawn bitmap labels across 16-color, 8-color, monochrome, and shared resource sets (`Geosphere`, `Atmosphere`, `Biosphere`, and `Civilization` Model panels, toolbars, and graph toggles), cleanly fitted inside dynamic highlight boxes and clear of overlay arrows.
- Engine fix in `SIMEARTH.EXE` (`0x62F1`) restoring clean ASCII word-wrapping in Help and Glossary windows without duplicated letters or broken mid-word splits.

## Good to know

- **Mouse driver:** Uses NEC's `MOUSE.SYS` (already configured on the image). `QMOUSE` is not compatible with this game (mouse clicks are ignored).
- MS-DOS remains in Japanese.

## Testing

All scenarios were not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title splash, Welcome/Help window, all 7 dropdown menus, New Planet / Scenario selection, live planet simulation, all 4 Model panels (Geosphere, Atmosphere, Biosphere, Civ. Model), Air Sample graph, History window, Geologic Report, Gaia Window, `File -> Save As`, quitting cleanly to DOS, and cold-reboot `File -> Load Planet` reload.
- Checked on a PC-9821Cu10: started with NEC `MOUSE.SYS`, created and saved a random planet, rebooted across a full reset, reloaded the planet cleanly, and exited via `File -> Quit`; opening sound matched NP2kai.
- Not tested in live play: all preset scenarios through Exodus, or in-game sound effects separately.

## Apply the patch

1. Start with an untouched copy of `SimEarth.hdi` from `SimEarth [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`SimEarth (English).ips`](SimEarth%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `cde4c1cb8f7004aad9d8b1d9dba482a382b2e30274daba08c9bcba4029a63479` |
| English | `2e34cf583d38d5dbc6d9913dbfbc2a56199b55f9a436b3de58231dab19a34128` |
| Patch | `3f52d3a24d27f0b65ef9fcad36611619c57d3685af117d1f6da7af64ed2f3903` |
