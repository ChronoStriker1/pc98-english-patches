# SimCity 2000

Maxis / Imagineer, 1994 (PC-9821 PEGC 256-color, `640x480`).

![Live Lakeland city map, toolbar, and English top menu bar](Gameplay.png)

![City Budget dialog in English](Budget.png)

![City Ordinances dialog in English](Ordinances.png)

![In-game Newspaper Herald and article in English](Newspaper.png)

![SimCity 2000 title screen](Title.png)

## What is translated

- **Executable (`SC2000\SC2000.EXE`, Watcom 32-bit Phar Lap `MP` + `DX386`):** All `734` banked strings (`27` `DX386` stub strings patched in-place inside EXEPACK literal runs, `707` 32-bit `MP` strings with `366` relocated into a clean read-only pool, and the 58-entry building-name table widened from 16-byte to 32-byte stride so full English building names fit cleanly).
- **Resource Archive (`SC2000\SC2000.DAT`):** Rebuilt `PPDT1002.RAW` (`2,031` newspaper entries, preserving all dynamic word-group and formatting tokens), `STR2000/2100/2200.RAW`, and all `165` `TXT*` help documents.
- **Scenarios (`SC2000\SCENARIO\*.SCN`, all 5 scenarios):** All `10` scenario `TEXT` chunks translated and cleanly wrapped with updated big-endian chunk lengths.
- **Boot fixes (`CONFIG.SYS` and `AUTOEXEC.BAT`):** Replaced `VEM486.EXE /U` (which puts the CPU in Virtual 86 mode and causes `DX386` to abort) with `HIMEM.SYS /TESTMEM:OFF` and `DOS=HIGH`, removed `QMOUSE -z` (the game uses its own built-in PC-98 bus mouse driver covering the full `640x480` screen), and added `CD \SC2000` and `SC2000` to auto-start the game.

## Good to know

- **Video & memory:** Requires a PC-9821 with PEGC 256-color (`640x480`). In NP2kai under MS-DOS `HIMEM.SYS`, configuring 127 MB of extended memory causes the disk to reboot; use 63 MB or less.
- **Audio:** `SC2000.CFG` is configured for a PC-9801-86 sound board (`PC9886FM.ADV` / `PC9886DG.ADV`) for FM music and digitized PCM sound effects. Systems without an 86 board have no digitized SFX unless sound settings are adjusted.
- **Menus & controls:** Top menu bar items (`File`, `Speed`, `Options`, `Disasters`, `Windows`, `Newspaper`) stay open while holding the left mouse button and also support `GRPH` shortcuts (`GRPH-L/N/E/Z/S/Q`, `GRPH-P/1/2/3`).
- **Saving & quitting:** Cities save to `A:\SC2000\*.SC2`. `File -> Quit` exits cleanly to the MS-DOS prompt.
- MS-DOS and its drivers remain in Japanese.

## Testing

A full multi-century city was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title screen, registration, startup menu, `Select Scenario`, `Load City`, live `LAKELAND` map and toolbar, all 6 pull-down menus, `Budget`, `Ordinances`, `Population`, `Industry`, `Graphs`, `Neighbors`, `Map`, `Query`, `Newspaper Herald` and article view, saving `CHRONO.SC2`, clean `File -> Quit`, cold-reboot reload restoring `CHRONO.SC2`, and live PC-9801-86 FM music + PCM SFX.
- Checked on a PC-9821Cu10: saved a new city, rebooted across a full reset, and `Load City` brought back the exact same map; title music played clearly at the right speed.
- Not tested in live play: winning every scenario to completion, or digitized PCM sound effects on physical 86-board hardware.

## Apply the patch

1. Start with an untouched copy of `SimCity 2000.hdi` from `SimCity 2000 [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`SimCity 2000 (English).ips`](SimCity%202000%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `a015d20f96a3f68f6af2bbeb17dd69acf2147134431d18cf40583505edf77f69` |
| English | `61fb663551ae0d2ad92520283c327a5ae3022fb2b487ccd077e7506c4a4f0d88` |
| Patch | `fcca2e9a3c74eba8b6f8b4bd99bfcca612d7bd8bfe10c6e27fc54b7d42b83186` |
