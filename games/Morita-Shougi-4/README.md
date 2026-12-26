# Morita Shougi 4

Random House / Enix, 1993 (PC-9801).

![Live shogi match against CPU Level 1 in English](Gameplay.png)

![Classic master game commentary in English](Commentary.png)

![Game Options dialog in English](Options.png)

![About Morita Shogi showing 32-bit thinking mode](About.png)

![Redrawn Morita Shogi 4 title screen](Title.png)

## What is translated

- Title overlay (`SHOUGI\BIN\LOGO.DAT`, `TITLE.EXE`, `LOGO.EXE`): redrawn calligraphic **Morita Shogi 4** overlay over the original tatami room artwork, plus loader prompts.
- Main program (`SHOUGI\BIN\SHOUGI.EXE`): widened top menu bar (`File`, `Game`, `Edit Record`, `Board Setup`, `Tsume`, `Settings`, `Other`) and Board Setup bar, all dropdowns, status banners, `Game Options`, `Human` / `CPU Level 1`–`9` / `Communications`, `Load/Save Game Record`, `Move Info`, `About Morita Shogi`, `Information`, board/tsume/printer/modem dialogs, and disk-error prompts.
- Utilities, lists, manual, and bundled game records (`SED.EXE`, `JSKKIF.COM`, `NAMAE.DAT`, `KISEN.DAT`, `SENPO.DAT`, `README.DOC`, 4 classic master games `SOHO-1/2`, `SOEI`, `RYUSETSU`, and 9 tsume shogi puzzles `TSUME-1`–`9` with English KIFU folder/file names).

## Good to know

- **Extra change (`CONFIG.SYS` V86 fix for 32-bit `SHIKO386.EXE`):** The original HD repack's `CONFIG.SYS` loaded `DEVICE=A:\DOS\EMM386.EXE`, which placed the CPU in V86 mode and caused `SHIKO386.EXE` to hang or reset once the opening book ended. The patch comments out `EMM386.EXE` while keeping `DEVICE=A:\DOS\HIMEM.SYS /TESTMEM:OFF`, enabling stable 32-bit thinking mode with a `3,008` KB hash area.
- KIF format compatibility: `.KIF` header tags and move notation keywords remain in Japanese so saved records reload cleanly, while player-type labels (`CPU Level 1`–`9`, `Communications`, `Human`) are translated symmetrically and commentary uses Western notation (`P-5d`, `P-5f`).
- Traditional kanji on the board pieces (`*.FNT`), board rank coordinates, and the `[変]` variation badge remain in their original artwork. MS-DOS 6.20 and `HIMEM.SYS` remain in Japanese.

## Testing

Not every utility and sub-dialog was exercised in live play. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: redrawn title screen, main board, all 6 dropdown menus, `About Morita Shogi` (32-bit mode, `3,008` KB hash), `Information` (`README.DOC`), Board Setup bar, `Game Options`, `CLASSICS\SOHO-1.KIF` commentary, live 4-move match against 32-bit `CPU Level 1`, saving and cold-restart reload of a `.KIF` record, plus a full 76-move 32-bit CPU-vs-CPU match to checkmate past the opening book.
- Checked on a PC-9821Cu10: started, played, saved, rebooted across a full reset, and reloaded the saved game record.
- Not tested in live play: `SED.EXE`, `JSKKIF.COM`, 16-bit `SHIKOU.EXE` fallback, `Tsume` solver mode, `Print Board`, `Search...`, `Settings` sub-dialogs, or modem dialogs.

## Apply the patch

1. Start with an untouched copy of `Morita Shougi 4.hdi` from `Morita Shougi 4 [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Morita Shougi 4 (English).ips`](Morita%20Shougi%204%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `376c233614948d1c0b43053a10acf47cd3cb91695d261423f2910ece52dd7849` |
| English | `c5228ea861c04c3c0e9c6b77fb1f263512c63fbb52f5f911cc14dc32bf80bc9d` |
| Patch | `becacddb0faf1be73843d0686e90fd861dd10b604bdbf2784b28e48e5d493544` |
