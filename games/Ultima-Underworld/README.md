# Ultima Underworld: The Stygian Abyss

Electronic Arts Victor / Blue Sky Productions / Origin Systems, 1993 (PC-9801 / PC-9821).

![NPC conversation with Bragit with space-aware English word wrapping](Dialogue.png)

![First-person 3D dungeon view on Level 1 of the Stygian Abyss](Dungeon.png)

![Character creation summary screen in English](Character.png)

![Title screen](Title.png)

## What is translated

- `UW/DATA/JSTRINGS.PAK`: All `6,518` strings across all `117` XOR-encoded blocks — NPC conversations, dialogue choices, items, creatures, spells, mantras, books, scrolls, wall plaques, intro/ending subtitles, character creation, options, and combat/status messages, preserving all control codes and conversation variables.
- `UW/UW.EXE`: All `27` 16-bit `DX386` DOS-extender messages and all `60` 32-bit Phar Lap `MP` strings, fixed Watcom C inlined `"Your "` / `"You read "` copies, and added space-aware English word wrapping so conversations, books, and scrolls wrap cleanly between words.
- The PC-98 release retains the original English artwork screens and UI sheets, so no graphics were modified.

## Extra changes

- **Memory manager (`CONFIG.SYS`):** Disabled `VEM486.EXE /U` (under which `DX386` refuses to start in V86 mode) and enabled the on-disk `DEVICE=A:\DOS\HIMEM.SYS /TESTMEM:OFF`.
- **Auto-launch (`AUTOEXEC.BAT`):** Launches `A:\UW\UW` automatically at boot.

## Good to know

- **Hardware / Emulator:** Requires 386/486+, 256-color PEGC graphics, mouse, PC-9801-86 sound board, and extended memory up to 64 MB (tested with 13 MB in NP2kai; `DX386 v1.00` rejects 127 MB extended memory).
- **Controls:** Hold Left Mouse Button in the 3D viewport to walk/turn (or use keyboard movement keys). Select one of the six left-hand icons (`Options`, `Talk`, `Get`, `Look`, `Fight`, `Use`) and right-click objects/NPCs in the viewport. Press `ESC` on startup to advance to the main menu.
- **Saving & quitting:** Click `Options` (top-left icon) -> `Save Game` (Slots I–IV), type a name, and press `RETURN`. Quit via `Options -> Quit Game -> Yes`.

## Testing

Deeper Abyss levels (Levels 2–8), spellcasting in combat, typed NPC keyword queries, and the ending were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, opening subtitles, character creation, Level 1 dungeon movement, inventory/torch/food/compass/automap, live NPC conversations (`Bragit`, `Gulik`), Save Slot I, cold-reboot `Journey Onward` reload, clean exit to `A:\UW>`, and PCM/FM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): start with live music, save with remote control, full reset, and reload of the saved game.

## Apply the patch

1. Start with an untouched copy of `Ultima Underworld.hdi` from `Ultima Underworld [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Ultima Underworld (English).bps`](Ultima%20Underworld%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `3e015de141f2668865597afcdca114dcbea94400fc54726e8bc9b6de92190016` |
| English | `8910f9f41ab6cd2b36216710f8092328a9ae5417436cba6591c70b806fe65791` |
| Patch | `973df0aef887df1f8ab981272070433b25b6cc1c995c8aab6a08d78069fc9f9d` |
