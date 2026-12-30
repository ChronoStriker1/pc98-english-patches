# Sangokushi Eiketsuden

KOEI Co., Ltd., 1995 (PC-9801 / PC-9821).

![Chenliu camp with localized sidebar and EIKETSUDEN banner](Camp.png)

![Sishui Gate tactical battle unit panel in English](Battle.png)

![Tactical battle tactics list cleanly fitted in English](Tactics.png)

![Battle item description popup in English](ItemInfo.png)

![Prologue dialogue in Luoyang in English](Dialogue.png)

![Chenliu item shop in English](Shop.png)

## What is translated

- All 5 scenario script and dialogue banks (`SNR0D/M.R3`–`SNR4D/M.R3`) with expanded paragraph addressing and rewritten native space word-wrapping in `MAIN.EXE` (48-column dialogue window), plus all town/camp NPC talks (`IPPAN0.R3`, `IPPAN0M.R3`).
- All 384 officers and generic unit types, full item names, 155 city/location names (`BBKSDAT1.R3`, including `Maicheng`), 58 tactical stage names (`HEXZMAP.R3`), battle retreat/defeat quotes, and `MAIN.EXE` / `OPEN.EXE` / `END.EXE` / `REKO3.COM` / `INSTALL.EXE`.
- Non-dialogue graphic panels: camp sidebar (`Gold`, `Level`, `Location` with two-line long-name wrapping, `EIKETSUDEN` banner), battle HUD (`Menu`, `Ally`, `Foe`), deployment headers (`Troops`, `Unit Lv`, `Lead`, `Might`, `Int.`, `Page`, `Left`, `Done`), `REKOEITION GAME` splash, and `OK` button.
- **v2 stability and layout fixes:** Eliminates the item-description freeze (`MAIN.EXE 0x11e69` return-address and stale relocation fix) and the dialogue word-wrap freeze (`0xd61c`), widens tactics list entries (`10 -> 19` bytes), battle objectives (`34 -> 42` chars), and Yes/No button placement, clears ending credits between pages, restores `"We"` in the ending oath, fixes castle/shop wording, and aligns sidebar, officer card, shop, trade, deployment, unit list, and combat panels.

## Extra changes

- **Key-disk check bypass (`MAIN.EXE`):** Patched the floppy key-disk verification routine so the hard-disk image boots and plays directly without a physical key floppy (`KDISK.R3I`).
- **Auto-launch (`AUTOEXEC.BAT`):** Launches `A:\REKO3\REKO3.COM` automatically at boot.

## Good to know

- **Controls:** Mouse-driven (`QMOUSE` loaded at boot). Left Click advances story dialogue, selects menu items, interacts in camp/towns, and commands units in battle; Right Click cancels or closes submenus.
- **Saving:** Save to **Hard Disk** (the `Floppy Disk` and `Make save disk` options require a formatted floppy drive). Saves from v1 load directly in v2.

## Testing

A complete playthrough without help, later battles beyond the 11 tested stages, `INSTALL.EXE`, and the 16-color `GRPDRV.EXE` driver were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening sequence, start of all five parts, 11 tactical battles through victory text (using the game's built-in developer menu), duels, tactics, item descriptions, shop, saving, cold-reboot reload, v1 save compatibility, endings 1 and 4 through `The End`, and MZ relocation integrity.
- Checked on a PC-9821Cu10 (using the exact files of the released v2 HDI): loading a v1 save, first battle, item description, combat, enemy turn, and clean quit.

## Apply the patch

1. Start with an untouched copy of `Sangokushi Eiketsuden.hdi` from `Sangokushi Eiketsuden [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Sangokushi-Eiketsuden-EN-v2.ips`](Sangokushi-Eiketsuden-EN-v2.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `f13152a82c34c77db515b182fa41a373a107f7295e0ded1a050171d1b2bd06a9` |
| English | `78d271b4db4bd8e0740713d1d5ffed96dc869e9e034ab504391b13b5a298384b` |
| Patch | `3ed2f7fcaf39b2be09e792f8fba21b3fec4daa43072bccf6fe0f0c67b9eea25e` |
