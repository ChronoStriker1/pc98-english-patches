# Sangokushi Eiketsuden

KOEI Co., Ltd., 1995 (PC-9801 / PC-9821).

![Chenliu camp with localized sidebar and EIKETSUDEN banner](Camp.png)

![Sishui Gate tactical battle unit panel in English](Battle.png)

![Prologue dialogue in Luoyang in English](Dialogue.png)

![Chenliu item shop in English](Shop.png)

## What is translated

- All 5 scenario script and dialogue banks (`SNR0D/M.R3`–`SNR4D/M.R3`) with expanded paragraph addressing and native space word-wrapping in `MAIN.EXE`, plus all town/camp NPC talks (`IPPAN0.R3`, `IPPAN1.R3`).
- All 384 officers and generic unit types, full unabbreviated item names, 155 city/location names (`BBKSDAT1.R3`), 58 tactical stage names (`HEXZMAP.R3`), battle retreat/defeat quotes, and `MAIN.EXE` / `OPEN.EXE` / `END.EXE` / `REKO3.COM` / `INSTALL.EXE`.
- Non-dialogue graphic panels: camp sidebar (`Gold`, `Level`, `Location`, `EIKETSUDEN` banner), battle HUD (`Menu`, `Ally`, `Foe`), deployment headers (`Troops`, `Unit Lv`, `Lead`, `Might`, `Int.`, `Page`, `Left`, `Done`), `REKOEITION GAME` splash, and `OK` button.

## Extra changes

- **Key-disk check bypass (`MAIN.EXE`):** Patched the floppy key-disk verification routine so the hard-disk image boots and plays directly without a physical key floppy (`KDISK.R3I`).
- **Auto-launch (`AUTOEXEC.BAT`):** Launches `A:\REKO3\REKO3.COM` automatically at boot.

## Good to know

- **Controls:** Mouse-driven (`QMOUSE` loaded at boot). Left Click advances story dialogue, selects menu items, interacts in camp/towns, and commands units in battle; Right Click cancels or closes submenus. Note that `Enter`/`Space` do not advance the start menu or story scenes, and after `Quit game -> Yes -> No` the KOEI screen waits for a mouse click.
- **Saving:** Save to **Hard Disk** (the `Floppy Disk` and `Make save disk` options require a formatted floppy drive).

## Testing

Completing the first battle to victory, later scenarios, and endings were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening sequence, start menu, Luoyang prologue, Chenliu camp, item shop purchase, officer status card, Hard Disk save slots, Sishui Gate tactical battle objectives/roster/unit panel/menu, cold-reboot reload, clean quit confirmation, and FM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): start, new game, save with remote input, full reset, and reload of the save.

## Apply the patch

1. Start with an untouched copy of `Sangokushi Eiketsuden.hdi` from `Sangokushi Eiketsuden [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Sangokushi Eiketsuden (English).ips`](Sangokushi%20Eiketsuden%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `f13152a82c34c77db515b182fa41a373a107f7295e0ded1a050171d1b2bd06a9` |
| English | `4daec09e1fc65eeb3e2cd01bf70bcd04cb97231765bdceda8cb108b88f57833d` |
| Patch | `3be7b999d1a6e9f45017985bb9175f84f3262226d1a0df5e93fb5e9f016b1e0f` |
