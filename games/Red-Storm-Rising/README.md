# Red Storm Rising

MicroProse / Arsys Software, 1990 (PC-9801 / PC-9821).

![Submarine Control Room orders screen in English](ControlRoom.png)

![Executive Officer's Status Report and weapon tubes in English](StatusReport.png)

![Tactical Display CRT bezel and sonar bearing in English](Tactical.png)

![Ship Database entry for the Soviet Typhoon-class SSBN in English](ShipDB.png)

![Campaign news briefing cutscene in English](News.png)

![Title logo](Title.png)

## What is translated

- **All `605` audited strings plus unextracted labels across `RSR\REDSTART.RSR`, `RSR\REDSTRAT.RSR`, and `RSR\REDTACT.RSR`:** Main menu, era/submarine/difficulty/scenario selection, campaign news cutscenes, Holy Loch port and operation orders, strategic map, Control Room, Executive Officer's Status Report (`Mk 48 ADCAP`, Harpoon, Tomahawk TLAM/TASM), Pre-Battle Report, Tactical Display, Tactical Computer Advisor, Ship Database (`25` Soviet vessel classes), Battle Results, and save/load menus.
- **Engine-level English rendering & word wrapping:** Unpacked the three Microsoft EXEPACK executables with exact `INT 21h / 4Ah` MCB expansion; added custom 16-bit x86 space-boundary English word-wrappers and on-the-fly PC-98 CG-ROM 8×16 ANK (`0x85 xx`) converters in `REDSTART.RSR` and `REDSTRAT.RSR`; widened all `21` `REDSTART.RSR` and `REDSTRAT.RSR` cutscene caption boxes to `64` columns; adjusted `REDTACT.RSR` Pre-Battle Report and Ship Database column X-coordinates; preserved the full 3D CRT tactical bezel untouched.
- All intro graphics (`DEMO.RSR`, `.SPR`), sprites (`STBASE.RSR`, `ANIMS`), and audio (`NMUSIC.RSR`) were already natively English or graphical and remain byte-identical.

## Good to know

- **Controls:**
  - **Menus & Control Room:** Arrow keys or mouse + `Return` (or click).
  - **Tactical Displays:** `F1` Tactical Display, `F2` Weapon Control, `F3` Torpedo Defense, `F4` Periscope Video, `F5` Sonar, `F6` Mast/ESM, `F7` Ship Database (`Shift+A`–`Shift+Y` for all 25 Soviet classes), `F8` Damage Control.
  - **Submarine & Shortcuts:** `,` / `.` (`<` / `>`) left/right rudder, `1`–`9` / `0` speed & tubes, `GRPH+H` Tactical Computer Advisor, `GRPH+A` toggle Tactical Computer, `GRPH+P` Pause, `GRPH+T` Time Compression.
  - **Quit (`GRPH+Q`):** Pressing `GRPH+Q` exits the **entire game** to DOS (including during a battle, losing unsaved progress — same as the Japanese original). Save first via **Record in Ship's Log (Main Menu) -> SAVE**!
- **Saving & loading:** From the Control Room, choose **Record in Ship's Log (Main Menu) -> SAVE** (`RSR\GAMES` + `RSR\GAME0`–`GAME4`). Choose **LOAD -> RESUME** from the Main Menu to continue.
- **Copy protection:** The untouched original `[HD]` image already skips the manual ship-silhouette quiz at `REDSTART.RSR@0x00cd`; that original behavior is preserved.
- **Memory & sound:** Boots MS-DOS with `VEM486.EXE /U`, `QMOUSE -z`, and `NMUSIC.RSR` for PC-9801-86 / 26K FM audio (13 MB extended memory recommended).

## Testing

Firing torpedoes in live combat, multi-mission campaign progression, Honor Roll registration, endings, and Roland MIDI were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: intro, title, Main Menu, era/name (`Chrono`)/sub/difficulty/scenario setup, Campaign News, Holy Loch port, Strategic Map, Control Room, Status Report (loading `Mk 48 ADCAP` & `Harpoon`), Pre-Battle Report, Tactical Display (`F1`–`F4`, `F7`), live rudder, Tactical Computer Advisor (`GRPH+H`), Pause (`GRPH+P`), Ship Database (`Typhoon`), save/cold-reboot `LOAD -> RESUME`, and bit-exact PC-9801-86 FM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): opening & music (same tempo as NP2kai), mouse & keys, new game, loading two torpedo tubes, save, battle with `F1`/`F2`/`F7`/`F8`, rudder & advisor, `GRPH+Q`, full reset, and `LOAD -> RESUME` restoring ship, contact, and loaded tubes.

## Apply the patch

1. Start with an untouched copy of `Red Storm Rising.hdi` from `Red Storm Rising [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Red Storm Rising (English).ips`](Red%20Storm%20Rising%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `3c989d75af8f1a3bc0f50009aabfe843ea4a54c956e5eb6965ea508dfafa5254` |
| English | `b8f836519fc94ba4d09d733910deec5db5e04da50e2009773885f48c88990f3c` |
| Patch | `0766d4cd23cd54e1dc64a070495c34da32a82a533dc45e3869bca9b21ce206d2` |
