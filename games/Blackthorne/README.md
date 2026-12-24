# Blackthorne

Blizzard Entertainment / Interplay / MicroMouse, 1994.

![Dialogue in English](Dialogue.png)

![Combat gameplay](Gameplay.png)

![Title screen](Title.png)

## What is translated

- Both the 16-color and 256-color versions included on the disk.
- The introduction, inter-level cutscenes, practice stage, all character dialogue and the ending.
- All 10 item names, password/quit messages, error messages and messages of the four sound drivers.

The title screen, menus, options and credits were already in English. Translated dialogue uses normal half-width letters so full lines fit cleanly inside the dialogue box.

## Good to know

- Press `1` at the boot menu for 16-color or `2` for 256-color.
- Keypad `4`/`6` walk (hold `D` to run), `8` talk/climb/dodge/elevator up, `2` elevator down, `S` draw/holster weapon, `F`/`Space` jump or fire, `E` use item, `Esc` exit menu.
- The game uses 4-character level passwords rather than save files; Japanese and English passwords are interchangeable across both color modes.
- Fixes a caption placement bug in the original 256-color ending. MS-DOS remains in Japanese.

## Testing

This game has not been played from start to finish. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai (both 16-color and 256-color): title, options, intro, level 1 combat, practice stage, password save/restore across a cold restart, and all 108 dialogue strings, 10 items and the ending on test copies.
- Checked on a PC-9821Cu10: starts, plays and reacts to input cleanly (the game has no disk saves).
- A full playthrough was not completed.

## Apply the patch

1. Start with an untouched copy of `Blackthorne - Jigoku no Fukushuu.hdi` from `Blackthorne - Jigoku no Fukushuu [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Blackthorne (English).ips`](Blackthorne%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `ab1a774dde8a2f431654280319b6a420f1762b7648a0d7e99607f87ea85a2c91` |
| English v1 | `46579f6f72385f9afbe661c2ae9f11442aee9c1c819c4121627e1e386aa442f5` |
| Patch | `ac36db69bd4fe7e6fcb61972e67894e7e31f2e86bcf39d73fa782b9e76eab7d9` |
