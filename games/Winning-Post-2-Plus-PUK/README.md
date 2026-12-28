# Winning Post 2 Plus (with Powerup Kit)

KOEI, 1995 (PC-9801 / PC-9821).

![Localized race result LED board and aligned payout table in English](Results.png)

![Live Nakayama race HUD and overhead course map in English](Race.png)

![Four-generation horse pedigree chart in English](Pedigree.png)

![Secretary selection menu with aligned Pay column in English](Secretary.png)

![Title screen](Title.png)

## What is translated

- Full English localization of `MAIN.EXE`, `OPEN.EXE`, `MESSAGE.DAT` / `MESOFF.DAT`, and horse/owner/secretary/racecourse data tables, with v3 polish fixing `Auto` horse-naming buffer clearing, bounded pedigree cell names, right-aligned comma-formatted `Funds:` / `Pay:` boxes, year-start banner layout (`1997 Month  1 Wk  1`), and orphaned punctuation wraps.
- Localized live-race HUD (`TURF`, `DIRT`, `TIME`), all `16` overhead racecourse maps (`RCGRAPH.DAT`), widened close-up course header, and all `10` 1bpp dot-matrix LED glyphs on the result board (`FINAL`, `PHOTO`, `FIRM`/`GOOD`/`YLD`/`SOFT`, `NOSE`/`HEAD`/`NECK`/`DIST`).

## Extra changes

- **Enabled EMS in `CONFIG.SYS`:** Added `DEVICEHIGH=A:\TOOLS\VEMEMM.SYS` alongside `VEM486.EXE /U` (required to avoid `Not Memory Error!`) and configured `AUTOEXEC.BAT` to launch `WP2` automatically.

## Good to know

- **Controls:** **Mouse-driven** via `QMOUSE.COM -z` and KOEI `MMOUSE.COM` (arrow keys and Enter do not navigate gameplay menus). Left Click selects menus, hotspots (`Secretary`, `Info`, `Tel.`, `News`, `Out`, bookshelf), and English naming grids; Right Click cancels/goes back or ends the current week in the Office.
- **Memory & sound:** Requires 13 MB extended memory (EMS uses up to `729` pages / `11,664` KB via `VEMEMM.SYS`). `WP2.COM` automatically loads `FMDRV86.COM` (PC-9801-86 / PC-9821) or `FMDRV.COM` (PC-9801-26K).
- **Saving & quitting:** Click the `Secretary` -> `Save Data` (writes strictly under `WP2PLUS\SAVE\`), and `Quit Game` to return cleanly to DOS.

## Testing

Later seasons, breeding/auctions, versus races, and endings were not played through. One minor mid-word wrap remains on the post-registration confirmation prompt (`"Is this registrati / on information correct?"`). Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, New Game (`CHRONO`), widened secretary list & salaries, horse purchase (`Funds:   150,000K yen`), 4-generation pedigree, 8 consecutive `Auto` horse-name rolls, year-start banner, Info -> Foals pedigree, Saturday racecourse menu, live Nakayama & Kyoto R7 races, LED result board & aligned payouts, `Save Data`, cold-reboot `Continue a game`, clean exit to DOS, and PC-9801-86 FM/PCM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released v3 HDI): v2 save compatibility in v3, new game confirming all five v3 fixes on the real machine (aligned secretary list, `Funds:   150,000K yen`, clean pedigree, `Auto` horse naming, single-line `"Will you buy more?"`, and `"1997 Month 1 Wk 1"`), office, full watched race to results, and save/reset/reload.

## Apply the patch

1. Start with an untouched copy of `Winning Post 2 Plus (with Powerup Kit).hdi` from `Winning Post 2 Plus (with Powerup Kit) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Winning Post 2 Plus (with Powerup Kit) (English).bps`](Winning%20Post%202%20Plus%20%28with%20Powerup%20Kit%29%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (62,951,424 bytes) | `c0cee2c2bd8b19a1f550d18c01b86440c0d64bd3df1a647b49764637a2de5739` |
| English v3 | `515fb5e039bae16081d0ac7a96c18e02b55c2d9cc3972dbe57f0cb5d8ecc3d5d` |
| Patch | `ec65a14a159c86f381adb4c3aa4ab291d9ee752adba4bbe3611adab55a30c75e` |
