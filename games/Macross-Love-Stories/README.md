# The Super Dimension Fortress Macross: Love Stories

Family Soft, 1994 (PC-9801 / PC-9821).

![Live tactical combat with hit and downed counts in English](Battle.png)

![Uranus tactical map with localized command buttons and unit panel](Tactical.png)

![Campaign prologue dialogue in English](Dialogue.png)

![Factory Satellite Capture mission briefing in English](Briefing.png)

![Title screen menu in English](Title.png)

## What is translated

- All campaign and short-scenario event scripts, mission briefings, character dialogue, strategic/tactical HUD messages, combat result windows, unit/weapon tables, Music Hall, and CG Gallery (`L_STORYS/*.BIN`, unpacked `MAC3.EXE`, `MACROSS.EXE`, `HAPPY.EXE`, `INSTALL.EXE`, `OMAKE.COM`).
- All 9 Strategic Menu graphic button pairs (`REPAIR`, `BUILD`, `MATS`, `CRAFT`, `R&D`, `CITY`, `ARMS`, `INDUSTRY`, `EXIT`) and all 21 Japanese Tactical Menu button pairs (`MOVE`, `ATTACK`, `TACTICS`, `BATTLE`, `LAUNCH`, `REFIT`, `FORM UP`, `SYSTEM`, `UNITS`, `MUSIC`, `PLAY`, `STOP`, `SCREEN`, `DETAILED`, `SIMPLE`, `DISK`, `SAVE`, `LOAD`, `EXIT`, `END TURN`, `TRANSFORM`), preserving the native `VF-1`/`GBP-1`/`SSP-1`/`SDP-1` icons.
- Patched `MAC3.EXE` so ASCII apostrophes (`'`) in English contractions do not trigger the engine's BASIC-style comment skip, widened the Short Scenario and CG Gallery menu frames and hitboxes, and repaired two malformed script opcodes in `S03_C10.BIN`.

## Good to know

- **Controls:** Mouse is required for menus and tactical play (`QMOUSE` loaded at boot). Left Click selects menus, advances dialogue, commands units, and confirms prompts; Right Click cancels or closes submenus. Press `Enter` to skip the opening sequence and open the title menu.
- **Sound:** Uses `PMD.COM` for PC-9801-86 / PC-9801-26K FM audio and unloads cleanly on exit.
- **Saving & quitting:** On the tactical map, click `SYSTEM` -> `DISK` -> `SAVE` (10 slots, `MACROSS0.SAV`–`MACROSS9.SAV`). To quit to DOS, click `SYSTEM` -> `DISK` -> `EXIT`, confirm, and click past the final screen.

## Testing

Completing a full battle to victory, the strategic map, CG Gallery, endings, and bonus utilities (`HAPPY.EXE`, `OMAKE.COM`, `INSTALL.EXE`) were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening, title menu, Music Hall, Short Scenario menu, Battle of Pluto and Factory Satellite Capture briefings and tactical maps, unit roster, weapon select, live combat hit/downed results, campaign prologue dialogue, Disk Save/Load across cold reboot, clean quit unloading `PMD.COM` to DOS, and FM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): start, new game, save with remote input, full reset, and reload of the save.

## Apply the patch

1. Start with an untouched copy of `The Super Dimension Fortress Macross - Love Stories.hdi` from `The Super Dimension Fortress Macross - Love Stories [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`The Super Dimension Fortress Macross - Love Stories (English).ips`](The%20Super%20Dimension%20Fortress%20Macross%20-%20Love%20Stories%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `8b13298f048552d98fe67bc755a0c107b90b6e57162ef32bf22e0de1ce72961f` |
| English v2 | `a1cfcfda6dfcf9daf0d758584e5dfb41cdb341878ff627d9eab6a9ae6c8fc44a` |
| Patch | `36109262d4a34c55f8345c6af3f67dae2684d783d45e84c82dc1baa2c5ca02f0` |
