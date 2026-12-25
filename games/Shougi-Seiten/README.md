# Shougi Seiten

Home Data, 1992 (PC-9801).

![Live shogi match with Western move record in English](Gameplay.png)

![Tsume-shogi puzzle with translated hint](Tsume.png)

![Game settings menu in English](Settings.png)

![Quit prompt with redrawn Yes and No buttons](Quit.png)

![Main menu in English](Title.png)

## What is translated

- `SEITEN\SHOGI.EXE` (LZEXE 0.91 unpacked): all main menu pages, game settings, live match UI, game submenu, Board Edit, Joseki menus, Board/Piece themes, Tsume-shogi menus, result/status prompts, and Western shogi move notation (`76P`, `34P`, etc.).
- `SEITEN\HINT.TXT`: all 365 Tsume-shogi hints translated and word-wrapped to 12-character lines.
- Menu panel graphics and gaiji font (`SEITEN\MENU2.CGX`–`MENU4.CGX`, `MENU6.CGX`–`MENU15.CGX`, `SEITEN\USKCG16.SYS`): all 24 menu panel labels redrawn in matching 16-color bevel frames, plus redrawn `Yes`/`No` confirmation pill buttons.
- Installer and boot loader (`SEITEN\INSTALL.EXE` unpacked, `SEITEN\BOOT.COM`).

## Good to know

- **Extra change (Tsume-shogi HD repack fix):** On the original HD image, all 365 Tsume-shogi `.TSG` files were concatenated into one flat file (`SEITEN\TSUME`) instead of a `SEITEN\TSUME\` directory, causing `Quiz(No. 1)` to fail and bounce back to the menu. The patch adds a 161-byte fallback loader in `SHOGI.EXE` so all 365 Tsume puzzles and translated hints load directly from `SEITEN\TSUME` without adding or removing files.
- Controls: mouse-driven (`SEITEN\MOUSE.SYS`); right-click during a match for `Game submenu`. To save a game record, use `File` -> `SAVE` -> `NEW FILE`, type a DOS filename, and click `Go` -> `Yes`.
- Traditional calligraphy kanji on the board pieces (`KOMA.*`), the promotion seal (`NARI.CGX`), and the bilingual `SHOGI SEITEN` / `将棋聖天` header remain in their original artwork.
- MS-DOS 6.20 and `VEM486.EXE` remain in Japanese.

## Testing

A full match or all 365 Tsume puzzles were not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: main menu pages 1 and 2, Tsume-shogi Q.1 with translated hint, Board/Piece themes, Joseki menu, Quit prompt (`Yes`/`No`), Board Edit, Settings, live 4-move match with Western move record, `Game submenu`, flipped board, saving a `.KIF` file, resign result, and cold-restart reload into `Replay`.
- Checked on a PC-9821Cu10: started, played, saved, rebooted across a full reset, and loaded the saved game record. Sound was not confirmed on the Cu10 (volume was down).
- Not tested in live play: `INSTALL.EXE`, `BOOT.COM`, Tsume solver mode, puzzles Q.2–Q.365, Joseki editing, promotion popup, checkmate completion, or disk-error dialogs.

## Apply the patch

1. Start with an untouched copy of `Shougi Seiten.hdi` from `Shougi Seiten [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Shougi Seiten (English).ips`](Shougi%20Seiten%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `3aef86c7d4dff56538f04d5d76d8613eda0b6df5bc008bc4db3179556ee57248` |
| English | `1046dfda7aed53d578ce662f99f2b3531437bbe5c03cde6231c9b9e54f44f947` |
| Patch | `1d4a1de295dba81402dd1aeedf82e48d3761241c5bd4c1c1e5d51a2f7240cc0e` |
