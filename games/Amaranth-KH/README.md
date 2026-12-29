# Amaranth KH

Fuga System, 1995 (PC-9801 / PC-9821).

![Battle preparation screen with Victory and Defeat Conditions in English](Preparation.png)

![In-battle portrait dialogue in English](Dialogue.png)

![Tactical map and Commander Action Menu in English](Gameplay.png)

![Tactical map Main Menu in English](MainMenu.png)

![Episode 1 tactical map restored after cold reboot](Reloaded.png)

![Title menu in English](Title.png)

## What is translated

- **All `1,825` audited rows plus full-disk extras across `AMYA.EXE`, `KH_INIT.EXE`, `KH.EXE`, `FGTTL.CMD`, `KHEND.CMD`, `STAGE00.BND`–`STAGE22.BND`, `STAGE99.BND`, `README.DOC`, and `SPELL.TXT`:** Setup launcher, prologue (`Der Prolog`), all stage cutscenes and in-battle event dialogue, all 46 Victory/Defeat condition strings (cleanly wrapped with 4-line tightened defeat texts for Stages 4, 12, and 16), unit and commander names, terrain/combat/menu labels, spell reference (with all 11 `Effect:` labels preserved), and the complete ending (`KHEND.CMD` palace 6-line pagination and 14-line farewell scroll with restored original palette).
- **Engine & UI localization (`AMYA.EXE`):** Unpacked Fuga SLR Stage 1/2 executable with relocated far-pointer unit/commander tables, ASCII drive-letter support, native auto-pagination hooks for battle dialogue and cutscenes, and all 5 embedded `FGC` UI panels localized in place.
- **Localized graphics (`OPEN.CGA`, `END_.CGA`, `EPS*.CGA`):** Opening banner and all 6 scrolling prologue slides, all ending story slides, all 5 episode location/intertitle cards, and the Episode 17 companion-selection dialog.

## Good to know

- **Sound setup:** In `KH_INIT.EXE`, choose `FM` (`PC-9801-86` / OPNA) or `GS` (with a Roland MIDI interface), then click `Go!`.
- **Opening sequence:** The opening crawl takes about 80 seconds and cannot be skipped.
- **Controls:** `ACTION` on the battle preparation screen and `Battle!` require the mouse. On the tactical map, right-click or press `Esc` to open the menu (`Save`, `End Turn`, `Quit Game`, `Victory Condition`, `System Settings`, etc.).
- **Exiting:** Selecting `end the game` displays a small closing logo that waits for one more click or keypress before returning to DOS.
- **Save dates:** Per the original game's date formatting, the save list displays year 2026 as `126`.

## Testing

Winning a battle, later episodes (Episodes 2–22 and 99), sorcery, the ending, Roland GS MIDI, and physical mouse/keyboard were not played through on real hardware (the entire ending and battle preparation screens for Stages 1, 4, 7, 12, and 16 were verified in NP2kai via scene/stage tests). Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: sound setup (`KH_INIT.EXE`), full opening crawl, title menu, Episode 0 prologue and `Posse Supply Base` card, Stage 1 cutscene, fixed Battle Preparation screen, in-battle portrait dialogue with auto-pagination, Commander Action Menu, Sorcery `SPELL LIST`, movement, Main Menu, System Settings, save, cold-reboot reload restoring exact map position, clean exit to DOS, full `KHEND.CMD` palace and farewell ending scenes (via throwaway scene test), and `PC-9801-86` FM/OPNA audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released v2 HDI): sound choice, opening, title, prologue, preparation screen, first battle to turn 3 with movement, enemy attack, and counterattack, save in slot 6, reload after a full reset, `end the game` clean return to the library twice, and matching FM music.

## Apply the patch

1. Start with an untouched copy of `Amaranth KH.hdi` from `Amaranth KH [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Amaranth KH (English).ips`](Amaranth%20KH%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `1c75c2417bb806f3f54db8e113ee16e09aa0dbdee8d048454d18892d06a66f4c` |
| English | `de3bc6b5ac4c1ef0d81b094fb7de007ebcf372c32a0a9892be1886684d5d849a` |
| Patch | `84c4f4ce727e3f1bc343c8befc4b2d88fab64a688dc8dbcd14ce81907ceea582` |
