# Kagayake! Kirakira Senshi Risky Jewel

Gadget Company / Natsume, 1994 (PC-9801 / PC-9821).

![Card battle screen with AT, DF, and HP cards in English](Battle.png)

![Classroom dialogue and localized chalkboard in English](Dialogue.png)

![Classroom command menu in English](Classroom.png)

![School hallway with localized Student Office sign in English](Hallway.png)

![Localized title screen](Title.png)

## What is translated

- **All `10` scenario and credits scripts (`RISKY/RJ_*.SRX`):** Full English dialogue, command menus, choices, intertitles, prompts, and credits, with relocated jumps/switch tables, widened menu backing buffers, native 8×16 font word-wrapping, and the v2 fix replacing the `$` currency symbol (`0x24` text-end control byte) in `RJ_03.SRX` so the opening Hanatsubaki Konzern scene pauses and plays music cleanly.
- **All `15` card battle files (`CB_01.DAT`–`CB_14.DAT`, `CB_05A.DAT`):** Localized fighter names, `AT`/`DF`/`HP` card badges, and 53-column battle narration.
- **Graphics & prompts:** Localized disk/error prompts and `13` graphics including the title screen, classroom chalkboard, school signs (`STUDENT OFFICE`), door sign, and lantern.

## Extra changes

- **Repaired corrupted `RJ_07.SRX` segment:** The original HD image contains a damaged `1,112`-byte span in `RJ_07.SRX` after Ruby crashes into Disco Galilei; this patch restores that segment from floppy Disk A before localizing it (the IPS patch still targets the untouched original `[HD]` image directly).

## Good to know

- **Controls:** **Mouse only** (`QMOUSE` / `MSZ`). Move the pointer to highlight options, Left Click to select, play cards, or advance dialogue, and Right Click to advance dialogue waits (arrow keys, Enter, and Space do not control menus). During card battles, the pointer stays confined inside the card area.
- **Opening:** After selecting `New Game`, the opening cutscene runs nearly five minutes and cannot be skipped.
- **Saving & loading:** Select `Save` from the classroom command menu (`File 0`–`File 2`, stored in `A:\RISKY\SAVE0.DAT`–`SAVE2.DAT`) and wait for `Game saved.` before resetting or powering off (the game has no Quit to DOS menu option). Use `Continue` on the title menu to reload.
- **Sound & memory:** Boots MS-DOS with `VEM486`, `QMOUSE`, `PMD` (FM music), `SSPD` (PCM), and `MSZ` (recommended: 13 MB extended memory, PC-9801-86 sound board).

## Testing

Later chapters, finishing battles, endings, and floppy swapping were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: full opening cutscene (verifying v2 merger/sales lines and continuous audio through the title fade), title menu, classroom, hallway, first card battle, saving to `File 0`, and cold-reboot `Continue` reload.
- Checked on a PC-9821Cu10 (using the exact files of the released v2 HDI): passed on physical hardware.

## Apply the patch

1. Start with an untouched copy of `Kagayake! Kirakira Senshi Risky Jewel.hdi` from `Kagayake! Kirakira Senshi Risky Jewel [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Kagayake! Kirakira Senshi Risky Jewel (English).ips`](Kagayake%21%20Kirakira%20Senshi%20Risky%20Jewel%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `c0248f4f5db2c5ace2e889d425dc3c2269b1916cfdda3fcd6e8eb6964faa174e` |
| English v2 | `325039a278dcf0b54c635699be8d7af89a94c6d892d178a64f93a822f5af15b6` |
| Patch | `b382154fcdcec5b9e9937bb48bf9dc051171b369cae1e82df0d42d29394f8bc1` |
