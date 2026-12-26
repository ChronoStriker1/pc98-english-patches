# The Legend of Kyrandia

Westwood Studios / StarCraft, 1993 (PC-9801).

![Talking Tree cutscene inside Brandon's home in English](Gameplay.png)

![Restored gold calligraphy intro plaque](Intro.png)

![Main Menu dialog in English](Menu.png)

![Game Settings dialog in English](Settings.png)

![Title screen](Title.png)

## What is translated

- `KYRANDIA\JMC.PAK`: all 1,289 dialogue, narration, item-interaction, puzzle, and cutscene strings across all 92 embedded EMC2 scripts, with rebuilt `TEXT` chunk offset tables, PAK offsets, and proportional word-wrapping.
- All 4 executables (`KYRA.EXE`, plus `KYRA1.EXE` / `KYRA2.EXE` / `KYRA3.EXE` 256-color accelerator variants): all 229 banked `DGROUP` string sites (room names, item names, inventory messages, menus, settings, save/load/quit dialogs, Rest/Death dialog, and system prompts) with zero MZ/BSS/`FBOV` overlay shifts.
- UI and intro polish across all 4 executables: enlarged save-slot display buffers (`36` bytes) so `[Start game from the beginning]` never overflows, widened Main Menu / Rest / Game Settings dialogs and buttons, and removed StarCraft's red-boxed Japanese subtitle strip over `TEXT_ENG.CPS` so Westwood's original English gold calligraphy intro plaque displays cleanly.
- Original title screen, intro plaque, and UI artwork were already English.

## Good to know

- Controls: mouse-driven (`QMOUSE -z`); click the blue `OPTIONS` gem for the Main Menu; press `ESC` during the intro to jump straight to gameplay (or the Load Menu once a save exists).
- Saving cleanly: use `OPTIONS -> Save Game`, name your slot, and exit via `OPTIONS -> Quit Game -> Yes` so `KYRANDIA\_KYRA000.SAV` and `_KYRA001.SAV` flush cleanly (shipped with no test saves).
- MS-DOS 6.20 and `VEM486.EXE` remain in Japanese.

## Testing

The game was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title screen, restored intro plaque, Malcolm/squirrel intro, Outside Brandon's home, Brandon's home interior, Kallak statue and note, Garnet/Apple/Saw inventory actions, Talking Tree cutscene, `OPTIONS` Main Menu, `Game Settings`, Load/Save menus, quitting to DOS, and cold-restart `ESC` Load Menu reload.
- Checked on a PC-9821Cu10: started, played, saved, rebooted across a full reset, and reloaded the saved game.
- Not tested in live play: later forest/temple/cavern/castle rooms, Library anagram puzzle, Rest/Death dialog, ending credits, or the 256-color accelerator binaries (`KYRA1.EXE`–`KYRA3.EXE`).

## Apply the patch

1. Start with an untouched copy of `The Legend of Kyrandia (FD version).hdi` from `The Legend of Kyrandia (FD version) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`The Legend of Kyrandia (English).ips`](The%20Legend%20of%20Kyrandia%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `13e60ffc789f3888de3a5e1a2e9d13cee74581deea0cfd02aafab3eb31b5b028` |
| English | `47363708f497939a5147c19b37794e48380da43085c662dd8bd909854f127862` |
| Patch | `fc3c0b4288b7b27a02729afea57f7fdba69ce66dc8b734da9103e764140dbc9a` |
