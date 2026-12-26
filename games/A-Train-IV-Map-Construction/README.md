# A-Train IV Map Construction + Power-Up Kit

Japanese title: *A Ressha de Ikou IV Map Construction + Power Up Kit*. Artdink, 1994 (PC-9801 / PC-9821).

![Building Editor with translated Train, Build, and Satellite panels](Gameplay.png)

![Title screen and translated System dropdown menu](Menu.png)

![Load Terrain preset selector in English](LoadTerrain.png)

![Create Terrain editor with localized legend bar](TerrainEditor.png)

## What is translated

- Complete **Map Construction** environment (`A4MG\A4M.EXE`, `A4MG\SYS\A4.FMT`, `PNAME.TXT`, `DIALOG.TXT`): all menus, windows, advisor messages (widened popup), estimates, rolling stock browser, subsidiary/city tools, disk prompts, all 4 scenarios (`New Suburb`, `New Airport`, `Alluvial Fan`, `Island`), and all 10 preset terrain templates (`Tied Island` through `Peninsula`).
- Engine font upgrade: PC-98 CG-ROM 8x16 ANK font hook for clean ASCII rendering inside 14px UI rows while keeping micro-font icons/numbers intact, plus full Latin name entry via the `ABC` tab.
- Localized graphics and micro-font (`MENU.PAC`, `TTL.PAC`, `ICON.PAC`, `TILE.PAC`, `ENDING.PAC`): title banner (`A-TRAIN IV`), 8-item `SYSTEM` menu, `TRAIN`/`BUILD`/`SATELLITE` labels, weekday abbreviations (`MON`–`SUN`), `Create Terrain` legend bar (`Sea`, `Urban`, `Farm`, `Rail`, `Mountain`, `Flat`), and ending banner (`SHINKANSEN OPEN!`).

## Good to know

- **Archive scope:** This HD image contains the complete Map Construction program (`A4MG\A4M.EXE`). The floppy-only `POW.EXE` / powered-up `A4.EXE` installer programs are not included in this HD archive.
- **Saving:** `Save` writes Slot 1–4 `.DAT` files in `A4MG\USR\`. `Register Map` rewrites one of the four built-in `.MST` scenario maps directly.
- MS-DOS remains in Japanese.

## Testing

All scenarios were not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: CRT/Sound startup dialogs, title screen and `SYSTEM` dropdown, `AMEND MAP`, Building Editor, `TRAIN`/`BUILD`/`SATELLITE` panels, rolling stock browser, `ESTIMATE`, `CO.LTD.`, `MYCITY`, `CLEAR`, `DATA`, Latin `ABC` name entry, `Load Terrain` (all 10 terrains), `Music`, `Create Terrain` editor, saving to Slot 1, quitting cleanly to DOS, and cold-reboot reload.
- Checked on a PC-9821Cu10: started, placed and saved a new building, rebooted across a full reset, and reloaded the saved building cleanly; music matched NP2kai and the monitor picture matched.
- Not tested in live play: `Register Map`, floppy `Format Disk`, or playing all four scenarios to completion.

## Apply the patch

1. Start with an untouched copy of `A Ressha de Ikou IV Map Construction + Power Up Kit.hdi` from `A Ressha de Ikou IV Map Construction + Power Up Kit [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`A Ressha de Ikou IV Map Construction + Power Up Kit (English).ips`](A%20Ressha%20de%20Ikou%20IV%20Map%20Construction%20%2B%20Power%20Up%20Kit%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `74fa9fb2dcf3166ce5212faff47cf4be7ef69b6f8ca1331751d330afd0bf2f9d` |
| English | `6e042de16ff688347056b22403e59d708ad3493b778cc745d43a0859e9eb2197` |
| Patch | `516e0835d19592f8149f9cbf8df6d08435931286c2e23a1cd9c935731f3d34fe` |
