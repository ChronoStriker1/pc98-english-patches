# Eisei Meijin III

Konami, 1992.

![A classic shogi game in English](Gameplay.png)

![Main menu in English](Menu.png)

![Redrawn English title screen](Title.png)

## What is translated

- All menus, prompts, warnings, file windows, settings and error messages.
- All Japanese button pictures, redrawn in a matching small font.
- The drawn title and board logo (`EISEI MEIJIN III`), keeping the original `III`, Konami logo and copyright line.
- The move list, last move, thinking display and printed game records.
- The board rank labels (`1`–`9`) and the player names in the 12 classic games (Ohashi Soko, Ohashi Sokei and Honinbo Sansa, under `CLASSICS\SOKO` and `CLASSICS\SOKEI`).

The wooden shogi pieces keep their traditional kanji (`王将`/`玉将` King, `飛車` Rook, `角行` Bishop, `金将` Gold, `銀将` Silver, `桂馬` Knight, `香車` Lance, `歩兵` Pawn).

## Good to know

- **Original-disk fixes included:** fixes the opening-book lookup path on this hard-disk image, fixes an out-of-range record print crash past the last move, and gives the 500-move save notice its own visible line.
- Mouse-driven: click a piece and its destination square, or click a captured piece beside the board to drop it. `Press Trigger` is the game's original English for clicking the mouse button.
- Move notation uses file then rank (`P-76 (77)` moves a pawn from 77 to 76; `+` promotes; `*` drops).
- Saved games (`.KIF`) and boards (`.BAN`) stay compatible with the Japanese version.
- MS-DOS, its drivers and extra DOS tools remain in Japanese.

## Testing

Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, all menus, computer and two-player games, hints, promotion, drops, take-backs, handicaps, board editing, tsume solving, checkmate, resigning, opening books, thinking display, `Think Ahead`, classic games, file windows, printing to file (`KIFU`), and cold-restart save/reload. Modem and disk error prompts were verified via memory writes; `Best sequence` was verified by readback only. All 190 program texts were read back from the patched image.
- Checked on a PC-9821Cu10: saved a game record, cold-reset and reloaded with the same moves.
- Not tested: sound, a physical printer or modem play.

## Apply the patch

1. Start with an untouched copy of `Eisei Meijin III.hdi` from `Eisei Meijin III [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Eisei Meijin III (English).ips`](Eisei%20Meijin%20III%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `4c7b0c2b242f9e2d05a3329dfe0de1fcdf874688c24952f6ad128ddd68516fd6` |
| English | `4f0455d367f535d985bcbe1cc6fbd632d80d1b4bffea1602bccb5aa9e0249f83` |
| Patch | `156a82626ce003775d151669e8e8a7ef75ca2fa5ad7fcb561bb3673ec47b22e3` |
