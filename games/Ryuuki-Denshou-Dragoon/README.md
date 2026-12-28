# Ryuuki Denshou: Dragoon

KSS Inc., 1996 (PC-9801 / PC-9821).

![Opening cutscene in English](Dialogue.png)

![Norston Village field menu in English](Field.png)

![Character status screen in English](Status.png)

![Title screen menu in English](Title.png)

## What is translated

- All 204 scenario, event, menu, shop, party, status, equipment, settings, save/load, and dialogue scripts (`DRAGOON/TALK/*.TOS`, `17,405` text entries), with full bytecode offset relocation keeping every script within the engine's `20,480`-byte (`0x5000`) load buffer.
- All `464` fixed-width data entries across `CLASS.DAT`, `ITEM.DAT`, `MAGIC.DAT`, `UNIT.DAT`, and related tables, plus `RPG.EXE` menus and system messages.
- Localized Battle HUD labels (`HP`, `AP`, `Terrain %`, `LV`) and UI graphics (`VIS2002.CRP`).

## Good to know

- **Controls:** Arrow keys or numpad `8`/`2`/`4`/`6` to move and navigate menus; `Enter` or `Space` to confirm/talk/advance; `ESC` to open the field menu or cancel. (Mouse is also supported in menus and tactical views.)
- **Memory & sound:** Tested with 13 MB extended memory and PC-9801-86 / PC-9801-118 FM sound boards.
- **Virgin disk:** The patched image ships with all save slots empty.

## Testing

Later chapters, towns beyond Norston Village, endings, and the floppy utilities (`RYUINST.EXE` / `SEARCH.EXE`) were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, Settings, opening burning-town sequence, Norston Village exploration, Field Menu, Party Status, Equip, Snowfield, first tactical battle won (Battle HUD `HP`/`AP`/`Terrain %` verified) and post-battle cutscene up to the forest, village/snowfield/mid-battle saves, cold-reboot reload, clean quit to DOS, and FM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): start, new game, save with remote input, full reset, and reload of the save.

## Apply the patch

1. Start with an untouched copy of `Ryuuki Denshou - Dragoon.hdi` from `Ryuuki Denshou - Dragoon [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Ryuuki Denshou - Dragoon (English).bps`](Ryuuki%20Denshou%20-%20Dragoon%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (31,177,216 bytes) | `fb2c4ecc161e284fa6fda4914fab763baacda215628357a055658c989856c6db` |
| English | `dd71190d182109f7f0b3dd9e9ffcdab091a51619e9a3df4e19af3069c7911d68` |
| Patch | `8af9fd913812fb9e144ef42d625d1715d17f9b19b4e953a9a581a01699cadeed` |
