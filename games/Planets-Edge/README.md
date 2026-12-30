# Planet's Edge: The Point of No Return

New World Computing, Inc. / VING Corp., 1992 (PC-9801 / PC-9821).

![Commander Mason Polk Moonbase briefing in English](Briefing.png)

![Space Bridge orbital scan of Omega Outpost in English](Scan.png)

![Planetary surface beam-down narration with English word wrapping](Arrival.png)

![Moonbase Shipyard displaying the Ulysses hull and component status](Shipyard.png)

![Cloning Center crew status sheet for Commander William Dean](Status.png)

![Starship bridge view in orbit around Moonbase](Bridge.png)

## What is translated

- **Main loader and overlay executables (`PE/PE.EXE`, `PE/SPACE.OVL`, `PE/LAND.OVL`):**
  - Unpacks Microsoft EXEPACK from all three executables and appends dedicated far string/code segments above BSS, translating all `4` strings in `PE.EXE`, `366` strings in `SPACE.OVL`, and `266` strings in `LAND.OVL` (including all `217` synchronized item names sized `<= 23` characters and Shipyard banners sized `<= 29` characters).
  - Adds engine-level English space-boundary word-wrapping and pagination hooks across all three text renderers: Moonbase portrait briefings (`44` cols × `10` lines), Space Bridge scans and trader readouts (`36` cols × `9` lines, with every Box 2 string verified `<= 9` lines), and Ground Team dialogue/examine windows (`42` cols × up to `14` lines with live `%` active crew-name substitution and preserved blocking-window blank-line triggers).
- **Complete story, planet, dialogue, and mission text bank (`PE/BCH.CC`):**
  - Translates and repacks all `95` LZW-compressed text banks (`4,590` strings) while preserving original English headers (`Flight of the Attagi`, `Cataligue #38791`), stutters, dialects, and cipher riddles.
- **Planetary maps, NPC roster, and shipyard templates (`PE/BACKUP.CC`):**
  - Translates all `1,596` NPC name records across `50` maps and all `4` fixed-width shipyard slot templates. All `35` native English full-screen graphics (`INTRO.CC`, `SPACE.CC`, `LAND.CC`) are preserved untouched.

## Good to know

- **Controls:** Supports mouse and keyboard. Press `ESC` to skip the intro.
  - **Moonbase:** `1` Shipyard, `2` Launch Pad, `3` Warehouse, `4` Crew Quarters / Cloning Center, `5` Research Laboratory, `6` Save Game, `7` Load Game, and `8` twice then `Enter` to quit to DOS.
  - **Space Bridge:** `N` Navigation (`Autopilot`, `Star Map`, `Enter/Leave Orbit`), `S` Science (`Heal Crew`, `Scan Target`, `Beam Down` / `Land`), `W` Weapons/Comms, `E` Engineering, and arrow keys for manual flight.
  - **Planetary Surface:** Arrow keys to move, `I` Inventory, `L` Look/Examine, `T` Talk, `B` Beam Up, `Ctrl+S` Save, `Ctrl+L` Load, and `Ctrl+Q` twice then `Enter` to quit to DOS.

## Testing

Deep galaxy star sectors beyond Sol and Alpha Centauri, space and ground combat encounters, ship construction upgrades, and the endgame sequence were not played through. On the PC-9821Cu10, the Moonbase scan was checked rather than Jupiter's scan or the three restored orb-pedestal messages. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: full Moonbase, Shipyard, Cloning Center, Laboratory, Space Bridge, Autopilot to Alpha Centauri, Omega Outpost scan, Beam Down, inventory, Look, all `55` texts changed since v1 (including every shortened scan/trader text, the three restored ground messages, item list, and Shipyard messages), saving, cold-boot reload, a v1 save loading in v3, and `PC-9801-86` FM/OPNA audio parity against the original disk image.
- Checked on a PC-9821Cu10 (using the exact released v3 HDI): briefing, Shipyard message, saving on Moonbase, restart, reload, orbital scan window, landing, ground arrival text, inventory, Look, and quitting cleanly to DOS.

## Apply the patch

1. Start with an untouched copy of `Planet's Edge.hdi` from `Planet's Edge [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Planet's Edge (English).ips`](Planet%27s%20Edge%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `9037774bb0c0ac9660312a1d578121d64bf23ed3e0715b9cf4bc7947eb08971e` |
| English | `b56d2746ab8a2103949fc9775354894aaaefe3855f0df7cb22594470748ae7bc` |
| Patch | `1b30fdd10bcc8bb84d56132a5c5ae8c891b3b6435955a2c691de64161ea73955` |
