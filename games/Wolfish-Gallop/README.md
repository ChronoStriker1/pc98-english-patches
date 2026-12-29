# Wolfish Gallop: Solomon no Isan

Pandora Box, 1994 (PC-9801 / PC-9821).

![Relocated 10-line character biography in English](Profile.png)

![Live tactical battle menu in English](Battle.png)

![Chapter 1 Duran Dining Hall Council dialogue in English](Dialogue.png)

![World map with widened English location banner](WorldMap.png)

![Re-rendered LZSS scrolling English opening narration](Opening.png)

![Title artwork](Title.png)

## What is translated

- **All `6,729` audited script, UI, database, and profile rows plus all unbanked executable, driver, and opening graphic text across the hard disk image:**
  - **`WOLF\EV\*.EV` (`211` text-bearing event scripts):** All `6,591` script strings across dialogue, narrative/system prompts, location banners, and centered lore cards, with full 16-bit bytecode jump, branch-table, and trigger relocation.
  - **`WOLF\WL.EXE`:** All `101` character names, `181` item names and descriptions, `195` spells/skills, `124` monster names, and `68` system/menu/shop/save/battle UI strings; all `101` character biography profiles relocated to an appended far segment (up to `62` columns × `10` lines) so full English biographies render without truncation; widened `COMMAND`, `Use/Discard`, `Equip/Remove`, and World Map location banner frames and mouse hitboxes.
  - **`WOLF\OPG1.Z`–`OPG5.Z`:** All five 1-bpp LZSS-compressed scrolling opening narration strips re-rendered in centered proportional English serif typography.
  - **Auxiliary programs & drivers:** `WOLF\LD.COM`, `WOLF\WOLFOPEN.EXE`, `WOLF\WOLFEND.EXE`, `WOLF\SDV.COM`, and `WOLF\MSD.COM`. Native English `WOLF\TITLE.Z`, `WOLF\STAFF.Z`, and `WOLF\PANDORA.COM` are preserved untouched.

## Good to know

- **Controls (mouse only):** `WL.EXE` is controlled exclusively with the mouse (arrow keys and numpad do not move the character). Hold the left mouse button to walk on field maps and the World Map; left-click to advance dialogue, interact, and select menu/battle options; right-click during field exploration to open the `COMMAND` menu or cancel/back out of menus.
- **Startup:** Booting drops to `A:\>` after loading `QMOUSE -z`. Run `cd wolf` and then `autoexec` to load the sound/mouse drivers and launch the game.
- **Saving & exiting:** Step onto a glowing blue Save Ring (such as the NW wing of Farlaim Castle 1F in Chapter 1) to save to `Data 1`–`Data 5` (`A:\WOLF\WOLF_001.SV`–`WOLF_005.SV`). `WL.EXE` has no in-game Quit to DOS option — reset or power off after saving completes. On the next boot, clicking the `WL.EXE` title screen opens the `LOAD` menu automatically.
- **Patch format:** Distributed as a BPS patch because the 20 MB HDI exceeds the 16 MB IPS offset limit.

## Testing

The remainder of Chapter 1 after Canal Village, Chapters 2 through the ending (`WOLFEND.EXE`), save slots 3–5, and MIDI modes were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: full DOS driver boot, localized LZSS scrolling opening (`OPG1.Z`–`OPG5.Z`), title, Prologue (Mt. Tingley, Silver Dragon Shrine, `COMMAND` menu, relocated 10-line Shelstein profile, Foxole Item Shop/Bar/Fortune-Teller/Pharos wakeup), Chapter 1 (Duran Dining Council, Farlaim Castle 1F, Save Ring to `Data 1`, Knights recruitment, World Map, live first battle), cold-reboot `Data 1` reload restoring Farlaim Castle 1F and party state, and `PC-9801-86` FM/OPNA audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): opening, title, entire prologue to the Silver Dragon Shrine, `COMMAND` menu, character page with portrait, walking and doors, Farlaim Castle, World Map to Canal Village, first battle and rewards (`200` gold, `100` EXP), save to `Data 2` at the ring and reload after a full restart, and opening/first-room music and tempo parity.

## Apply the patch

1. Start with an untouched copy of `Wolfish Gallop - Solomon no Isan.hdi` from `Wolfish Gallop - Solomon no Isan [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Wolfish Gallop - Solomon no Isan (English).bps`](Wolfish%20Gallop%20-%20Solomon%20no%20Isan%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `a9405ed7b3a6265da33b36dfcd1cbb0957bfec066ca02a468caca1a52958c826` |
| English | `1b7f3ecde4378bce1cfffa602b2a5f60d53af72974bf491f16bb14c72b1b59c1` |
| Patch | `c6c07b9021726603103563e8caa1fe960041c90e407d88d4b96975dc15e2b331` |
