# Dead Force

Fuga System, 1994 (PC-9801 / PC-9821).

![Chapter 1 portrait dialogue in English](Dialogue.png)

![Tactical battle between Warrior Monk and Po in English](Combat.png)

![Product Menu on the tactical map in English](Menu.png)

![Localized ASCII player Name Entry keyboard](NameEntry.png)

![Chapter 1 tactical map restored after cold reboot](Reloaded.png)

![Title screen in English](Title.png)

## What is translated

- **All `1,843` audited rows plus full-disk extras across `VISUAL.MSG`, `DEADFRC.EXE`, `ITEMDATA.DAT`, `MAGDATA.DAT`, `RACEDATA.DAT`, `GAME00.DAT`, `DF_INIT.EXE`, and `DF.EXE`:** Setup launcher, all 1,473 story/dialogue/event entries (upgraded to a 32-bit offset table via an in-engine seek hook with auto-pagination and tightened 8-line portrait boxes), all 70 item and spell descriptions, all 207 UI/menu/battle/save/load/chapter strings, all 83 items, 15 spells, and 55 unit/race names, and full 1-byte ASCII Name Entry (`A–Z`, `a–z`, `0–2`, `-`, `'`, `Back`, `Del`, `Cancel`, `Done`).
- **Engine text renderer (`DEADFRC.EXE`):** Added space-lookahead word wrapping for multi-line boxes and proportional ASCII widths for the widened Chapter title bar (`Chapter 1: 《Prison Island》` through `Chapter 13: 《Dal》`) and Terrain HUD.
- **Localized graphics (`DFINIT.CGA`, `OPENROLL.CGA`, `OVERROLL.CGA`, `ENDROLL.CGA`, `STAFF.CGA`, `VISUAL.CGA`, `DF_FIGHT.CGA`, `DF_MENU.BND`, `MENU_MAP.BND`):** Initialize menu labels and buttons, all 46 opening crawl slides, 21 Game Over slides, 12 ending slides, 24 staff credit cards, combat/fusion/phase overlays, and tactical menu status headers (`Unit Name`, `Weapon`, `Armor`, `Commander`).

## Good to know

- **Controls:** Mouse-driven tactical interface. In `DF_INIT.EXE`, click `New Game` to watch the opening and enter your protagonist's name (up to 8 ASCII characters, defaulting to `Marion`), or `Continue` to load slots `1`–`16`.
- **In battle:** Left-click a unit to open `Product Menu`, `Levy Menu`, or `Combat Menu` (`Move`, `Attack`, `Items`, `Magic`, `Order`, `Meet`, `Remove`); right-click open terrain for `System Menu` (`End Phase`, `Settings`, `Save`, `Load`, `Quit Game`).
- **Sound:** Defaults to `CRT` display and `FM` (`PC-9801-86` / OPNA) audio; Roland LA/GS MIDI options remain available.

## Testing

Chapters 2–13, the Fusion screen, Game Over, the ending and staff roll, and Roland LA/GS MIDI were not reached on real hardware. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: `DF_INIT.EXE` setup, opening crawl and title screen, ASCII Name Entry, Prison Island cutscene with auto-pagination, Chapter 1 dialogue, Product/System/Option/Levy/Combat menus, live battle (`Po` vs `Warrior Monk`), save in slot 1, Quit Game to DOS, cold-reboot reload restoring exact map and unit state, and `PC-9801-86` FM/OPNA audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): full opening, name entry, pre-battle talk, Product Menu, System Menu, all three phases, live combat (`Po` vs `Warrior Monks`), enemy turn, turn 2 at night, save in slot 1, Quit Game twice, reload after a full reset, and matching FM music.

## Apply the patch

1. Start with an untouched copy of `Dead Force.hdi` from `Dead Force [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Dead Force (English).ips`](Dead%20Force%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `0e0ebbb1d075d16098a7b0bb1c1461422eba5e42f4fdf4d962f58d9fdca3ce39` |
| English | `bf75e19ee38e960760e174d71cda7a38353e2fef516a7b188ebcd904ab0209a8` |
| Patch | `f321c1bded8c26760409b2b1561530255d82027bb2d45cf71a5023d6b2492cdb` |
