# Company

G.A.M, 1993 (PC-9801).

![Star map and main HUD in English](Gameplay.png)

![Galactic News Agency popup in English](News.png)

![Product list and description card in English](Product.png)

![Monthly Budget window in English](Budget.png)

![Title screen and Initial Menu in English](Title.png)

## What is translated

- `COMPANY\OPEN.EXE` and `COMPANY\COMPANY.EXE` (Microsoft EXEPACK unpacked): display selection, all menus, dialogs, status messages, negotiation scripts, Galactic News Agency headlines and articles, technology table, native 8x16 ANK CG-ROM text renderers, and a custom proportional 5x11 renderer with word-wrapping for descriptions and on-the-fly expansion for long nation/company names.
- Scenario parameters and ship lists (`PARAM.0`–`3`, `SHIP0`–`3.TXT`): all nation, company, planet, product, treasure, and spaceship names across all 4 scenarios while keeping `SAVE.0`–`3` binary compatibility.
- LZSS-packed graphics and descriptions (`WIN.DAT`, `FULL.DAT`, `S_ANI.AX`, `GOODS.AX`, `TREASURE.AX`): all 302 drawn labels across 51 UI windows, the main HUD and ending results screen, strike animation frames, and all 247 word-wrapped product and treasure descriptions.

## Good to know

- **Extra change (standalone HD boot):** The original HD archive relied on a separate boot floppy (`Company (HD Boot disk).hdm`) and pointed `COMPANY.ENV` to `C:\company\`. The patch updates `COMPANY.ENV` to `A:\company\`, loads `DEVICE=A:\COMPANY\MOS_DRV.SYS` in `CONFIG.SYS`, comments out `QMOUSE -z`, and launches `OPEN.EXE` from `AUTOEXEC.BAT` so the hard-disk image boots directly.
- Controls: mouse-driven (`MOS_DRV.SYS`); right-click to close windows and menus. Use the `ABC/123` tab in `Enter Company Name` for ASCII input.
- Saving cleanly: use `System -> Quit Game` -> `Return to MS-DOS` before resetting or powering off so `COMPANY\SAVE.*` directory writes flush cleanly (shipped with no test saves).
- MS-DOS 6.20 and `VEM486.EXE` remain in Japanese.

## Testing

A full 10-year campaign was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: display mode selection, title screen and Initial Menu, Scenario/Game Length/Company Name entry, Star Map, all 4 top dropdown menus (`Company`, `Negotiate`, `Info`, `System`), Monthly Budget, Development Bureau, Route Status, Country/Company/Product/Ship/Treasure info cards, planet menu, advancing dates with Galactic News popups, Settings, saving `SAVE.0`, quitting to DOS, and cold-restart reload.
- Checked on a PC-9821Cu10: started, played, saved, rebooted across a full reset, and reloaded the saved game.
- Not tested in live play: `LCD, 8 gray levels` mode, Scenarios 2–4, piracy/espionage/loan/buyout dialogs, building facilities, strike animation playback, end-of-game Results screen, or Staff credits.

## Apply the patch

1. Start with an untouched copy of `Company.hdi` from `Company [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Company (English).ips`](Company%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `1ac9d84ac1e84675f5e8669adc2e4f8dfe4976db5a014ded94e9e6bfca8ea616` |
| English | `adc243c2af76648f3df288cbccba419cb4548ca0dccb9b0ced5a803d6b27b83c` |
| Patch | `3a6a62ecfe9ba568de252175e6ccce2e72c13b147d950ef96ab21e756467e036` |
