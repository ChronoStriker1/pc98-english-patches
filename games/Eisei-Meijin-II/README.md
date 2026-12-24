# Eisei Meijin II

Konami, 1991 (PC-9801 / PC-9821).

![Shogi board with redrawn English pieces and menus](Gameplay.png)

![Bishop promotion prompt in English](Promotion.png)

![Classic game replay in English](Classic.png)

![Title screen with redrawn brush lettering](Title.png)

## What is translated

- All menus, prompts, messages, warnings, file windows and settings.
- All 80 Japanese button icons (`ICON.BIN`), redrawn in a custom compact font.
- Title screen and sidebar logo (`EISEI MEIJIN II`, preserving Konami's original `II` and copyright notice).
- Move list, last-move indicator, thinking display, printed game records and board rank labels (`1`–`9`).
- All shogi pieces (`KOMA.BIN`), redrawn with both a letter and English name (`K KING`, `R ROOK`/`+R DRAGON`, `B BISHOP`/`+B HORSE`, `G GOLD`, `S SILVER`/`+S`, `N KNIGHT`/`+N`, `L LANCE`/`+L`, `P PAWN`/`+P TOKIN`; both 王 and 玉 render as `K KING`).
- Player names in the 12 classic games and sample game (folder renamed to `CLASSICS` with `SOKO` and `SOKEI`), plus `README.DOC`.

## Other changes

Fixes four bugs present in the original hard-disk release:

- Fixes the opening book path so the opening book loads cleanly at game start.
- Fixes the settings path mismatch so saved settings persist across restarts.
- Fixes a `Divide error` crash when printing a game record without an end move number.
- Moves the 500-move save notice onto its own line so it is not hidden behind the file window title.

## Good to know

- Mouse-driven: click buttons or click a piece and its destination square (`Press Trigger` means click). Sente moves first (bottom) and Gote second (top).
- Saved games (`.KIF`) and boards (`.BAN`) stay format-compatible with the Japanese original; no test saves remain on the patched disk.
- `Write to a file` under Printer appends the game record to `A:\KIFU`.
- MS-DOS and its drivers remain in Japanese.

## Testing

No long game was played through to checkmate during testing. Testing was done in the NP2kai emulator and on a PC-9821Cu10. Sound was not confirmed on physical hardware (the game's only audio is a brief 14 ms move beep, and room noise prevented microphone verification).

- Checked in NP2kai: title, all menus, computer and two-player matches, hints, promotion, captures, drops, illegal moves, take-back, resignation, flipped board, handicaps, board editor, tsume solver, opening book, thinking display, time limits, classic game replays, file windows, printing to `KIFU`, and saving/reloading a `Chrono` vs `CHRON` game, board and settings across a cold restart. Rule warnings and modem/disk errors were checked via memory edits; all 210 program texts were read back from the finished disk.
- Checked on a PC-9821Cu10: direct boot without MS-DOS, two-player match with promotion, capture and drop, two moves against the computer, saving and reloading a game record, board and printer setting across a full reset, and writing `KIFU` without error.
- Not tested: modem play, a physical printer, audio confirmation on physical hardware, or rare modem/start-up/500-move messages on screen (readback-checked only).

## Apply the patch

1. Start with an untouched copy of `Eisei Meijin II.hdi` from `Eisei Meijin II [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Eisei Meijin II (English).ips`](Eisei%20Meijin%20II%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `20f0e240b0c5d59ca887bafdd8626b7681cb8fc942fff40fe99d9ba58e064598` |
| English | `b43ff87b7e94daaf7d5e002f3d68468c052101a132896e8979eee67a2f4df597` |
| Patch | `247050161b2dfa3a15c441fba1c8c4dd20254476d93aa6b1708b15e771b589ff` |
