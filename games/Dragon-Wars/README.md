# Dragon Wars

Interplay Productions / Starcraft, Inc., 1990 (PC-9801 / PC-9821).

![Purgatory opening narration with proportional English word-wrapping](Gameplay.png)

![Live combat encounter in Purgatory with non-overlapping enemy table](Combat.png)

![Sirius star system and Oceana prologue narration in English](Prologue.png)

![Character status sheet with unabbreviated English attributes](Character.png)

![All 27 character skills displayed without abbreviation or overlap](Skills.png)

![Title screen with localized start menu](Title.png)

## What is translated

- **All `2,426` audited script, item, monster, map, and executable strings plus `4` unbanked recruitable NPC names across the hard disk image:**
  - **`DWARS/DRAGON.EXE`:** Unpacked Microsoft EXEPACK executable (`3,667` MZ relocations preserved) with an expanded DGROUP string pool (`582` UI, prologue, ending, menu, combat, spell, skill, and status strings), a 256-byte `sprintf` scratch buffer, a widened 1,024-byte `printf` formatter stack buffer, a dedicated 32 KB segment (`0x6981:0000`) for expanded scenario chunks, and a proportional-width English word-wrapping engine using the game's built-in serif bitmap font.
  - **Layout and binary fixes (v2):** Repaired a stray `push cs` (`0x0E` -> `0x90`) left by the original Japanese HD repack's floppy-check crack at `DRAGON.EXE` file offset `0x5B4A` that corrupted `DS` on return under MS-DOS; rewrote the combat fight-list renderer in the compact proportional font (`font1`) with fixed non-overlapping `Enemy Name` / `Count` / `Range` columns and a 28-byte enemy name copy limit so all 240 monster names fit in full; adjusted Character Sheet and 27-skill View layouts so all labels display without abbreviation or overlap.
  - **`DWARS/SPECIAL`:** All 40 scenario chunks (`1,477` audited script strings plus recruitable NPC names `Ulrik`, `Louie`, `Valar`, and `Halifax`, preserving the `HALIFAX` riddle answer).
  - **`DWARS/ITEM`, `DWARS/MONS`, `DWARS/MAP`, `DWARS/M.1`, and `DWARS/TEMPROST.DAT`:** All 411 item names, 436 encounter descriptions and monster names, 40 map names, Slot 1 save map name (`Purgatory`), and default starting party names (`Muskels`, `Theb`, `Elendil`, `Cheetah`).
  - **Native English graphics preserved untouched:** `TITLE.PKH`, `SUBTTL.PKH`, `PROG1..3.PKH`, `END1..5.PKH`, `3D1..4.PKH`, `ICON.PIX`, `PIC.PIX`, and `MON.PIX`.

## Good to know

- **Pre-existing Save 1:** The delivered disk already includes `Save 1 - Purgatory` in the first save slot. This comes from the original retail hard-disk files.
- **Startup:** Booting launches `DRAGON.EXE` automatically from `A:\DWARS`. Press **Enter** to advance prologue pages or **ESC** twice to skip to the Title Screen.
- **Controls:** On the Title Screen press **1** (`Start a new game`) or **2** (`Start from a saved point`). In the Edit Menu use **A** (`Begin the game`), **B** (`View a character` -> **1** `View skills`), **C** (`Delete a character`), and **D** (`Rename a character`, supporting English ASCII keyboard input). During exploration use the arrow keys or on-screen arrows to move, **1–4** for character sheets, **O** Order, **D** Disband, **M** Automap, and **C** Controls (`4` Save, `5` Quit Game -> `2` Return to MS-DOS).

## Testing

Later areas beyond Purgatory, shops, summoning and spellcasting, NPC recruitment, character creation/deletion, and the ending were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: clean boot with the `0x5B4A` stack-balance fix active, proportional word-wrapped prologue, Title Screen, Edit Menu, English ASCII character renaming, Character Sheet, 27-skill View, live Purgatory combat encounters (`King's Guard` and `Thug`) with non-overlapping enemy counts/ranges and `Run away`, Purgatory opening narration, 3D exploration, Automap, saving to Slot 2, cold-reboot reload of `Save 2 - Purgatory`, clean exit to `A:\DWARS>`, and `PC-9801-86` FM/OPNA audio parity against the original image.
- Checked on a PC-9821Cu10 (using the exact v2 HDI): opening music at the same tempo as NP2kai, new game, Purgatory, the gate fight with a full combat round and running away (`King's Guard 5 9`, `Spearman 6 15`, updated cleanly to `6` and `12` with zero overlap), saving to Slot 2, quitting through the menu, and reloading Slot 2 after a full restart.

## Apply the patch

1. Start with an untouched copy of `Dragon Wars.hdi` from `Dragon Wars [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Dragon Wars (English).ips`](Dragon%20Wars%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `6e74aeb93922a9657d618eb3a953d646b78e4f2a89196a2999253ff25f7cee4d` |
| English | `d363cf63bef567dfbfb408c3376b780844ff85c17b0593096ff493b97931c749` |
| Patch | `293b3854a5ade0e51768abb32bbad255daf3d492b8b906b850110bee203bbbb0` |
