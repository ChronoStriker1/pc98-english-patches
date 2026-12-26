# LOGiN Disk & Book Series: SimAnt Book

Maxis / Imagineer / ASCII (LOGiN Disk & Book Series), 1992 (PC-9801 / PC-9821).

![Live SimAnt Quick Game colony, sidebar, and Map toolbar in English](Gameplay.png)

![5-plane transparent Map Help overlay redrawn in English](MapHelp.png)

![SimAnt Information System encyclopedia with proportional font and red glossary link](Encyclopedia.png)

![Ant Anatomy card with live click-and-hold Chitin glossary popup](Glossary.png)

![SimAnt Book title screen and English menu bar](Title.png)

## What is translated

- All `609` banked entries across `689` locations (`ANTDIR\MAIN.EXE`, `ANTDIR\PC98ANTE.NDX`, and `ANTDIR\PC98ANTE.DAT`): top menus and dropdowns, dialogs, Quick Game and Experimental Mode UI, `STATUS`, `Behavior Control`, `Caste Control`, and the complete `SimAnt Information System` encyclopedia and interactive glossary.
- Engine hypertext upgrade in `ANTDIR\MAIN.EXE` (unpacked from EXEPACK): custom proportional `FONT1` NFNT renderer and measurer keeping all 50 encyclopedia cards free of text truncation while rendering live crimson-red clickable glossary links (`highlighted`, `chitin`, etc.) with exact hotspots.
- All `63` banked graphics (`273` drawn labels) redrawn cleanly in English: `SELECT A GAME`, `STATUS`, `Behavior Control`, `Caste Control`, `Experimental Mode` tools and submenus, Scent menu, Map toolbar and Caste Count popup, History Graph, all encyclopedia topic buttons and anatomy diagrams, and the three 5-plane transparent Help overlays (Map Help, Sidebar Help, and History Graph Help).

## Good to know

- **Edition scope:** Quick Game and Experimental Mode both save and load normally (`A:\ANTDIR\*.ANT`). Only Full Game saves are rejected (`"Can't load in lite version"`) in this LOGiN Disk & Book edition.
- **Saving notes:**
  - Press `Enter` after typing a filename, then click `SAVE`.
  - Wait to click `Continue` after `"Saved correctly"` appears—while that dialog is still on screen, the file has `0` bytes (under MS-DOS too), so resetting before clicking `Continue` loses the save.
  - Save in the default folder the window opens (`A:\ANTDIR`). Choosing the root directory or drives B/C shows an error and saves nothing.
- **Quitting:** `File -> Quit` displays `"Good work today."` followed by `"Please reset."` (this edition has no exit-to-DOS command).
- MS-DOS and its drivers remain in Japanese.

## Testing

A full campaign was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title screen, `SELECT A GAME`, live Quick Game colony, Map window, `BlackAnts` caste popup, 5-plane Map/Sidebar/History Help overlays, `STATUS`, `Behavior Control`, `Caste Control`, encyclopedia cards and live red glossary popups (`highlighted`, `chitin`), `Experimental Mode` and tool menus, saving `CHRONO.ANT`, cold-reboot reload restoring `CHRONO.ant`, and `File -> Quit`.
- Checked on a PC-9821Cu10: saved a Quick Game (`CHR.ANT`), rebooted across a full reset, and loaded the save back cleanly; music matched NP2kai at the same tempo and the monitor picture was clean.
- Not tested in live play: winning a full backyard takeover, or in-game sound effects separately.

## Apply the patch

1. Start with an untouched copy of `LOGiN Disk & Book Series - SimAnt Book.hdi` from `LOGiN Disk & Book Series - SimAnt Book [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`SimAnt Book (English).ips`](SimAnt%20Book%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `f2a0c2d5a8b1bbcd7f71b5bc8a93e652461d35ab9396d4705cbf6244a9c2f6a0` |
| English | `79dd1bd57b15b7bbcfd0779ca5401c0a64aebc39ebd2d0c4f815418c8f570150` |
| Patch | `1a1254007b3a07bf6a134feec37aa2c0901f0ff82b86f8ee6e5606abc2249515` |
