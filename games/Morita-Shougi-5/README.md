# Morita Shougi 5

Random House / Enix, 1994–1995 (PC-9801).

![Live shogi match against Practical 1 in English](Gameplay.png)

![Classic master game commentary in English](Commentary.png)

![Game Setup dialog in English](Setup.png)

![About Morita Shogi showing 32-bit thinking mode](About.png)

![Redrawn Morita Shogi 5 title screen](Title.png)

## What is translated

- Title overlay (`SHOUGI\BIN\LOGO.DAT`, `TITLE.EXE`): redrawn calligraphic **Morita Shogi 5** overlay over the original four-season tatami room artwork, plus loader prompts.
- Main program (`SHOUGI\BIN\SHOUGI.EXE`): variable-width 8-slot top menu bar (`Morita Shogi 5`, `File`, `Game`, `Edit Record`, `Board Setup`, `Tsume`, `Settings`, `Other`) and Board Setup bar, all dropdowns, status banners, `Game Setup`, all 9 computer levels (`Beginner 1`–`3`, `Practical 1`–`3`, `Study 1`–`3`), `Load/Save Game Record`, `Move Info`, `About Morita Shogi`, `Information`, and all board/tsume/printer/modem/error dialogs.
- Utilities, lists, manual, and bundled game records (`SED.EXE`, `JSKKIF.COM`, `MORITACP.COM`, `GAIJIPR.EXE`, `MS5.BAT`, `NAMAE.DAT`, `KISEN.DAT`, `SENPO.DAT`, word-wrapped `README.DOC`, 4 classic master games, 9 tsume shogi puzzles, and 12 opening-book `.KIF` files).

## Good to know

- **Extra change (`CONFIG.SYS` V86 fix for 32-bit `SHIKO386.EXE`):** The original HD repack's `CONFIG.SYS` loaded `DEVICE=A:\TOOLS\VEM486.EXE /U`, which placed the CPU in V86 mode and caused `SHIKO386.EXE` to fault on the first non-book thinking move. The patch comments out `VEM486.EXE /U` and enables the bundled `DEVICE=A:\DOS\HIMEM.SYS /TESTMEM:OFF`, enabling stable 32-bit thinking mode with a `3,008` KB hash area.
- KIF format compatibility: `.KIF` header tags and kanji move keywords remain in Japanese so saved records reload cleanly, while computer levels (`Beginner 1`–`3`, `Practical 1`–`3`, `Study 1`–`3`) are translated symmetrically and commentary uses Western notation (`P-5d`, `P-5f`).
- Traditional kanji on the board pieces (`*.FNT`), board rank coordinates, and the bitmap toolbar icons remain in their original artwork. MS-DOS 6.20 and `HIMEM.SYS` remain in Japanese.

## Testing

Not every utility and sub-dialog was exercised in live play. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: redrawn title screen, main board, all 6 dropdown menus, `About Morita Shogi` (Ver 5.03b, 32-bit mode, `3,008` KB hash), `Information` (`README.DOC`), Board Setup bar, `Game Setup`, `CLASSICS\SOHO-1.KIF` commentary, live 4-move match against 32-bit `Practical 1`, saving and cold-restart reload of a `.KIF` record, plus a 32-bit CPU-vs-CPU match verified past move 47 out of the opening book.
- Checked on a PC-9821Cu10: started, played, saved, rebooted across a full reset, and reloaded the saved game record.
- Not tested in live play: `SED.EXE`, `JSKKIF.COM`, `MORITACP.COM`, `GAIJIPR.EXE`, 16-bit `SHIKOU.EXE` fallback, `Tsume` solver mode, `Print Board`, `Search...`, `Settings` sub-dialogs, or modem dialogs.

## Apply the patch

1. Start with an untouched copy of `Morita Shougi 5.hdi` from `Morita Shougi 5 [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Morita Shougi 5 (English).ips`](Morita%20Shougi%205%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `2e8da833ea452c26c2cc60be97efa181436ee834abf26638d4a54e8998acfcf6` |
| English | `cf921d201f11ecfedf8f717c4a74fe6215e0811bff9c7e01ee0080d206a60067` |
| Patch | `9826f342419bbd2c0fc7c141eeed6c56c5803ac7df784069d0195da773ee6774` |
