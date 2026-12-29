# Brandish Renewal (FD version)

Nihon Falcom, 1995 (PC-9801 / PC-9821).

![Opening story crawl over Vittles castle in English](Opening.png)

![Ruins Area 1 dungeon exploration and chest loot in English](Dungeon.png)

![Item Information popup in English](ItemInfo.png)

![In-game Utility menu in English](Utility.png)

![Ruins Area 1 state restored after cold reboot](Reloaded.png)

![Title launcher menu in English](Title.png)

## What is translated

- **All `795` audited rows plus full-disk extras (`58` targets / `2,144` patched locations) across `BR1INST.EXE`, `BIOS.SYS`, `UTY.BZH`, `BR1.BZH`, `BR1.SAV`, `TALK01.BZH`, and all `M_BACK*.SIN` floor/event overlays:** Launcher menus, Display/Sound/HDD utility screens, opening story crawl (`M_BACK36.SIN`), dungeon area names, items, spells, monster names, NPC/shop/casino dialogues, Dela ending (`M_BACK34.SIN`), staff credits & clear statistics (`M_BACK35.SIN`), and all 7 completion-screen sprites in `B_GRPH79.BZH`.
- **Opening story renderer & formatting fixes (v2):** Patched `M_BACK36.SIN` (`0x5BC..0x5F0`) to draw half-width ASCII characters from kanji row `29h` with space-padded line timing so all 25 English story lines scroll cleanly over the opening illustrations; preserved exact trailing-address alignment on `@`-placeholder strings in `UTY.BZH` (save-copy slot numbers), `BR1.BZH` (shop buy/sell prices), and `M_BACK35.SIN` (clear statistics).
- **Hard-disk boot fix (`BR1.BZH[seg0]@0x563c`):** Added a single-byte `RET` (`0xC3`) so the `[uncracked]` FD hard-disk image starts directly from HDD without asking for a physical Disk 2 floppy.

## Good to know

- **Controls:** Mouse-driven launcher and dungeon interface (left-click to interact/confirm, right-click to cancel). Save and Quit confirmation prompts require the mouse.
- **Opening sequence:** Choosing **BR1 Opening** plays the ~4-minute story sequence; it cannot be skipped, and the final illustration waits for a mouse click to return to the title menu.
- **Memory & sound:** Runs under MS-DOS 6.20 without XMS or EMS; `PC-9801-86` FM/OPNA audio verified.

## Testing

Combat, shops and their prices in live gameplay, later floors, physical mouse/keyboard, and reaching the ending through normal play were not played through on real hardware (ending dialogue, credits, and statistics were verified in NP2kai via scene test, and shop-price string alignment was verified in code). Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: full opening story crawl across all three illustrations, launcher & Disk Utility (`Copy [1] -> [2].`), `RUINS AREA1` dungeon start, `ITEM INFORMATION`, `REST` (`1/20 -> 20/20`), chest examine & loot, `UTILITY` menu, save, DOS exit, cold-reboot reload restoring exact dungeon state, and `PC-9801-86` opening FM/OPNA audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released v2 HDI): title menu with music, full ~4-minute English opening crawl and click back to menu, `BR1 Start`, `REST` (`1 -> 20`), walking, chest (`Got 300 GOLD.`), save, reload after a full reset, copy screen with exact slot numbers, and both exit paths (`Quit` and `END`).

## Apply the patch

1. Start with an untouched copy of `Brandish Renewal (FD version) [uncracked].hdi` from `Brandish Renewal (FD version) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Brandish Renewal (FD version) (English).ips`](Brandish%20Renewal%20%28FD%20version%29%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `0669f252a0e14bcf0634b4ea6b87ee07ab56df981495cfc6e36997745ffef309` |
| English | `03e7409b2322aceb217b4f5a8078440a025b713305a4c5083b24e66e575b7d2f` |
| Patch | `6c8332a0e9acda59c01fa88f0ed3d221f1de8ad9d773d1be4a6427155e0da797` |
