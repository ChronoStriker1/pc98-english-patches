# Quiz de Grand Prix

Westside, 1992 (PC-9801).

![Super License F1 trivia quiz in English](Quiz.png)

![Sponsor selection cards with redrawn English captions](Sponsors.png)

![Team selection portraits with redrawn English captions](Teams.png)

![Debut newspaper with redrawn halftone headline and article](Newspaper.png)

![Redrawn Quiz de Grand Prix title screen](Title.png)

## What is translated

- `QGP\QGP.EXE`: dual-mode PC-98 CG-ROM `8x16` ANK / `16x16` Shift-JIS text hook, all menus, driver names, race banners, dialogue lines, `ABC` default Name Entry page (with `Hira` and `Kata` tabs preserved), and MS-DOS critical-error messages; plus `QGP\DOSCOPY.EXE` and `QGP\SYSCOPY.BAT`.
- All 19 enciphered quiz `.DAT` files (`SP_LIC.DAT`, `SUPON.DAT`, `TEAM.DAT`, and Rounds 1–16 `AFRICA.DAT`–`AUST.DAT`) plus `STAFF.DAT` credits, decoded, word-wrapped cleanly to 40-byte / 4-line buffers, with rebuilt 16-bit offset tables and re-enciphered.
- All 8 localized graphic files (`TITLE.GSX`, `OPED.GSX` plane-3 opening poem, `NEWSP.GSX` halftone newspaper, `POINT.GSX` Championship Points banner, `SSEL.GSX`/`CHR` sponsor captions, and `TSEL.GSX`/`CHR` team captions) with clean background reconstruction.

## Good to know

- Controls: arrow keys and `Enter` (mouse also supported via `QMOUSE`); `Shift+Esc` exits cleanly back to MS-DOS on prompt, newspaper, or standings screens.
- Saves to `QGP\SAVEDAT1.QGP`–`SAVEDAT5.QGP` (shipped with no test saves).
- MS-DOS 6.20 and `VEM486.EXE` remain in Japanese.

## Testing

A full 16-round season was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: Name Entry (`ABC` default), opening poem, title screen, Super License 15-question quiz, saving `DATA 1`, Sponsor Select and quiz, Team Select and quiz, debut Newspaper, Round 01 South Africa GP, Championship Points, `Shift+Esc` exit to DOS, and cold-restart reload.
- Checked on a PC-9821Cu10: started, passed all 15 questions of the Super License test, saved to `DATA 1`, rebooted across a full reset, and reloaded `DATA 1` cleanly; opening poem music matched NP2kai.
- Not tested in live play: Rounds 02–16, mid-season team transfers, ending/`STAFF.DAT` credits roll, Game Over, or `DOSCOPY.EXE`.

## Apply the patch

1. Start with an untouched copy of `Quiz de Grand Prix.hdi` from `Quiz de Grand Prix [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Quiz de Grand Prix (English).ips`](Quiz%20de%20Grand%20Prix%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `a246b7f297ddbfbe693994a07cb3b59c8cdb3b71ae336396dc84e0b6dd66933a` |
| English | `76ea1e501eedadebbb5427d4d7aa7520e8937938696378a4e2a82836240632b7` |
| Patch | `5121abf5603dc5deff38c5414fab41111ab3afef0e692cac27e286236ff6eb2a` |
