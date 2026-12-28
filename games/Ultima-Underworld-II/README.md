# Ultima Underworld II: Labyrinth of Worlds

Electronic Arts Victor / LookingGlass Technologies / Origin Systems, 1994 (PC-9801 / PC-9821).

![Conversation with Lord British in Castle Britannia in English](Dialogue.png)

![Castle Britannia 3D view with character stats and status messages in English](Castle.png)

![Character creation summary screen in English](Character.png)

![Title screen](Title.png)

## What is translated

- `UW2/DATA/JSTRINGS.PAK`: All `9,260` Japanese strings across all `127` XOR-encoded blocks — NPC conversations across Castle Britannia and all alternate worlds, dialogue choices, items, creatures, spells, mantras, books, scrolls, wall plaques, balanced cutscene subtitles, compass/status/look descriptions, and system prompts, preserving all control codes and conversation variables.
- `UW2/UW2.EXE` & `UW2/F.COM`: All `28` 16-bit `DX386` DOS-extender messages, all `89` 32-bit Phar Lap `MP` strings, all `7` Watcom C inlined fixed-length string copies, `F.COM` video messages, and pending-newline-aware space word wrapping so conversations, books, and scrolls wrap cleanly between words.
- The PC-98 release retains the original English artwork screens and UI sheets, so no graphics were modified.

## Extra changes

- **Memory manager (`CONFIG.SYS`):** Disabled `VEM486.EXE /U` (under which `DX386` refuses to start in V86 mode) and enabled the on-disk `DEVICE=A:\DOS\HIMEM.SYS /TESTMEM:OFF`.
- **Auto-launch (`AUTOEXEC.BAT`):** Launches `A:\UW2\UW2` automatically at boot.

## Good to know

- **Hardware / Emulator:** Requires 386/486+, 256-color PEGC graphics, mouse, PC-9801-86 sound board, and extended memory up to 64 MB (tested with 13 MB in NP2kai; `DX386` rejects 127 MB extended memory).
- **Controls:** Hold Left Mouse Button in the 3D viewport to walk/turn (or use keyboard movement keys). Select one of the six bottom-right icons (`Fight`, `Use`, `Get`, `Talk`, `Look`, `Options`) and right-click objects/NPCs in the viewport. Press `ESC` on startup to advance to the main menu.
- **Saving & quitting:** Click `Options` -> `Save Game` (Slots 1–4), type a name, and press `RETURN`. Quit via `Options -> Quit Game -> Yes`.

## Testing

Alternate worlds beyond Castle Britannia, combat/spellcasting, typed NPC keyword queries, and the ending were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, opening subtitles, character creation, Castle Britannia bedroom and Throne Room, item inspection, compass status, live NPC conversations (`Lord British`, `Miranda`, `Nelson`, `Dupre`), Save Slot 1, cold-reboot `Journey Onward` reload, clean exit to `A:\UW2>`, and PCM/FM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): opening, live music and digital weapon strokes, save with remote control, full reset, and reload of the saved game.

## Apply the patch

1. Start with an untouched copy of `Ultima Underworld II.hdi` from `Ultima Underworld II [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Ultima Underworld II (English).bps`](Ultima%20Underworld%20II%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `75b59a5a5621f76dcbe99c2c807faa65e414d9fe6f9e5b4ba78c73a69de02180` |
| English | `f81c9cd48699a28baed843b8b0341a2698b7f63bef6326cb68b62e17379d5fa1` |
| Patch | `ad36dfa40e8c1d44824f00f1dee135393983acbaf07f9b861b4d6751ff6e9985` |
