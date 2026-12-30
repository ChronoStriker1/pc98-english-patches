# First Queen III

Kure Software Koubou, 1993 (PC-9801 / PC-9821).

![King of Ilion throne room dialogue with intact HUD digits and status icons](Dialogue.png)

![Full-screen live tactical battle between War Elephants and Dark Elves](Battle.png)

![World map showing Ilion and Switch Units header in English](WorldMap.png)

![Unit status and equipped TigerCharm in English](Status.png)

![Opening story crawl and nation showcase in English](Opening.png)

![Item Bank with localized item counts and unequip controls](ItemBank.png)

## What is translated

- **All 6 game binaries (`MAIN.EXE`, `FQ3MES.DAT`, `HITOBUF.DAT`, `OPEN.EXE`, `END.BIN`, `INST.EXE`):**
  - Translates all `700` script pointers (`647` unique dialogue/narration strings in `FQ3MES.DAT`, wrapped at `<= 39` columns and `<= 7` lines per window with exact 40-byte choice menu columns), all character/unit/class/item/place rosters (`HITOBUF.DAT`), opening crawl (`OPEN.EXE`), ending (`END.BIN`), and hard-disk installer (`INST.EXE`).
  - Uses clean `CH & 0x10` attribute-bit dispatch in `MAIN.EXE` (`0x15952` / `0x153E7`) so PC-98 CG-ROM 8×16 ANK text renders crisply without colliding with bold HUD `HP` digits, smiley `ST` status icons, or any of the `81` 16×16 item icons.
  - Updates the `MAIN.EXE` loaded-save check (`0x16DAD`) for `"Zenon"` (`0x5A`) so saved games reload intact on cold boots, space-pads in-place `MODE` toggle labels (`Norm`/`Atk `/`Flee`/`Hold`, `OFF `/`Solo`/`Unit`, `OFF `/`ON  `), and renders pure ASCII item counts (`1 ea`) in the Item Bank.

## Good to know

- **Controls:** Mouse-driven (`QMOUSE` loaded at boot). Use Left Click to select menus, move units, open Camp/Item Bank/All Map, and advance dialogue; Right Click to open menus or cancel.
- **Exiting to DOS:** Hold keys **`1` + `3` + `5`** simultaneously **during active gameplay** (not during the opening scenes or menus) to exit cleanly to MS-DOS.
- **Virgin save state:** Retains all six original factory save slots (`FQ3-SD.00`–`05`) untouched.

## Testing

Later chapters, the ending sequence, and `INST.EXE` were not played through. The `1+3+5` DOS exit was verified in NP2kai (the hardware remote sends up to two simultaneous keys). Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening crawl, Start/Load menu, intro battle, Athena Temple and King of Ilion dialogues, `MODE` toggle cycles, formation menu, Ilion Courtyard, Camp, All Map, Item Bank (`TigerCharm` equip), saving to slot 1, cold-boot reload, `1+3+5` exit to DOS, 24 randomized input runs without fault, MZ relocation integrity, and `PC-9801-86` FM/OPNA audio parity against the original disk image.
- Checked on a PC-9821Cu10 (using the exact released v1 HDI): new game, throne room, courtyard, camp, Item Bank, world map, first battle won on Auto Battle with level-ups, slot 1 save and reload after a full reset, and field music tempo/audio parity.

## Apply the patch

1. Start with an untouched copy of `First Queen III.hdi` from `First Queen III [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`First Queen III (English).ips`](First%20Queen%20III%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `001be61a45a0e02d7e1adc5bf7a037a80489ac067f4f6b4e3f4b8f1c12f875cc` |
| English | `f3330bdadd459290de91fccbb765b55ade545d71be8c01fa7798fa924b6a4b3a` |
| Patch | `f975ef1ee6289183302224aff24b6365ab7dd834b19a711d7b9eb3e5f331f814` |
