# Microsoft Flight Simulator Version 4.0 (with Japan Scenery)

Microsoft / subLOGIC / BAO, 1993 (PC-9801 / PC-9821 16-color).

![Cessna Skylane RG cockpit on Meigs Field Runway 36 with English top menu bar](Cockpit.png)

![Mode pull-down menu in English](MenuMode.png)

![Haneda Airport runway in the bundled Japan Scenery](Haneda.png)

![Experimental Aircraft Designer in English](AircraftDesigner.png)

![Live scrolling ATIS radio ticker in English](RadioATIS.png)

## What is translated

- All `2,252` text entries across `30` files, including rebuilt `FOREIGN.FS4` (`59,110` bytes with updated 16-bit offset table), all five top menus (`Mode`, `View`, `Enviro`, `Sim`, `Nav/Com`), setup prompts, aircraft and mode libraries, flight instruction, logbook, experimental aircraft designer, demo captions, and all eight bundled Japan Scenery locations.
- Instrument panels and cockpit labels were already in English and remain untouched.

## Good to know

- **Japan Scenery activation:** Select `5`, `2`, `2` (`MS-4`) in the Scenery Library before picking a Japan mode or loading a flight saved in Japan; otherwise the ground appears empty. After a scenery change on real hardware, wait a few seconds before pressing the next keys.
- **Startup & controls:** The disk starts the simulator automatically. The first boot asks setup questions (`C, C, A, A, A, N, Y` works on a PC-9821), and later boots offer `"2. Use previous settings"`. Uses the disk's own Microsoft Mouse Driver 7.02 (full 640×400 reach). Press `Q` to toggle beeper engine sound, and `1`, `7`, `1` to quit cleanly to MS-DOS.
- **Hardware & logbook quirks:** The original README recommends setting the GDC to 2.5 MHz. Flights shorter than ~6 minutes are not recorded in the logbook, and years from 2000 onward show a wrong first digit (as in the original release).
- MS-DOS and its drivers remain in Japanese.

## Testing

Every lesson and the full 10-minute demo were not played from start to finish. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: first-start setup, Meigs Field cockpit, all five top menus, six Japan Scenery locations in 3D (Kadena, Hiroshima, Osaka, Akagi, Narita, Haneda), Experimental Aircraft Designer, ATIS radio, Logbook editor, saving `CHRONO.MOD`, clean exit to MS-DOS, cold-reboot reload restoring exact position/altitude (`3,499`)/heading (`089.99`), and beeper engine sound (`Q` toggle).
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): first-start setup and `"2. Use previous settings"`, saved a Manhattan flight as `chr` in the Mode Library, rebooted across a full reset, and reloaded the exact same place, time (`08:15:05`), and radios; loaded Japan Scenery (`5, 2, 2`, `Osaka Intl. RWY 32R`) with clean colors on the real monitor; confirmed beeper engine sound on/off via `Q`; `1, 7, 1` quit cleanly.
- Not tested in live play: Yorktown and Enterprise carriers, modem/cable multiplayer, crop dusting, combat, or full lessons on real hardware.

## Apply the patch

1. Start with an untouched copy of `Microsoft Flight Simulator Version 4.0 (with Japan Scenery).hdi` from `Microsoft Flight Simulator Version 4.0 (with Japan Scenery) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Microsoft Flight Simulator 4.0 (English).ips`](Microsoft%20Flight%20Simulator%204.0%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `d118adc45a0c3fd1348f6c570ec4f85512588c44729872770c366ab34fcbf08c` |
| English | `c0dd59d7fdb4b9b23837babec477c1d177796a19ca3d1d60159ca32dcbb04f09` |
| Patch | `111e21f280eef9d1ea78fa15d786e095c1381bddfa4c5a8bba5e03839edb8333` |
