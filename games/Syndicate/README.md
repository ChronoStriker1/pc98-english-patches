# Syndicate (16-color)

Bullfrog Productions / Electronic Arts Victor, 1994 (PC-9801).

![Mission briefing in English](Briefing.png)

![Team Selection and cybernetic parts description in English](Cybernetics.png)

![Live isometric mission gameplay](Gameplay.png)

![Mission Debriefing report in English](Debriefing.png)

![Title screen](Title.png)

## What is translated

- All 50 mission briefings, intelligence reports, defense summaries, and tactical notes (`SYND98\DATA\MISS01.DAT`–`MISS50.DAT`, repacked with RNC Method 1).
- All in-game menus, operation/debriefing report labels, weapon and cybernetic descriptions, research messages, status strings, and DOS-extender messages in `SYND98\SMAIN.EXE`.
- Opening cutscene captions and extender messages in `SYND98\DEMO.EXE`, with an 8x16 CGROM ANK glyph hook for clean English intro subtitles.
- Lowercase English glyph sprites added to the native menu and mission fonts (`MSPR_0.TAB/DAT`, `MFNT_0.TAB/DAT`) for clean mixed-case rendering.

## Good to know

- **Extra change (standalone HD boot):** The original archive relied on a separate boot floppy (`Syndicate (16-color version) (HD Boot disk).hdm`). The patch switches `CONFIG.SYS` from `VEM486.EXE /U` to `HIMEM.SYS /TESTMEM:OFF` and updates `AUTOEXEC.BAT` to load `QMOUSE -z`, set `SYNMUSIC`/`SYNSOUND`, and run `DEMO -l` -> `SMAIN -l` automatically.
- **Extended memory (`DX386 1.10 by INFINITY`):** Tested with 13 MB and 63 MB of extended memory in NP2kai. With 127 MB (`np2kai_ExMemory=127`) under `HIMEM.SYS`, the `DX386` extender stops with `DX386 - Not enough memory.`; configure 13–63 MB of extended memory when booting the HDI directly.
- Controls: mouse-driven (left-click select/move, right-click fire); `F1`–`F5` on Main Menu; `ESC` skips the intro or aborts a mission to debriefing.
- Uses BPS format because the hard-disk image is 31 MB (over the 16 MB IPS limit). MS-DOS remains in Japanese.

## Testing

A full campaign was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening intro captions, title screen, Main Menu, Design Company, World Map, Mission Brief and `INFO`, Team Selection (weapons and cybernetics), Research, live isometric mission movement, `ESC` debriefing report, saving slot 1, `F5` exit, and cold-restart reload.
- Checked on a PC-9821Cu10: started, played, saved, rebooted across a full reset, and reloaded the saved game; intro music matched NP2kai.
- Not tested in live play: full mission combat and territory capture, later briefings (`MISS02.DAT`–`MISS50.DAT`), completed research projects, or ending sequences.

## Apply the patch

1. Start with an untouched copy of `Syndicate (16-color version).hdi` from `Syndicate (16-color version) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Syndicate (16-color version) (English).bps`](Syndicate%20%2816-color%20version%29%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (31,177,216 bytes) | `e916ad1dba12c844a871e8d9935b7f4da11b0dd69e7cdaa03744bca6489b98d1` |
| English | `07c46a370406272bd579929f5ff959a8bd2bf09f770b613ad2881a8c2912d459` |
| Patch | `8adf6fc26bb916ac7aaa6bdf5aaa211c2880df798ac94b9d09a75f9cdfd3eb2e` |
