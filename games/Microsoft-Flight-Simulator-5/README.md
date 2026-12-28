# Microsoft Flight Simulator Version 5.0a (with Microsoft Japan)

Microsoft / Bruce Artwick, 1994 (PC-9821, 640×480 256-color).

![Meigs Field Runway 36 cockpit view with English top menu bar](Cockpit.png)

![Options menu dropdown in English](Menu.png)

![Situations dialog in English](Situations.png)

![Flight over Mt. Fuji with textures enabled](MtFuji.png)

![Title screen](Title.png)

## What is translated

- **`3,011` text entries across `110` files:**
  - `FORN-000.FRN`, `FORN-001.FRN`, `FORN-003.FRN`, `FORN-004.FRN`, and `FORN-005.FRN` (`2,369` entries rebuilt with updated offset tables): first-start setup, all menus and dialogs, flight lessons, messages, aircraft data, and ATC/radio text.
  - Titles and descriptions of all `62` situation files, `27` videos and lesson recordings, `4` aircraft, and `2` scenery files.
  - `SETUP.COM`, `SETUP.OVL`, `FSSYSTEM.BAT`, `README.DOC`, `AUTOEXEC.ORG`, `FS5.COM`, graphics driver messages, and English radio default in `FS5.INI`.
- The title screen, cockpit panels, and scenery place names were already in English.

## Extra changes

- **Memory drivers (`CONFIG.SYS`):** The original disk loaded `VEM486.EXE`, which freezes on the Goto Islands, Sakurajima, and Tanegashima flights in the untouched Japanese image too. Switching `CONFIG.SYS` to `HIMEM.SYS` and `EMM386.EXE` (already present on the disk; original lines kept as `REM`) lets all six Japan scenery flights run cleanly.

## Good to know

- **Video & sound hardware:** Requires a PC-9821 capable of 640×480 256-color video. Configured by default for a **PC-9801-86** sound board; on a CanBe / non-86 real PC-9821 (such as a PC-9821Cu10), select **PC-9801-26K FM** in `SETUP` if 86-board sound is not present.
- **Controls:** Press `RETURN` through the seven first-start setup screens. Hold `GRPH` + underlined letter (or use the mouse) to open menus; `P` pauses, `Q` toggles sound, `;` saves a situation, `X` activates Land Me, and `CTRL`+`STOP` exits.
- **Japan scenery & textures:** `Options -> Situations` includes Haneda, Narita, Shinjuku, and six `JPN` flights. Textures default to off (as in the original); to enable them, exit after first run and set `TEXTURE_GND=001`, `TEXTURE_BLDG=001`, and `AIRCRAFT_TEXTURE=001` in `FLTSIM5\FS5.INI` (slower).
- **Known original quirk:** `Options -> Preferences -> Display` does not open on either the untouched Japanese image or the English build.

## Testing

Modem/cable multiplayer, joystick input, `FSSYSTEM.BAT`, disk error messages, and completing every flight lesson were not tested. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: first-start setup, all 6 menus and dialogs (except Display Preferences), all 33 listed situations, Mt. Fuji and JPN flights, first lessons, videos, crop dusting, ATC messages, `SETUP`, mouse & engine audio, cold-reboot reload of a saved Shinjuku situation (`CHRONO`).
- Checked on a PC-9821Cu10 (using the exact files of the released HDI, with sound set to PC-9801-26K FM): takeoff from Meigs Field with engine sound, gear up without a hang, mid-air situation saved, full reset, and situation reloaded in flight. (The default 86-board setting was not tested on the Cu10.)

## Apply the patch

1. Start with an untouched copy of `Microsoft Flight Simulator Version 5.0a (with Microsoft Japan).hdi` from `Microsoft Flight Simulator Version 5.0a (with Microsoft Japan) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Microsoft Flight Simulator 5.0a (English).bps`](Microsoft%20Flight%20Simulator%205.0a%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (31,177,216 bytes) | `7d5432ab792436cd673836466b144eb898be3f7d061f764b216e69768c0e8e06` |
| English | `ac8aafc2e640877363ad1113e2aa610dab7c411fa71d7000b31401f7b2d3bc92` |
| Patch | `476df646a38dca4df59846abbac301b2c5b298500a8c11e9e39499225fd6731d` |
