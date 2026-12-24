# Shougi Saikyou

Magical Company, 1995.

![A shogi game in English](Gameplay.png)

![Main menu in English](Menu.png)

![Title screen in English](Title.png)

## What is translated

- Every menu, window, button, prompt, status line, error message, move list and file list, rendered in a new proportional font.
- Title logo, copyright line, board side logo, rank labels (`1`–`9`), small move-list buttons and helper programs (`INSTALL`, `SAIMEMCK`).

Pieces keep their traditional kanji (`Settings` offers both standard two-character `Eimei` pieces and simplified `One Kanji` pieces). Moves use English algebraic notation (e.g. `P-76 (77)`, `B-22+ (88)`, `B*55`).

## Good to know

- Play with a mouse. Click a piece, then its destination square; click a captured piece on the stand to drop it.
- Record files (`.KIF`) remain compatible with the Japanese version.
- `SAI.EXE` and `INSTALL.EXE` are uncompressed by the patch. MS-DOS and its drivers remain in Japanese.

## Testing

Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, main menu, settings, games at levels 1, 2 and 8, captures, promotion, drops, board rotation, resignation, checkmate, 104-move record, handicap, board setup, tsume solver, record save/load/delete and cold-restart reload.
- Checked on a PC-9821Cu10: saved, cold-reset and reloaded cleanly.
- Printing and a full floppy installation were not tested.

## Apply the patch

1. Start with an untouched copy of `Shougi Saikyou.hdi` from `Shougi Saikyou [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Shougi Saikyou (English).ips`](Shougi%20Saikyou%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `86025ae0ea35368bcd26c64a432fa856c10b5d9efdcc8c07512653413d0c77b6` |
| English v1 | `dfa165d0421910f5e6b3fe500503c45dd2d5d1f25c84a7637945706ace248ce5` |
| Patch | `b4941e540127a5aade2466ceee98d8a7b58846de9d6ddd6f8470e1fd126f683a` |
