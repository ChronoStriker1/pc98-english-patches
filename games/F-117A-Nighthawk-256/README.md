# F-117A Nighthawk Stealth Fighter 2.0 (256-color)

MicroProse / Spectrum HoloByte Japan, 1995 (PC-9821 256-color edition).

![Mission orders briefing in English](Briefing.png)

![Weapons loadout screen in English](Weapons.png)

![256-color cockpit flight HUD](Gameplay.png)

![Title screen](Title.png)

## What is translated

- Setup questions (joystick, sound, graphics) and joystick calibration.
- Pilot roster, pilot skill form, all nine theaters, tension levels and mission types.
- All 79 mission briefings, objectives, flight plans, rules of engagement and briefing-map hints.
- Descriptions for all 19 weapon loads.
- Debriefing screens: event log, evaluation, crash and rescue scenes, medals, ribbons, promotions and all 39 closing lines.
- In-flight quit prompt, driver prompts and error messages.

All four graphics-board program sets on the disk (PC-9821 `.21`, Melco WAB-S `.MLC`, Canopus `.CNP`, and I-O Data `.IO`) are translated, with briefings and closing lines relocated into a new far segment so text fits without truncation. Buttons, pictures, cockpit art and the intro were already in English. This is a fresh translation of the Japanese PC-9821 script, so wording differs from the Western DOS release.

## Good to know

- Requires a PC-9821 (or compatible 256-color graphics board). At start-up, pick `N` (no joystick), `2` (FM sound) or `5` (no sound), and `1` (PC-9821 screen). `Space` skips the logo and intro.
- Controls: mouse or arrows + `Return` select, `Esc` goes back; in flight: arrows steer, `^` increases thrust, `0` brakes, `Shift`+`F10` ejects, `GRPH`+`Q` quits to DOS.
- Pilot progress saves automatically after each mission to `MPS\F117\ROSTER.FIL` (format compatible with the Japanese version).
- Uses XMS (up to 13,248 KB) and EMS (up to 24 pages) via `HIMEM.SYS` / `EMM386.EXE`.
- In two briefings, the original Japanese text swaps photo vs. destroy orders relative to the mission text; this is kept as in the original (follow the `Objective` line).
- MS-DOS and its drivers remain in Japanese.

## Testing

No mission was won during testing. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai (PC-9821 256-color `.21` set): setup, intro, roster, all theaters and mission types, briefings, weapons, flight, ejection, debriefing, and cold-restart roster reload (`Chrono`, 1 sortie). Most briefings, weapon texts, joystick calibration, medals, promotions and closing lines were verified via memory edits; Melco `.MLC` was also flown in NP2kai; all 1,450 text references across all four board sets were read back and verified with an emulated briefing/closing-line loader.
- Checked on a PC-9821Cu10: setup (`N`, `2`, `1`), logo, roster, mission form, briefing, hangar, takeoff, 256-color flight (verified on real monitor), ejection, evaluation, debriefing, FM intro music (matched emulator recording for 65 seconds), pilot save/full-reset reload (1 sortie restored) + flying a second mission, and clean `GRPH`+`Q` exit.
- Not tested: winning a mission, flight sound effects in isolation, or `.CNP`/`.IO` builds on physical accelerator boards.

## Apply the patch

1. Start with an untouched copy of `F-117A Nighthawk Stealth Fighter 2.0 (256-color version).hdi` from `F-117A Nighthawk Stealth Fighter 2.0 (256-color version) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`F-117A Nighthawk Stealth Fighter 2.0 (256-color) (English).ips`](F-117A%20Nighthawk%20Stealth%20Fighter%202.0%20%28256-color%29%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `b11de1327edf1957d2172aab3ea934a53411e3f77aab3cc3928abba13371d934` |
| English | `c8d4a52c269c8c9b9538c1ec91ff06b2d2c7c11e3760866670d04ba64db8b77a` |
| Patch | `4f46bdb142d313835c475d4e06e686ad40ba81d40e41e3f77f6487cc34b1636b` |
