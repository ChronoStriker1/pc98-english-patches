# Meltylancer: The Melting Pot Police

Tenky / Imagineer, 1996 (PC-9801 / PC-9821).

![Opening HQ dialogue with 36-column English word wrapping](Dialogue.png)

![Weekly schedule grid with localized WAIT, PATROL, and LEAVE buttons](Schedule.png)

![City Security Map with aligned district names and security ratings](CityMap.png)

![English ASCII name-entry grid](NameEntry.png)

![Localized title screen](Title.png)

## What is translated

- All story, dialogue, event, ending, and grading scripts (`MLANCER/SCENARIO.DAT`, `TALK.DAT`, `ENDING.DAT`, `GRADE.DAT`), rebuilding both `'fp'` containers cleanly while preserving every `*` script command and `%` format specifier.
- `MLANCER/MLANCER.EXE` (with expanded `DGROUP`, a 255-byte x86 space-aware English word-wrapper, 1-byte ASCII name-entry grid, widened menus/boxes, and aligned City Security Map), plus `MDZ86.COM`, `MOUSE32.COM`, and all 22 `.MDZ` music track titles.
- Localized graphics: `MLTITLE.GNA` (`GALACTIC POLICE ORGANIZATION`), `CGEG.GNA` (`LOVE`), and embedded `WAIT` / `PATROL` / `LEAVE` schedule buttons.

## Good to know

- **Controls:** Mouse-driven (`QMOUSE` loaded at boot). Left Click selects menus, enters letters on the Name Entry grid, cycles schedule slots (`WAIT`/`PATROL`/`LEAVE`), and advances dialogue; Right Click opens the `Info/Other` HQ menu from the Schedule screen or backs out of submenus.
- **Sound:** Uses `MDZ86.COM` for PC-9801-86 (YM2608 OPNA) FM music and SFX (`INT D2h`) and unloads all TSRs cleanly on `Quit Game`.
- **Saving & quitting:** From the Schedule screen, Right Click -> `System` -> `SAVE` (Slots 1–8 in `A:\MLANCER\MLSAVE.DAT`). Quit via `System -> Quit Game -> Yes -> Quit Game`.

## Testing

Tactical combat missions, full multi-month progression, later events/endings, `Sound Test`, and `Mono 8-Shade` mode were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: Color Mode, 6 Intro slides, title screen, Name Entry (`Chrono`), 3 Character Bios, opening dialogue, Schedule grid, HQ menu, Sylvie Status, City Security Map, Save Slot 1, clean exit unloading TSRs to `A:\MLANCER>`, cold-reboot `Continue -> Slot 1` reload through `Today's Missions`, and OPNA FM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): opening music matching NP2kai, new game, all opening dialogue up to the first schedule, Save Slot 4, full reset, and reload of the save.

## Apply the patch

1. Start with an untouched copy of `Meltylancer - The Melting Pot Police.hdi` from `Meltylancer - The Melting Pot Police [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Meltylancer - The Melting Pot Police (English).ips`](Meltylancer%20-%20The%20Melting%20Pot%20Police%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `f5fd64aa66022c4aa39445806a5e9edb7704928b558dbcade06949f2df35eb9c` |
| English | `4e81a219f8b1345f378ef7de3ab805f629b4ee2ba9c65d0eee8dbfb665e27c64` |
| Patch | `d946d31db712b37dfa3001b6dd2e28b09058eb353aca004681a9b3b4b46930e8` |
