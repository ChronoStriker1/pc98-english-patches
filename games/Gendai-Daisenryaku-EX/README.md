# Gendai Daisenryaku EX

SystemSoft, 1991 (PC-9801 / PC-9821).

![Strategic hex battlefield with localized tabs and phase bar](Battlefield.png)

![Animated tank battle screen in English](Battle.png)

![Factory unit production window in English](Production.png)

![Main menu and localized title screen](Title.png)

## What is translated

- The main game, map editor, and utility program: all menus, windows, prompts, messages, and warnings, with narrow English letters fitted to the original UI spaces.
- All unit, weapon, terrain, building, movement, and nation names, plus all 20 maps with their names, descriptions, and nations.
- All drawn UI graphics: title logo, ending screen, left menu tabs, buttons, and right-hand phase bar (`INCOME`, `SUPPLY`, `REFILL`, `ACTION`, `MISSILE`, `BUILD`), plus `SSHDINST.EXE`, `SYSCOPY.EXE`, and `CSHELL.COM`.

## Good to know

- **Controls:** Mouse-driven. Left Click selects; Right Click closes most windows. Click the red arrow on an open left-hand tab to close it before opening another tab.
- **Music & effects:** Music and sound effects are **off by default** (matching the original); switch them on under `Options`.
- **Saving & loading:** Save via `Disk -> Save -> New File -> Ok`. Load via `Game -> Load -> Game Data -> <save> -> Ok`, then click `Start` to resume play.

## Testing

Full multi-turn campaigns across all 20 maps, every unit/weapon pairing, and floppy disk copy/install tools were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, main menu, map selection, options, nation setup, factory production, turn progression, movement, combat, unit list, nation info, saving, cold-reboot reload, map editor tabs, utility windows, clean exit to DOS, and FM audio parity with music/effects enabled.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): start, new game, save with remote control, full reset, and reload of the saved game (music/effects remained at their default off setting).

## Apply the patch

1. Start with an untouched copy of `Gendai Daisenryaku EX.hdi` from `Gendai Daisenryaku EX [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Gendai Daisenryaku EX (English).ips`](Gendai%20Daisenryaku%20EX%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `6d6190101673af97f93d9616fe654fa5f83229b30e7947a98858e7c2f4cbb109` |
| English | `4466714b0fd97d5959c6167fefce4b42427df2db803de13acb4f9565748728ee` |
| Patch | `518c3c6911a9ac610230c81a5111b2b041751ad4c20f55d2f5f5a893d1501f2c` |
