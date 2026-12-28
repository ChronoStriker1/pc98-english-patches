# Mobile Suit Gundam: MS Field 2 '93

Family Soft, 1993 (PC-9801 / PC-9821).

![Live tactical training battle against Ryu with aligned English pilot ranks](Battle.png)

![My Quarters status screen in English](Status.png)

![Mobile suit construction and equipment screen in English](Construction.png)

![Deck hub menu in English](Deck.png)

![Localized title screen](Title.png)

## What is translated

- **All 445 scenario & event scripts:** `SCR.ARC` (`openning.doc`), `SCRG.ARC` (One Year War UC.0079 Federation & Zeon campaigns, 179 scripts), and `SCRZ.ARC` (Gryps War UC.0087 AEUG & Titans campaigns, 265 scripts).
- **Data tables & executable UI (`MAIN.EXE`):** `MS.DAT` (66 mobile suits), `PILOT.DAT` (144 pilots), `WEAPON.DAT` (100 weapons & armor parts), and all 114 UI, menu, briefing, status, construction, conversion, pilot list, rank table, and combat strings (with widened `PILOT LIST` columns and v2 aligned <= 7-character battle HUD ranks such as `Cpl.` and `Sgt.Maj`).
- **Graphics & startup scripts:** Localized title logo (`logo3.pic`), startup copyright notice (`noncopy.pic`), scenario title-card emblems (`evg_14.pic`, `evg_61.pic`), `AUTOEXEC.BAT`, and `MSF2.BAT`.

## Extra changes

- **Hard-disk save/load fix (`MSF2/DISKE`):** The original HD image included `DISKA`–`DISKD` markers but omitted `DISKE`, causing `MAIN.EXE` to prompt for a floppy in Drive B when saving or loading. Adding the 2-byte `MSF2/DISKE` marker enables direct hard-disk saving and loading to `A:\MSF2\USER` and `A:\MSF2\USERFLAG`.
- **English-first character entry:** `CHARACTER MAKING` opens directly on the `A-Z a-z 0-9` alphanumeric grid.

## Good to know

- **Controls:** Arrow keys or mouse move menus; Enter / Left Click confirms or advances dialogue; **Right Click** cancels submenus or leaves a tactical battle (`Space` / `0` also leaves battle). **`Esc`** pauses and resumes tactical battle only (it does not cancel save/place lists).
- **Saving & loading (`[Swap User Disk]`):** When `My Quarters -> Data -> SAVE` or `CONTINUE` opens, the top row **`[Swap User Disk]`** is selected by default. Press **Down** once to highlight the first save slot below it before pressing Return.
- **Memory & sound:** Boots MS-DOS 6.20 with `VEM486.EXE /U` and `QMOUSE -z` (13 MB extended memory recommended). Uses built-in MusicLALF FM audio on PC-9801-26K / PC-9801-86 hardware.

## Testing

Zeon and Gryps War (AEUG & Titans) mid/late scenarios, VS Battle mode, and full campaign endings were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: startup warning, title, Main Menu, campaign & force selection, `CHARACTER MAKING` (`Chrono` / `Ace`), Deck hub, Switch MS, Construction/Equip, Conversion, Training Room battles (including live battle against Ryu confirming `Cpl.` and `Sgt.Maj` fit cleanly), `My Quarters` status, save to Slot 1, clean exit to `A:\MSF2>`, cold-reboot `CONTINUE`, and FM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released v2 HDI): new pilot, opening and Bridge scenes, save, full reset, reload of the saved pilot, full training battle against Ryu to its end, music and SFX, and rank box fit (`Cpl.`, `Sgt.Maj`).

## Apply the patch

1. Start with an untouched copy of `Mobile Suit Gundam - MS Field 2 '93.hdi` from `Mobile Suit Gundam - MS Field 2 '93 [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Mobile Suit Gundam - MS Field 2 '93 (English).ips`](Mobile%20Suit%20Gundam%20-%20MS%20Field%202%20%2793%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `b802ae2ba45a3705f750ebd9709962b6bb990cd8119e84a0bf1a7fedd1741cdf` |
| English v2 | `ffbd70c9122d581ad9805dc22e32f64d16946935cb0185aafe0bf8bc02a56c65` |
| Patch | `e0f4f97c9a86543310840082fe4d0f53b74e28be58a2d681b36e762f7bb0c2a7` |
