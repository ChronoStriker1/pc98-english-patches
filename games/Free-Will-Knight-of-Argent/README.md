# Free Will: Knight of Argent

Kinpu / Kurin (KINPU), 1993 (PC-9801 / PC-9821).

![Opening dialogue in Daido's Tower in English](Dialogue.png)

![NPC dialogue menu in English](Menu.png)

![Character status screen in English](Status.png)

![Title screen in English](Title.png)

## What is translated

- All 50 event and story scripts (`*.EVE`), `MESSAGE.MES`, and `MONSTER.DAT`.
- All four unpacked executables (`SHELL.EXE`, `TITLE.EXE`, `FREEWILL.EXE`, `FMT.EXE`) plus `OP.EXE`, `LOGO.EXE`, `KBDDRV.COM`, and `BGM.COM`, covering menus, status and equipment sheets, personnel, items, spells, combat text, and system prompts.
- Localized `KINPU / KURIN` opening logo, `Free will - Knight of Argent` title screen, and status/menu graphics.

## Extra changes

- **Standalone hard-disk boot (`AUTOEXEC.BAT`, `SHELL.EXE`, `FREEWILL.EXE`):** Added `\TONE.DAT` (FM voice bank from the companion boot disk) and virgin `FREEWILL\FREEWILL.DAT` / `FREEWILL\USER0000.DAT`, patched `SHELL.EXE` to accept fixed-disk saves, bypassed the floppy track-4 copy-protection check in `FREEWILL.EXE`, and added a clean `ESC` quit hook on the title screen that unloads `BGM.COM` and `KBDDRV.COM` cleanly to DOS.

## Good to know

- **Controls:** Keyboard only (no mouse input). Arrow keys or numpad `8`/`2`/`4`/`6` to move and navigate menus; `Enter` (`Return`) to start, open Camp, or confirm; `Space` to advance dialogue or cancel; `ESC` to cancel/close menus in-game or quit cleanly from the title screen. Title shortcuts: `Enter` starts, `O` plays the opening, `U` opens the User Disk Creator.
- **PC-9821 YMF288 sound note:** The original `KBDDRV.COM` reads the joystick port through sound-chip register `0Eh` without setting the port to input. On a real PC-9821 equipped with a YMF288 (which has no joystick port and returns `8Fh`), the game can see a stuck button press. In `KBDDRV.COM` at file offset `0x50`, changing `a0 04` to `0c 00` avoids that hardware quirk on YMF288 machines.
- **Saving:** Camp (`Enter`) -> `Operate` -> `System` -> `Save` -> `Disk Save` (slots `1`–`99`), then `Execute`.

## Testing

Overworld travel, towns, shops, inns, live combat encounters, later chapters, endings, and interactive `FMT.EXE` disk creation were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening logo, title screen, Daido's Tower dialogue and NPC menu, map movement, Camp menus (`Character Info`, `Personnel`, `General Info`), Save Slot 1, cold-reboot Load Slot 1 restoring the exact moved position, clean title `ESC` exit to DOS, and FM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI, with the `KBDDRV.COM` YMF288 joystick-port workaround applied by the launcher): start, new game, save with remote input, full reset, and reload of the save.

## Apply the patch

1. Start with an untouched copy of `Free Will - Knight of Argent.hdi` from `Free Will - Knight of Argent [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Free Will - Knight of Argent (English).ips`](Free%20Will%20-%20Knight%20of%20Argent%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `5a109da480859a9dd3d6b74a27d9cf71a5bef67ea39e6807fb5869ae5a1d715a` |
| English | `f77a7c8ea8ee620ee88b1cef296c27aedf04776901596648aebe4411160195cf` |
| Patch | `880258cfcfd534687ec8217c8c85e533d4187c7d81090c9065c3381f202125e2` |
