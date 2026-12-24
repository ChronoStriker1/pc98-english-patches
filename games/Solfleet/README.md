# Solfleet: Taiyoukei Renpou Kouryuuki

Matrix (PC-9801).

![Space battle screen with custom narrow font in English](Battle.png)

![Scenario briefing beneath the Moon in English](Briefing.png)

![Unit and technology development screen with redrawn headers](Development.png)

![Title screen with redrawn English subtitle](Title.png)

## What is translated

- All story pages, briefings and victory conditions across the ten campaign scenarios and ten solo scenarios, plus defeat, endings and the staff list.
- All menus, prompts, lists, information panels, battle reports, technologies, units and commanders.
- Drawn lettering on the title logo, production screen and Heavy Missile picture.
- Disk prompts, sound driver messages and installer text in `INSTALL2.BAT`.

`MAIN.EXE` gains a second, narrow font so full unit and commander names display cleanly without clipping, and two disk-prompt routines are fixed so English text is not truncated or garbled. Text that exceeded fixed Japanese page sizes is worded more concisely. Readings of some staff and commander names are best guesses.

## Good to know

- Requires a mouse. Click to advance story pages; right-click an empty map space to place units or open the fleet list; right-click a unit for `Move`, `Attack`, and `Special`; left-click any unit for info; click `List` then `END` to finish your turn.
- Five save slots (`DAT\HDSAVE1.SVD` to `HDSAVE5.SVD`), kept empty as on the original image.
- **Do not use saves from the Japanese version** — save files store unit names and screen strings directly, which would revert those texts to Japanese.
- A button click (such as `List`) occasionally only highlights the button and requires a second click; the Japanese original behaves identically.
- `Copy Disk C` is a leftover from the floppy edition and asks for drive 2; it is not needed on the hard-disk image.
- MS-DOS and its drivers remain in Japanese.

## Testing

No scenario was won by normal play during testing. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening, title, new campaign, briefing, unit placement, unit info, attack, computer turn, turn 2 save, and cold-restart reload with every unit matching. Victory, defeat, all campaign/solo story pages, one ending, staff list, development, building, commanders, special weapons and disk prompts were verified via memory edits or test disks; all 3,250 text locations were read back from the finished disk.
- Checked on a PC-9821Cu10: direct boot without MS-DOS, opening, menu, briefing, map, placing three ships, attack, computer turn, turn 2, saving to slot 1, `Quit`, full reset, reloading the saved turn-2 map, and FM opening music (microphone recording matched NP2kai for 59 seconds).
- Not tested: winning a scenario by normal play, firing the Hyper Cannon, copying Disk C, sound effects in isolation, or the alternate endings in-game (checked by layout simulation only).

## Apply the patch

1. Start with an untouched copy of `Solfleet - Taiyoukei Renpou Kouryuuki.hdi` from `Solfleet - Taiyoukei Renpou Kouryuuki [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Solfleet - Taiyoukei Renpou Kouryuuki (English).ips`](Solfleet%20-%20Taiyoukei%20Renpou%20Kouryuuki%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `7d33cf237aa55e50aeb812d2f0e66ab75753fdbce94feecfde1a38dc87de2d77` |
| English | `d5858d2957530a9911d488530ad206f4417931b124008d223c06b6ff2c0cba36` |
| Patch | `a3ba067b6b9d73881af45872e5b53e310443826e84d2a407604f7e8b234e827d` |
