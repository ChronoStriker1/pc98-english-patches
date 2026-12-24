# Dungeon Master II: Skullkeep

FTL Games / Victor Entertainment, 1993.

![Champion inventory with redrawn English HUD labels](Inventory.png)

![Dungeon view and weapon commands in English](Gameplay.png)

![Champion skills and attributes in English](Skills.png)

![Title screen](Title.png)

## What is translated

- All item names, attack commands, skill levels and character attributes.
- All scrolls, messages, and save/load/disk dialogs (`GRAPHICS.DAT` rebuilt with a new size table so longer English text fits cleanly).
- All six drawn HUD labels (`HEALTH`, `STAMINA`, `MANA`, `FOOD`, `WATER`, `POISONED`), redrawn in the original font style.
- The hard-disk installer and start-up messages.

The title screen, main menu signs, credits, champion names and spell runes were already in English and remain unchanged. This is a fresh translation of the Japanese PC-98 version, so wording differs from the later Western DOS release.

## Original-disk fixes included

- **Key-disk check bypass:** The original hard-disk image still required a floppy disk in drive 2 at `New Game` and before saving (even though its key-disk comparison was already disabled). Three bytes in unpacked `FIRE.EXE` skip both checks so `New Game`, saving and loading work standalone from the hard disk.
- **Bottom message line:** Moved up by one row (1 byte in `FIRE.EXE`) so expired English messages no longer leave stray dots behind.
- `GRAPHIC2.DAT` is pre-merged into `GRAPHICS.DAT` (matching what the original does on first boot).

## Good to know

- Mouse-driven: click a champion nameplate for inventory, hold the eye icon for skills, use the mouth icon to eat/drink, click a hand/weapon slot for attack commands, click the speech bubble for spell runes, and click the disk icon in inventory to save (`DM2\DATA\SKSAVE0.DAT`–`SKSAVE9.DAT`).
- A few item names are trimmed to 14 characters to fit UI slots (`DISRUPT SPIRIT`, `DARKNESS CLOAK`, `HIDE SANDALS`, `TOXIC MUSHROOM`, `CHIEF NECKLACE`).
- Uses EMS memory (up to 804 pages in tests).
- MS-DOS, its drivers and extra DOS tools remain in Japanese.

## Testing

The game was not played through to its ending. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, main menu, `New Game`, Hall of Champions, waking Kol, inventory, skills, commands, runes and spellcasting, sleeping, exterior exploration, combat, merchant sale, installer (with test floppies), and cold-restart reload (`CHRON`) with party, items and position intact. Most item names, all scrolls, disk dialogs and the `POISONED` label were verified via memory/file edits; all 347 `GRAPHICS.DAT` texts and 83 tool/startup texts were read back from the patched image.
- Checked on a PC-9821Cu10: installed, saved, cold-reset, reloaded cleanly, saved again over the slot and verified the save list.
- Not tested: sound, full playthrough to the ending, or some container/minion names on screen.

## Apply the patch

1. Start with an untouched copy of `Dungeon Master II - Skullkeep.hdi` from `Dungeon Master II - Skullkeep [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Dungeon Master II - Skullkeep (English).ips`](Dungeon%20Master%20II%20-%20Skullkeep%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `38f391f3de84fdd9afdf7e1e9606e7072a92e8ea4538401feef77dae131a11a8` |
| English | `b3640ffb38b0552db1b3e208226e5171a837b644e1671283bfbcb809ca3eb9fd` |
| Patch | `b785e1e87225d282201eb1cf71dcbb575e63e60026b37c51e9146058d0fc98d8` |
