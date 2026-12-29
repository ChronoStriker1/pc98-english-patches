# Dark Seraphim (FD version)

Kure Software Koubou, 1995 (PC-9801 / PC-9821).

![Prologue dialogue in Sodom in English](Dialogue.png)

![Opening illustration and centered English narration](Opening.png)

![Live gameplay in Ouroboros Spring with localized HUD](Gameplay.png)

![Demon Realm overworld map in English](Overworld.png)

![Camp character status screen in English](Status.png)

![Title artwork](Title.png)

## What is translated

- **All `1,841` audited rows plus full-disk UI and script banks across `DARKS\MAIN.EXE`, `DARKS\SERI.DAT`, `DARKS\SERI2.DAT`, `DARKS\OPEN.ASS`, and `DARKS\END.ASS`:** All 1,305 story, cutscene, NPC, shop, and event dialogues (word-wrapped cleanly to 35 columns with dynamically recalculated choice-box hitboxes), all 181 item names and 40-character descriptions, all 100 map names, all 232 character/monster names, all 121 combat speech bubbles, status labels, Start/Options/Camp/Shop/Save/Quit menus, all 21 opening scenes and character bios, and all 7 ending scenes plus credits.
- **Custom 8x16 English font (`DARKS\FONT.CHR`) & engine patches (`DARKS\MAIN.EXE`):** Hand-crafted lowercase `a-z` and punctuation glyphs matching the original uppercase stroke weight and drop shadow, unpacked EXEPACK executable with a dedicated 12 KB segment for expanded item strings, 8x16 half-width rendering for the top bar/popups/save slots, clean ASCII `HH:MM:SS` play-time formatting, `< PAUSED >` indicator, and a >64 KB dialogue seek helper.
- **Artwork:** Audited all 22 `.G` illustrations and `KSKP.CHR` HUD tiles; the `Dark Seraphim` title logo and HUD icons (`PAUSE`, `ON`, `OFF`, `LV`) were already native English.

## Good to know

- **Controls (mouse-driven):** Left-click or hold left-click to select menus, advance dialogue, move the party leader, and toggle HUD icons. Right-click closes menus or cancels target selection.
- **Top HUD bar:** Movement, speed, and auto-attack toggles on the left; Item Bag, Options (`Opt.`), and `PAUSE` (local maps) or Make Camp (overworld) on the right.
- **Saving & quitting:** Exit a local area onto the Demon Realm overworld, click the Camp (Tent) icon at top-right, then click the Save/Quit (Computer) icon at the bottom of the left sidebar. Saves are stored in `DARKS\DKGD.0` (4 slots) and appear directly on the Start Menu (`<Map Name>  HH:MM:SS`). Choose `Quit` -> `OK` from Save/Quit to return cleanly to DOS (`A:\DARKS>`).

## Testing

Towns, shops, later chapters, and the ending were not played through on real hardware. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening sequence and character bios, full prologue in Sodom, Ouroboros Spring gameplay, `Opt.` -> `Windows` toggles, `< PAUSED >`, Demon Realm overworld, Camp (Status, Equip, Roster, Bonus Points, Formation, Save/Quit), cold-reboot save reload restoring exact overworld position, clean exit to DOS, and `PC-9801-86` FM/OPNA audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): opening, prologue, two overworld battles, fights in the Waterfall Cave, save and reload after a full restart, and quit back to the library (the later battles and save beside the town were reached from a save prepared in NP2kai).

## Apply the patch

1. Start with an untouched copy of `Dark Seraphim (FD version).hdi` from `Dark Seraphim (FD version) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Dark Seraphim (FD version) (English).ips`](Dark%20Seraphim%20%28FD%20version%29%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `01768007679b0801bda42839f8241df592a6476315a4f6596e0f636b71e488b4` |
| English | `3d3bdf78d7054a35faedc67ad72bb38134a15ebddb8f28276d52b09d3ab1b7c1` |
| Patch | `f57a60689c6414a1d81a6f99ca2bdb9554468d214d4bcfd84ddd61a8fa08950f` |
