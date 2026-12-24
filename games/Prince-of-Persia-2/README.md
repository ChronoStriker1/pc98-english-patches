# Prince of Persia 2: The Shadow and the Flame

Broderbund Software / Interprog.

![Opening story caption in English](Story.png)

![Level 1 rooftop sword combat](Gameplay.png)

![Title screen](Title.png)

## What is translated

- All 74 story captions across the introduction, inter-level scenes and ending.
- All menus and dialogs: main menu, options, save/load, name entry (with full upper/lowercase English letters), fastest times, replays and quit dialogs.
- In-game messages (`Minutes left`, `Game paused`, `Press a key`), error messages, `INSTALL.EXE` and graphics driver messages (`GAINIT.EXE`, `PWINIT.EXE`).

This is a translation of the Japanese PC-98 script rather than a copy of the US DOS text. The title, opening credits and `The End` were already in English.

## Good to know

- Configured for PC-9821 256-color graphics and PC-9801-86 sound, requiring more than 3 MB of extended memory (set 7 MB+ in NP2kai).
- Arrow keys move/navigate, `Return` confirms, `F1` opens the game menu (save, fastest times, speed, quit), `Esc` pauses or skips cutscenes.
- Uses BPS because the HDI is 31 MB. MS-DOS and its memory manager remain in Japanese.

## Testing

This game has not been played from start to finish. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: intro, main menu, name entry, options, level 1 combat, pause, saving, fastest-time replay, cold-restart reload and continuation on level 2; levels 2–14, all story scenes, ending, installer and error messages verified on test copies.
- Checked on a PC-9821Cu10: saved, cold-reset and reloaded cleanly.
- The full campaign was not played through by hand.

## Apply the patch

1. Start with an untouched copy of `Prince of Persia 2.hdi` from `Prince of Persia 2 [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Prince of Persia 2 (English).bps`](Prince%20of%20Persia%202%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (31,177,216 bytes) | `52d56d48ef8800b4a54eabf3a734eeae5367d1a306185930735545d9167633c9` |
| English v1 | `44a1c2e45a5373bc077356c4cc9c05e37b9a5ef57a6ab706021bc5e949d63470` |
| Patch | `710091a204ff02449266b772a8ff5a32f6e9208b6fb257febf7158d978007eae` |
