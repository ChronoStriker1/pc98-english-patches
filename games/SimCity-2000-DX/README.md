# SimCity 2000 DX

Maxis / Imagineer, 1994 (PC-9821 PEGC 256-color, `640x480`, v1.10 with 10 additional scenarios).

![Live DX San Francisco scenario map with English landmarks and menus](Gameplay.png)

![Select Scenario dialog showing DX-exclusive scenarios in English](Scenarios.png)

![San Francisco 1989 scenario briefing word-wrapped cleanly in English](Briefing.png)

![City Budget dialog in English](Budget.png)

![SimCity 2000 DX title screen](Title.png)

## What is translated

- **Executable (`SC2000\SC2000.EXE` v1.10, Watcom 32-bit Phar Lap `MP` + `DX386`):** All `739` banked strings (`28` `DX386` stub strings patched strictly inside EXEPACK literal runs without touching fill opcodes, `711` 32-bit `MP` strings including Arcology Exodus messages with `370` relocated into a clean read-only pool, and the 58-entry building-name table widened from 16-byte to 32-byte stride).
- **Resource Archive (`SC2000\SC2000.DAT`):** Rebuilt `PPDT1002.RAW` (`2,031` newspaper entries, preserving all dynamic word-group and formatting tokens), `STR2000/2100/2200.RAW`, and all `165` `TXT*` help documents.
- **Scenarios (`SC2000\SCENARIO\*.SCN`, all 15 scenarios — 5 base + 10 DX-exclusive):** All `30` scenario `TEXT` chunks (`Charleston`, `Dullsville`, `Flint`, `Hollywood`, `Oakland`, plus DX-exclusive `Atlanta`, `Chicago`, `Davenport`, `Homestead`, `Malibu`, `Manhattan`, `Portland`, `San Francisco`, `Silicon Valley`, `Washington`) translated and word-wrapped with updated big-endian chunk lengths.
- **Boot fixes (`CONFIG.SYS` and `AUTOEXEC.BAT`):** Replaced `VEM486.EXE /U` (which conflicts with `DX386`) with `HIMEM.SYS /TESTMEM:OFF` and `DOS=HIGH`, removed `QMOUSE -z` (the game uses its own native PC-98 bus mouse driver covering the full `640x480` screen), and added `CD \SC2000` and `SC2000` to auto-start the game.

## Good to know

- **Video & memory:** Requires a PC-9821 with PEGC 256-color (`640x480`). In NP2kai under MS-DOS `HIMEM.SYS`, configuring 127 MB of extended memory causes the disk to reboot; use 63 MB or less.
- **Audio:** `SC2000.CFG` is configured for a PC-9801-86 sound board (`pc9886fm.adv` / `pc9886dg.adv`) for FM music and digitized PCM sound effects (DX also bundles Roland MT-32 drivers in `SC2000\SOUND\`). Systems without an 86 board have no digitized SFX unless sound settings are adjusted.
- **Menus & controls:** Top menu bar items (`File`, `Speed`, `Options`, `Disasters`, `Windows`, `Newspaper`) stay open while holding the left mouse button and also support `GRPH` shortcuts (`GRPH-L/N/E/Z/S/Q`, `GRPH-P/1/2/3`).
- **Saving & quitting:** Cities save to `A:\SC2000\*.SC2`. `File -> Quit` exits cleanly to the MS-DOS prompt.
- MS-DOS and its drivers remain in Japanese.

## Testing

A full playthrough of all 15 scenarios was not completed. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title screen, registration, startup menu, `Select Scenario` (base and DX-exclusive lists), word-wrapped DX `San Francisco` briefing and live map, `File -> About`, live `LAKELAND` map and toolbar, all 6 pull-down menus, `Budget`, `Ordinances`, `Population`, `Industry`, `Graphs`, `Neighbors`, `Map`, `Query`, `Newspaper Herald` and article view, saving `CHRONO.SC2`, clean `File -> Quit`, cold-reboot reload restoring `CHRONO.SC2`, and live PC-9801-86 FM music + PCM SFX.
- Checked on a PC-9821Cu10: saved a new city, rebooted across a full reset, and `Load City` brought back the exact same map; title music played clearly at the right speed, `Quit` exited cleanly, and the 480-line picture was clean on the monitor.
- Not tested in live play: winning all 15 scenarios to completion, Roland MT-32 drivers, or digitized PCM sound effects on physical 86-board hardware.

## Apply the patch

1. Start with an untouched copy of `SimCity 2000 DX.hdi` from `SimCity 2000 DX [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`SimCity 2000 DX (English).ips`](SimCity%202000%20DX%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `09e3425931d088f3bce8998ccc2cac3865bb2a0bdb2479aaa0b65d98c8d96e33` |
| English | `a3d6d5f440f00b3f63111cc3a630515aef13938f21825ce57674bbccaf2d75d4` |
| Patch | `153cf113d311cbdb1a505ce39f308ab3f28ee1b301d6c3bad0f79d3673970383` |
