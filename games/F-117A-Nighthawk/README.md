# F-117A Nighthawk Stealth Fighter 2.0

MicroProse Japan, 1994 (PC-9801 / PC-9821 16-color edition).

![Mission orders briefing in English](Briefing.png)

![Squadron roster and redrawn pilot skill form in English](Roster.png)

![16-color cockpit flight HUD](Gameplay.png)

![Redrawn PC-9801 intro credits in English](Credits.png)

![Title screen](Title.png)

## What is translated

- Setup questions (joystick and sound) and joystick calibration.
- Intro credits (redrawn in English).
- Pilot roster, pilot skill form, transfer form, all nine theaters, tension levels and mission types.
- All 79 mission briefings, objectives, flight plans, rules of engagement and briefing-map hints.
- Weapon descriptions.
- Debriefing: event log, evaluation, crash and rescue scenes, medals, ribbons, promotions and closing lines.
- Quit prompt, driver/error messages, two on-disk advertisement screens and `README.DOC`.

Briefings and closing lines move to a new program segment so nothing is truncated. Buttons and cockpit art were already in English. This is a fresh translation of the Japanese PC-98 script, so wording differs from the Western DOS release.

## Good to know

- Requires expanded memory with the EMS page frame at `C000h`, and NEC's `MOUSE.SYS` (keep the disk's own `MOUSE.SYS`; Microsoft-style drivers such as `QMOUSE` do not register menu clicks in `START.EXE`/`END.EXE`).
- At start-up, pick `N` (no joystick) and `2` (FM sound) or `5` (no sound).
- Controls: mouse or arrows + `Return` select, `ESC` goes back; `BS` on the roster deletes a pilot to create a new one; in flight, arrows steer, `^` increases thrust, `0` brakes, `SHIFT`+`F10` ejects, `GRPH`+`Q` quits.
- Saves pilot progress automatically to `MPS\F117\ROSTER.FIL` (format compatible with the Japanese original; training missions do not record sorties; shipped with the original stock roster).
- MS-DOS and its drivers remain in Japanese.

## Testing

No mission was won during testing. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: setup, intro and credits, roster, all theaters/tension levels/mission types, briefings, weapons, hangar, flight, quit prompt, ejection, rescue, evaluation, debriefing, promotion board, closing line, and cold-restart roster reload (`Chrono`, 1 sortie → 2 sorties on a second flight). All 389 texts were read back and every briefing/closing line was verified in a CPU emulator.
- Checked on a PC-9821Cu10 (running through the disk's MS-DOS and `VEM486`): setup, intro and credits, roster, pilot form, theater/tension/mission form, briefing map, both order pages, hangar, 16-color flight (verified on real monitor), ejection, rescue, evaluation, debriefing, promotion board, FM intro music (microphone recording matched NP2kai clearly), and pilot save persisting across a full reset (1 sortie restored).
- Not tested: winning a mission, joystick hardware, flight sound effects in isolation, or rare disk errors / advert screens on physical hardware.

## Apply the patch

1. Start with an untouched copy of `F-117A Nighthawk Stealth Fighter 2.0.hdi` from `F-117A Nighthawk Stealth Fighter 2.0 [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`F-117A Nighthawk Stealth Fighter 2.0 (English).ips`](F-117A%20Nighthawk%20Stealth%20Fighter%202.0%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `6e4477f3888757c768d310d8334f7a7a3e06bb6e12268d5139b98bf48c9f33a2` |
| English | `1d39d4ef2d350c7ad7f5565cf4dbe14b00ff3700cc7bcce712405f8dbd93c2c1` |
| Patch | `47820ed55b5565fd745b1c84585caa54d7867a2f43855a17476f0a1254f92d49` |
