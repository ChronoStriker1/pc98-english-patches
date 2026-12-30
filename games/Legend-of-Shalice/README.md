# Legend of Shalice

MAXIMA, 1993 (PC-9801 / PC-9821).

![Lady Kashi quest briefing dialogue in English](Dialogue.png)

![Overworld battle with localized Fine status badges and command menu](Battle.png)

![Centered Found Saint's Robe battle reward window](Victory.png)

![Scrolling Sell Items shop list cleanly aligned in English](Shop.png)

![Character status screen for Ojiro in English](Status.png)

![Title screen with New Game and save slots in English](Title.png)

## What is translated

- **Main executables and loader (`SHALICE/S_OPEN.EXE`, `SHALICE/S_SYA.EXE`, `SHALICE/HDSTL.EXE`, `SHALICE/S_MAIN.COM`):**
  - Unpacks Microsoft EXEPACK from all three executables with clean DGROUP string pools and verified MZ relocation entries (restoring native centered battle/reward/level/spell windows).
  - Hooks the planar graphics blitter to render crisp PC-98 CG-ROM 8×16 ANK glyphs across all 4 VRAM planes, fits weapon proficiencies into a clean 4×2 grid, pads paired battle command slots (`Fight`/`Special`, `Defend`/`Back`, `Item`/`Flee`, `Magic`/`Advance`) and all 16-column scrolling item/weapon/armor/spell/monster tables so redraws never leave trailing letters, aligns `MAGIC` party status and `STATUS` magic types (`Cu Hl`), localizes the embedded battle `Miss` graphic, and translates `HDSTL.EXE` and `S_MAIN.COM`.
- **Party rosters and all 82 story/town/dungeon scripts (`SHALICE/*P.DAT`, `SHALICE/*.S`):**
  - Translates all `138` character names across `C1P.DAT`–`C23P.DAT` and all `82` LZSS-compressed script files (`3,100` script strings) with paragraph-joined 40-column English word wrapping, preserved deliberate line breaks (shops, locked chests, gravestone), and relocated VM jump/call targets.
- **Localized 4-plane graphics (`8` `.DAT` assets):**
  - Redraws all `9` battle status sprites in `BTTWIN.DAT` (`P`, `?`, heart, `Z`, `X`, `Fine`, `Stone`, `KO`, `Rage`), `STATUS.DAT`, `WAPON.DAT`, `TIZU0.DAT`, `MO01.DAT`, `LASTMOJI.DAT`, `END2.DAT` (`14` staff credit cards), and `LASTSCL.DAT` (scrolling `Special Thanks` list). All native English graphic assets are preserved untouched.

## Good to know

- **Controls:** Supports keyboard and mouse (`QMOUSE`):
  - **Movement:** Numpad (`8` Up, `4` Left, `6` Right, `2` Down).
  - **Confirm / Talk / Doors / Advance:** `Space` (on the Title Screen and Save/Load menus, press `Space` once to mark `ok` and again to confirm).
  - **Main Menu / Cancel / Battle Command Page Toggle:** `ESC` opens the top icon bar (`WEAPON`, `ITEM`, `MAGIC`, `STATUS`, `SYSTEM`, `LOAD`, `SAVE`) and toggles Page 0 / Page 1 in battle.
  - **Saving & Quitting:** `SAVE` is enabled on the **Overworld**. Open `ESC` → `SYSTEM` → `Quit Game`, confirm, and press `ESC` at the quit prompt to return cleanly to DOS.

## Testing

A full playthrough from start to finish, the weapon/armor/shield shops (which share the item shop windows), most spells, and the `HDSTL.EXE` installer were not played through. Later chapters and the ending sequence were tested directly via chapter test disks. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening, title, village, dialogue wrapping, all changed script strings, live battle with `Miss`, `Fine`, `KO`, centered battle/reward/spell windows, scrolling 30-item shop/inventory lists, full ending (`LASTMOJI.DAT`, `END2.DAT`, `LASTSCL.DAT`, `THE END`), saving, cold-boot reload, v1 save compatibility, and `PC-9801-86` FM/OPNA audio parity against the original disk image.
- Checked on a PC-9821Cu10 (using the exact released v3 HDI): opening, title, prologue, village, party window, status page, `SYSTEM`, two battles with `Miss`, `KO`, centered messages and defeat, loading a v1 save, saving to `Data 4`, clean quit, full restart, and loading `Data 4`.

## Apply the patch

1. Start with an untouched copy of `Legend of Shalice.hdi` from `Legend of Shalice [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Legend-of-Shalice-EN-v3.ips`](Legend-of-Shalice-EN-v3.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `f004b8909abcafea99de39c08abe1e32ca73dd99704fff296722dbf2217b74d3` |
| English | `c7d38715f003331aef96052c05c48e20f57205c09b5221e6a82d2eb8f020fe79` |
| Patch | `806fb588baf65a60075130e55dc9156fb8f0d0368f5701c8cf1757e0d8036fe0` |
