# Wing Commander: Armada

ORIGIN Systems, 1995 (PC-9821 PEGC 256-color).

![Live 256-color cockpit dogfight against a Kilrathi Dralthi](Combat.png)

![Armada strategic map with redrawn English console buttons](StrategicMap.png)

![Gauntlet mission briefing in English](Briefing.png)

![Main menu in English](Menu.png)

![Wing Commander: Armada title screen](Title.png)

## What is translated

- All `523` text entries at `587` locations across 22 files: the game (`ARM_98.EXE`), data archive (`DATA.TRE`), setup utility (`INST98.BAT`, `GO.EXE`, `INSTALL.EXE`, `INSTALL.INF`, `INSTALL.CFG`), on-disk manual (`README.TXT`), start batch file, and sound/joystick driver labels.
- All Gauntlet and battle briefings, strategic map prompts and reports, ship and planet catalogs, save/load dialogs, cockpit messages, and manual copy-protection questions.
- Redrew `9` UI graphic panels that held Japanese lettering using the game's native lettering (`PLANET`, `MOVE`, `OPTIONS`, `SIDE`, `SIZE`, and `DIFFICULTY` strategic-map panels plus the Gauntlet side screen).
- Fixed multi-line Gauntlet briefings (preserving lines after the first), sound setup comma parsing, and overlapping `YES`/`NO` labels on the strategic map quit prompt.

## Manual question at start

The game asks one of 20 printed-manual questions before the main menu (answered in English — not cracked). Type the number and press `Return`. Two wrong answers clear the line; a third wrong answer exits to MS-DOS (`ARMADA` restarts).

| Ship | Length (m) | Top speed (kps) | Weight (kg) |
|---|---:|---:|---:|
| Arrow | 18 | | 4350 |
| Phantom | 40 | | 8025 |
| Wraith | 35 | | 6700 |
| Gladius | 36 | | 6900 |
| Banshee | 43 | | 8345 |
| Dralthi | 28 | 745 | |
| Shok'lar | 39 | 695 | |
| Jrathek | 35 | 595 | |
| Korlarh | 38 | 695 | |
| Goran | 42 | 375 | |

## Good to know

- **Video & memory:** Requires a PC-9821 with PEGC 256-color and extended memory. In NP2kai under MS-DOS, **13 MB** works; configuring 63 MB can fail with `"DX386 - Not enough memory"`.
- **Sound board:** The disk defaults to PC-9801-86 PCM audio. On systems without an 86 board (such as a PC-9821 CanBe), the game stops with `"cannot locate the sound card(s) you have selected"` until you run `INST98.BAT` in `ARMADAJ` and select the CanBe built-in PCM driver (`*d98_CSDG.REX` in `ARMADA.CFG`).
- **Controls:** `Esc` skips the intro (note that the main menu automatically returns to the intro after ~18 seconds of idle time). Menus and the strategic map use the mouse (press `START` first on each turn). In the cockpit, steer with the arrow keys, `Space` fires guns, `Return` launches missiles, `T` targets, `L` locks, `G` selects guns, `W` selects weapons, `Tab` activates afterburner, `A` toggles autopilot, and `GRPH`+`X` (`Alt`+`X`) opens the quit dialog.
- **Patch format:** Uses **BPS** because the original hard-disk image is 31.1 MB, beyond IPS's 16 MB limit.
- MS-DOS 6.20 and its startup messages remain in Japanese.

## Testing

A full Armada campaign to victory was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: intro, title screen, manual copy-protection prompt, all main menus, Armada mode for both sides (planet, catalog, dock, move, shipbuilding, quick battles, and turn reports), Gauntlet for both sides with live 3D combat, saving as `CHRONO`, clean quit to MS-DOS, cold-reboot reload, and live 86-board FM + PCM audio.
- Checked on a PC-9821Cu10: answered the manual question on every start, saved an Armada game, rebooted across a full reset, and reloaded the exact same sector and planet; flew Gauntlet combat with arrow keys and heard guns; intro FM music and digital SFX matched NP2kai; `GRPH`+`X` and `Y` quit cleanly.
- Not tested in live play: a full campaign victory or endings, split-screen combat, modem/cable multiplayer, joystick controls, or formatting a boot floppy in `INSTALL.EXE`.

## Apply the patch

1. Start with an untouched copy of `Wing Commander - Armada.hdi` from `Wing Commander - Armada [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Wing Commander - Armada (English).bps`](Wing%20Commander%20-%20Armada%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (31,177,216 bytes) | `d77881949db71c8a596c0ca70a82e7849b06504cc8df78c27ec4f2f7bd90b351` |
| English | `f3bd733b2dc5e0b184386c98dac8dd4892235c3295f438e19be173bdba8d7986` |
| Patch | `fa384ab138521269e4a0caa41cf7714181778c79a79be12ee2ff944dd6b4fb38` |
