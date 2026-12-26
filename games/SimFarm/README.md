# SimFarm

Maxis / Imagineer, 1993 (PC-9801 / PC-9821).

![Live SimFarm gameplay and Map window with English top menu bar](Gameplay.png)

![Cropland crop-selection popup with unabbreviated English crop names](Cropland.png)

![Weather panel redrawn cleanly in English over seamless diamond-plate texture](Weather.png)

![Farm Expert HyperCard guide in English](FarmExpert.png)

![SimFarm title screen](Title.png)

## What is translated

- **Executable (`SIMFARM\SIMFARM.EXE`):** All `108` in-executable Japanese strings (top menu bar, pull-down menus, map overlays, weather and season indicators, livestock names, fair/bankruptcy/tutorial dialogs, spray/cropland popups, and status/error messages). Widened the `Disaster` menu-bar hitbox (`32px -> 64px`), relocated the four spray chemical names (`Fungicide`, `Herbicide`, `Pesticide`, `Fertilizer`) to full unabbreviated English, and widened the `Cropland` popup (`224px -> 240px`) so long crop names fit cleanly.
- **Crop Data (`SIMFARM\CROPS\*.CRP`, all 24 crops):** All `48` fixed-grid crop descriptions and all `24` half-width katakana crop names used in `Market Value` and `Cropland` lists.
- **Resource Archive (`SIMFARM\MEGADATA.IDX` and `SIMFARM\MEGADATA.EEA`):** All `284` fixed-grid text records (`events.dat`, `itemtext.dat`, `qmessage.dat`), all `43` Farm Expert HyperCard scripts (`card1.hc..card48.hc`, preserving all binary hotspot/sound/link opcodes), and all `21` bitmap UI graphics (17 planar `.bmp` panels including `weather`, 2 row-interleaved `.int` screens, LZSS-recompressed `editeasy.lzs` `Plant`/`Spray` buttons, and `buttons.til` `BUY`/`SELL`/`LOAD`/`SAVE`/`CLOSE` tiles).
- **Installer (`MAOIX\MAOIX.EXE` and `MAOIX\MAOIX.IV`):** All `69` installer strings and title string.

## Good to know

- **Menus & popups:** Top menu bar items (`File`, `Options`, `Speed`, `Windows`, `Disaster`) and the Edit toolbar's `Plant`, `Spray`, and `?` popups stay open while holding the left mouse button. On the annual town vote dialog, a very brief click may be ignored—hold the click slightly longer.
- **Writable disk required:** The game writes to `SIMFARM\MEGADATA.EEA` each time a farm starts and when `Load Crop` is used (on a write-protected disk, MS-DOS stops at an error message that the black screen hides). At New Year it also writes `SCHEDUAL.TMP`, deletes `SCHEDUAL.HIS`, and renames the temporary file into place.
- **Saving & quitting:** `File -> Save As` writes farms to `A:\SIMFARM\<name>.sfm`. `File -> Quit` prompts to save and exits cleanly back to the MS-DOS prompt.
- MS-DOS and its drivers remain in Japanese.

## Testing

A full multi-decade farm was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title screen, `SELECT A REGION`, `DESIGN YOUR TERRAIN`, live farm and Map window, all 5 top menu dropdowns including widened `Disaster`, `Plant` (`Cropland`), `Spray`, `Edit Help`, `Buy`, `Weather`, `Balance Sheet`, `Bank`, `Evaluation`, `Market Value`, `Farm Expert`, saving `CHRONO.SFM`, clean `File -> Quit`, and cold-reboot reload restoring `CHRONO.SFM`.
- Checked on a PC-9821Cu10: saved a farm (`CHR.SFM`), rebooted across a full reset, and reloaded the exact same farm map; ran a new farm from spring through January 2027 (both the town vote and yearly evaluation appeared); title music matched NP2kai at the same tempo and the monitor picture was clean.
- Not tested in live play: every scenario and crop to harvest, in-game music accuracy beyond a weak match, or sound effects separately.

## Apply the patch

1. Start with an untouched copy of `SimFarm.hdi` from `SimFarm [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`SimFarm (English).ips`](SimFarm%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `3f293a999a8d02d9145e1827379c12f217df7e1e05860051cdb154c0a01e8c8a` |
| English | `4821b43fd3403e7af22b82198ddfc69c0b8cc30d7c4a238e195bc0e3c5b8d7e0` |
| Patch | `18b099aa354a4b5f87e13cd524152a3a9cce524e61600e86326f935d7fa6989e` |
