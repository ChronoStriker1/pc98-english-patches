# Kakinoki Shougi

ASCII / Yoshiaki Kakinoki, 1995 (PC-9801 / PC-9821).

![Live shogi game in progress with English pieces, move list, and menus](Board.png)

![Piece promotion dialog in English](Promotion.png)

![Game Settings dialog in English](Settings.png)

![Shogi help topic with Anaguma Castle diagram in English](Help.png)

![Opening board screen in English](Opening.png)

## What is translated

- All six menus, every dialog, prompt, warning, move list, hint, thinking display, and game record window.
- All four shogi piece typefaces in color and monochrome (on the board, in hand, and in the piece box), plus the drawn menu-bar logo, `1`–`9` rank labels, and printer characters.
- All 213 help topics with board diagrams, the 25 checkmate problem (`MATE`) comments, `README.DOC`, and settings names.
- **Original faults fixed:** fixed truncated prompts/clocks/comments under this disk's mouse driver, fixed wrong resigned-winner credit on printed even-game records, fixed missing `min_monol.bmp` reference in `SCREEN.ENV`, and corrected swapped arrow directions and move notation typos (`R-68`, `P-26`/`P-25`) in the help text.

## Good to know

- **Saving & loading:** First end the game or choose `Game -> Suspend`, then `File -> Save...`. Click `File Name`, type up to 8 characters, press `RETURN`, and click `Save`. Saved `.KIF` and `.BOD` files keep the Japanese internal format for compatibility; records from either version load, and the English version restores computer levels cleanly (the Japanese version treats a computer player from an English record as human).
- **Dialogs:** Click the radio circle or checkbox itself rather than the text beside it, as in the original.
- **Pieces:** `K` King, `R` Rook (`+R` Dragon), `B` Bishop (`+B` Horse), `G` Gold, `S` Silver (`+S`), `N` Knight (`+N`), `L` Lance (`+L`), `P` Pawn (`+P` Tokin).
- The game has no title screen or background music (piece placement clicks only). MS-DOS startup lines remain in Japanese.

## Testing

Linked games, a real printer, and winning a full Challenge Game were not tested. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: all menus and settings, human/computer/computer-vs-computer play to resignation, all four piece typefaces, monochrome modes, promotion, drops, handicaps, hints, `MATE` tsume shogi solving, help categories, printing to file, 4-corner mouse reach, piece-click audio parity, saving as `CHRONO.KIF`, quitting to `A:\KSHOGI>`, cold-reboot reload matching pixel for pixel, and resuming/saving again.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): saved a game after two moves, rebooted across a full reset, and reloaded cleanly; monitor colors were clean, piece click sound played, and Exit returned to the launcher.

## Apply the patch

1. Start with an untouched copy of `Kakinoki Shougi.hdi` from `Kakinoki Shougi [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Kakinoki Shougi (English).ips`](Kakinoki%20Shougi%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `330e9ac8774e14f821f389b362af089bdef76db99b201cbb20f4cf40e18f93c0` |
| English | `c37539162066dedb81a82173c5320d0ad1d03c49a7621cb2829fb86172e89568` |
| Patch | `154cbdf06bfe7d6f0024de56189418d5710240be49ae117c7d33e519554c731f` |
