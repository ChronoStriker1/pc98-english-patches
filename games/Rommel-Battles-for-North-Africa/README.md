# Rommel: Battles for North Africa

Strategic Studies Group / Koei (PC-98 port), 1990 (PC-9801 / PC-9821).

![Axis tactical map and Battlefront HUD in English](Gameplay.png)

![Scenario list auto-loaded from A:\ROMMEL\SCENARIO\ in English](Scenarios.png)

![Help Topic 3 explaining combat scene graphics in English](HelpCombat.png)

![Help Topic 4 explaining Battlefront order icons in English](HelpOrders.png)

![Turn 2 Noon map and Axis In Cbt HUD restored after cold reboot](Reloaded.png)

![Title screen](Title.png)

## What is translated

- **All `930` audited strings (`1,534` patched locations) across `ROMMEL\ROMMEL.EXE`, `ROMMEL\SYSTEMON.EXE`, `ROMMEL\RETURN.EXE`, `ROMMEL\ROMMEL.HLP`, `ROMMEL\README.DOC`, and all `8` RLE-compressed scenarios (`*.BTS`):** Main menu, Settings, Scenario List, Setup, tactical map HUD, unit/HQ popups, Victory Point table, Objectives, all 7 in-game Help pages (preserving all custom Battlefront order icons on Topic 4), full untruncated `README.DOC` errata/supplement, and all 8 scenarios (`Syria`, `Sidi Rezegh`, `Malta Inv`, `Cauldron`, `Alam Halfa`, `Kasserine`, `Maknassy`, `Tebaga Gap`).
- **Date formatting & UI polish:** Unpacked `ROMMEL.EXE` and `SYSTEMON.EXE` from Microsoft EXEPACK while preserving original PSP memory bounds (`min_alloc`/`max_alloc`); split the shared `日` entry (`0x3dc47` Sunday `Su` vs `0x3dc61` day-of-month spacing) so dates render cleanly (`1941    Nov 21`); standardized the right-side map menu (`Show`, `VP`, `Obj`, `Help`, `Quit`).
- **Localized objective-capture graphics (`ROMMEL\ROMMEL.B1`):** Localized both `占領` capture banners to bold `CAPTURED` banners with reconstructed sky/smoke backgrounds. All `.LBM` maps, unit counters, `ROMMEL.FNT` icons, and the main title screen were already natively English.
- **Hard disk default path fix (`ROMMEL\DEFAULT.BTI`):** Updated the leftover floppy `B:\` path to `A:\ROMMEL\SCENARIO\` so all 8 scenarios appear immediately on first boot and saves work out of the box without manually running `Set Path`.

## Good to know

- **Controls:** Mouse-driven interface (left-click to select, right-click to cancel/go back; keyboard for text entry and `Return` to open the title menu).
- **Saving & loading:** From the turn command screen choose **Disk -> Save**, pick one of the 10 slots, optionally edit the comment, and click **Save** (writes `BF_001.BTG`, `BF_001.EQP`, `BF_001.LBM`, and `BF_CAT.BTC` inside `A:\ROMMEL\SCENARIO\`). After rebooting, choose **Game -> Disk -> Load -> Start**.
- **Disk menu `Format` warning:** Choosing **Format** in the Disk menu formats the diskette in the second floppy drive (`B:`). Avoid selecting **Format** with an important floppy disk inserted on real hardware.
- **Memory & sound:** Boots under MS-DOS 6.20 with `TIMERDRV.SYS`, `BEEPDRV.SYS`, `SOUNDDRV.SYS`, and `MOUSEDRV.SYS` (no `VEM486`, XMS, or EMS required; `PC-9801-86` FM audio verified).

## Testing

The Custom Scenario Editor, the other seven scenarios on real hardware, full multi-turn campaign endings, and the floppy transfer utilities (`SYSTEMON.EXE`/`RETURN.EXE`) were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title screen, Main Menu, Settings, auto-loaded 8-scenario list, `Sidi Rezegh (11T)` Setup, Axis Turn 1 map & HUD (`1941    Nov 21` AM `1/11`), unit popup, VP table, Objectives, Help Topics 3 & 4 (custom order icons), Allies map, live Turn 1 movement/combat into Turn `2/11` Noon (`Nn`), save slot 1 (`Chrono Sidi`), DOS exit, cold-reboot reload restoring Turn `2/11` Noon & `In Cbt` state, ~480 random clicks/keys without fault, and bit-exact opening FM/OPNA audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): title and music, English menus and map text verified on screen, mouse control, Turn 1 of Sidi Rezegh with battle sound, save, return to DOS, fresh restart, and save reload restoring the exact Turn `2/11` map.

## Apply the patch

1. Start with an untouched copy of `Rommel - Battles for North Africa.hdi` from `Rommel - Battles for North Africa [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Rommel - Battles for North Africa (English).ips`](Rommel%20-%20Battles%20for%20North%20Africa%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `dee743bf431c5f78543e194ed2877d375045cc45cfea2337b399dd58108f6a99` |
| English | `3bf388135c8fd40aee48d6a2432a196f1c3961d577ec195ced7cd816704d66df` |
| Patch | `298442bb77467a5c5ff525cbde36796729210b0712e5b1dbe67529773ee105ae` |
