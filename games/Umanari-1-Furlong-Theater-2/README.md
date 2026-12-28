# Umanari 1 Furlong Theater 2

MicroVision, 1995 (PC-9801 / PC-9821).

![Aligned 9-column Racing Paper in English](RacingPaper.png)

![Live race with space-wrapped English commentary](Race.png)

![Horse status and pedigree chart in English](Pedigree.png)

![Localized title screen](Title.png)

## What is translated

- All 14 dialogue and event message banks (`MV/UMA2/*.MES`, `1,003` speech bubbles and events), opening skit (`OPEN.TXT`), and all fixed-width name tables (`210` jockeys widened to 10 bytes, `211` race names, `2,428` horse-name generator halves, `1,012` starter/pedigree horse names).
- All 6 executables (`UMANARI.EXE` with expanded `DGROUP` and shifted MS-LINK overlays, aligned 9-column Racing Paper grid, widened Training/Jockey List frames, full-width English naming keypad, and space-aware word wrapping for live commentary and speech bubbles; plus `MSELECT.EXE`, `UMA2.EXE`, `MVLOGO.EXE`, `INST.EXE`, `CHGDIR.EXE`).
- All 96 localized graphic entries across 4 `.PRS` and 14 `.DAT` archives (including the wood-branded `UMANARI 1 FURLONG THEATER 2` title screen, opening comic SFX, UI plaques, buttons, race lamps, and endings).

## Good to know

- **Controls:** Mouse is required (`QMOUSE` loaded at boot). Left Click selects menus, stable icons, horses, and prompts; Right Click cancels or closes overlays. On the Contract Jockey and Starter Horse screens, click a portrait for intro dialogue and click the **name bar** to confirm (`Y`/`N`).
- **Memory & sound:** Uses `VEMEMM.SYS` (EMS) for `UMANARI.EXE` overlays and built-in PC-9801-26K/86 FM or MIDI (GS/LA) audio (`MSELECT.EXE`).
- **Saving & quitting:** Click the top `System` icon -> `Save` (Slots 1–5). Quit cleanly via `System -> End -> Y`.

## Testing

Breeding, farm/auction bidding, year-end awards/endings, and MIDI output were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: sound select, opening, starter horse select, horse status/pedigree, training, pasture, clipboard, jockey list/info, race schedule, wallpaper, Racing Paper, betting window, paddock, live race commentary through payout notice, Save Slot 1, cold-reboot reload, clean exit to DOS, and FM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): start, stable music heard, save with remote control, full reset, and reload of the saved game.

## Apply the patch

1. Start with an untouched copy of `Umanari 1 Furlong Theater 2.hdi` from `Umanari 1 Furlong Theater 2 [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Umanari 1 Furlong Theater 2 (English).bps`](Umanari%201%20Furlong%20Theater%202%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `854e6c5c8109ff55936e57ceb9984a2695dceb1bde9a372426d57bbabdfde557` |
| English v2 | `2d67068b4e3d56ea6211b9853c89ba1815630e2b13fd314f34adaa1ca29198c3` |
| Patch | `02f99919f33196c7b9a2dbe7ff36ea4ddf7387dca38a421840bf9065938cd9f8` |
