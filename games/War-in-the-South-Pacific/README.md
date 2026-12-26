# War in the South Pacific: Clash! Japanese & U.S. Task Forces

SystemSoft / SSI, 1990 (PC-9801 / PC-9821).

![Strategic South Pacific map with English menus and task forces](Map.png)

![Carrier Shokaku status sheet in English](ShipCard.png)

![Air torpedo attack scene against heavy cruiser Canberra in English](Battle.png)

![Japanese Coral Sea operation briefing in English](Briefing.png)

![War in the South Pacific title screen with redrawn English subtitle](Title.png)

## What is translated

- All `948` text entries across `10` files (including unpacked `SOUTH.EXE`), covering all 444 ship names, base/airfield/task-force lists, orders, weather, briefings, air/surface/bombardment/land battle reports, and start/load menus (fixing the start menu's `"Save"` entry to `"Load"` to match its function).
- Redrew the Japanese title subtitle in `PIC\SCR21.PLN` cleanly as `"CLASH! JAPANESE & U.S. TASK FORCES"` beneath the original English logo.
- **Hard-disk save patch:** The original game could only save to a floppy in `B:`. This patch redirects saves directly to the hard disk (`A:`) and skips the `"Create a save disk?"` prompt and floppy formatter.

## Good to know

- **Controls:** Mouse-only (arrow keys, `Esc`, `Return`, and `Space` do nothing). Right-click closes the active window.
- **Saving & quitting:** Choose `Orders -> Other -> Save`. Because the floppy-creation prompt is skipped, the click on `Save` immediately triggers the save into the first free slot of the 10 numbered slots (once all 10 slots are full, clicking `Save` overwrites slot 4 without prompting). After every save the game asks `"Quit the game?"` (`"No"` continues, `"Yes"` exits to `A:\>`). You can also quit via `Orders -> Other -> End -> Yes`.
- **Do not run `SYSTEM` to turn off the system**, because it removes the disk's boot files.
- MS-DOS and its own messages remain in Japanese.

## Testing

A full campaign to victory was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title screen, briefings, strategic map, all orders/lists/ship sheets, air/surface/bombardment/land battle scenes, briefing music, saving at 22:00 on May 3, 1942, clean exit to `A:\>`, cold-reboot reload restoring the exact army, 8 task forces, and victory points, plus ~100,000 frames of automated play across both sides and all three start dates.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): started a new Japanese Coral Sea game, saved at 02:00 on May 1, 1942, rebooted across a full reset, and reloaded from slot 1 with the exact same ships; Coral Sea briefing music matched and map colors were clean on the monitor; `Other -> End -> Yes` exited cleanly.
- Not tested in live play: anti-submarine battle scene, aircraft refit results, `"Enter the code"` prompt, or battle scenes/U.S. side on real hardware.

## Apply the patch

1. Start with an untouched copy of `War in the South Pacific (Gekitotsu! Nichibei Kidoubutai).hdi` from `War in the South Pacific (Gekitotsu! Nichibei Kidoubutai) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`War in the South Pacific (English).ips`](War%20in%20the%20South%20Pacific%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `79cd740ff47e56636e0af688f3d2d995ba6278cde52d5e2f3849696055829e2e` |
| English | `c7bf4cba25f94d82f146e6ab7f9aac8a813a57e5cab330c777d6b0e11e480e5d` |
| Patch | `9cc2908c1f3584aa7b791ae32b3a4e57e0640a179adc77fe4093accc580badb3` |
