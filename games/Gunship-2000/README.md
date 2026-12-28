# Gunship 2000

MicroProse, 1991 (PC-9801 / PC-9821).

![Operation Orders briefing in English](Orders.png)

![Helicopter arming screen in English](Arming.png)

![In-flight cockpit HUD and target display](Cockpit.png)

![Live cannon fire in flight](Firing.png)

![Title screen](Title.png)

## What is translated

- **558 text entries across 5 files:** `GS.GS2` (`375` entries: base, roster, mission orders, arming, cockpit switch help, debriefing, medals, promotions, and letters), `GS2000.DAT` (`154` entries: helicopters, weapons, and descriptions), `SETUP.EXE` (`18`), `GS2000.COM` (`6`), and `UNPACK.BAT` (`5`).
- **Graphics:** Localized post-mission crew screen (`CREWPROM.PIC`: Mission/Attack/Defense success rates, Promotions and Decorations). The title, cockpits, 3D views, and in-flight messages were already in English.

## Extra changes

- **Campaign endings match their pictures:** The original Japanese release swapped the victory and defeat ending texts relative to their artwork; this patch restores the matching pairing.
- **Mission films score box:** Restored the `"Original Score"` and `"Resume Score"` box on the mission film screen (left blank in the original Japanese release).
- **English mission-order sentence builder:** Reworked order assembly for natural English word order.

## Before your first flight

1. **No joystick? Switch to Keyboard first:** The disk defaults to `"Joystick & Keyboard"` (as in the original). In the base, press `GRPH`+`Q`, then `Y`. At `A:\MPS\GS2000>`, run `SETUP`, select `Controller -> Keyboard -> End setup`, and launch `GS2000`.
2. **GPS copy-protection code:** Before the first flight after each boot, click the GPS keypad to reveal an emblem and a 5-digit number. Look up both in the reference card below and type the code (`SIGNAL LOCKED` confirms acceptance).
3. Click the red APU switch cover to lift it, then click again to launch.

![GPS codes reference card](GPS-codes.png)

<details><summary>GPS codes as text</summary>

| Picture | Number shown → code |
| --- | --- |
| Crossed sabers | 15054 → 06621, 26911 → 14104, 60267 → 03279, 72467 → 39850, 78951 → 95892 |
| Winged triangle with 2 | 26911 → 44637, 69244 → 46149, 72467 → 43312, 85928 → 38613, 97666 → 91716 |
| Spade in a dial | 49758 → 35098, 56824 → 44551, 59925 → 35356, 67376 → 09355, 84874 → 03058 |
| Spartan helmet | 26911 → 67929, 56824 → 96229, 57925 → 31831, 59925 → 28846, 94148 → 78663 |
| Round seal | 34620 → 10929, 49758 → 93721, 67376 → 53143, 94148 → 17640, 97666 → 14806 |
| Eagle in a circle | 56824 → 32998, 60267 → 06150, 69244 → 30445, 78951 → 72031, 85928 → 91974 |
| Winged columns | 34620 → 39186, 66395 → 49159, 72467 → 70783, 84874 → 80422, 85928 → 08334 |
| Cannon on a badge | 26911 → 67975, 34620 → 66516, 60267 → 57108, 66395 → 20136, 69244 → 09160 |
| Horse-head shield (1st Cavalry) | 49758 → 34578, 57925 → 56524, 78951 → 23866, 84874 → 02538, 94148 → 29352 |
| Square split diagonally | 57925 → 37345, 67376 → 43311, 81981 → 76273, 84874 → 47758, 97666 → 91186 |
| AIRBORNE, two bars | 15054 → 86691, 49758 → 60276, 66395 → 61939, 85928 → 73924, 97666 → 69768 |
| Panther shield | 49758 → 67909, 57925 → 30823, 59925 → 51058, 60267 → 38076, 81981 → 07341 |
| Indian head | 15054 → 13293, 34620 → 62968, 57925 → 76024, 67376 → 26707, 85928 → 14616 |
| Winged face | 15054 → 05662, 34620 → 69490, 59925 → 54241, 84874 → 84952, 97666 → 09708 |
| Sword in a wreath | 56824 → 37791, 63288 → 09762, 66395 → 16234, 78951 → 55801, 81981 → 54867 |
| AIRBORNE, eagle head | 26911 → 68983, 49758 → 85567, 66395 → 51322, 67376 → 64023, 78951 → 12211 |
| Horned head | 26911 → 18484, 56824 → 01287, 84874 → 43260, 85928 → 43942, 94148 → 50173 |
| Triangle with horns | 15054 → 32692, 49758 → 17019, 63288 → 35923, 66395 → 06246, 85928 → 97132 |

</details>

## Good to know

- **Controls:** Mouse in base/briefing menus (`Selector #1` = Left Click, `Selector #2` = Right Click; `GRPH`+`Q` -> `Y` quits to MS-DOS). In flight (`Keyboard` mode): `9` engine, `0` auto-hover/liftoff, Arrow keys fly/turn, `;` climb, `RETURN` fire, `SPACE` next weapon, `M`/`/` chaff & flares, `5` autopilot, `F1`/`F3`–`F8` views, `F10` map/orders, `GRPH`+`E` end mission.
- **Saving:** The roster, crew, and mission films are saved automatically to the hard disk (no manual save command).

## Testing

Joystick play, rescued MIA pilot text, Air Medal/National Defense Service Medal texts, and arming the Comanche/Longbow Apache were not seen on screen. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, new pilot (`Chrono`), roster, theater map, all 4 mission types, orders/S-2/map/refuse pages, solo & crew arming, all 90 GPS codes, liftoff/flight/firing/views/map/debriefing, commissions/promotions/medals/campaign endings (via memory test values), mission films, `SETUP`, cold-reboot roster persistence, clean quit to MS-DOS, and FM audio.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): new pilot saved and restored after a full reset, GPS code entry, training mission flown (takeoff, map, cannon fire, cockpit/map verified on the real screen via camera, rotor and weapon sounds heard).

## Apply the patch

1. Start with an untouched copy of `Gunship 2000.hdi` from `Gunship 2000 [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Gunship 2000 (English).ips`](Gunship%202000%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `b383ad9dd6e0d67759b542595e70c66acd801c72a12f85a509ac8fe29e7990db` |
| English | `f898c64f5e598869208e7ff6b6d17b0e65a971f420ea76cba761d4b0ffeb614c` |
| Patch | `da9fadd12f92928969be4e0295503a4c8d0a7d9568579174d31d272b0f0fe273` |
