# Strategic Air Force (Senryaku Kuugun)

Hobby Japan, 1991 (PC-9801 / PC-9821).

![Air raid battle over Tokyo in English](Battle.png)

![Strategic map of Japan in English](Map.png)

![B-29 Superfortress specification sheet in English](Aircraft.png)

![Automatic bombing plan menu in English](Orders.png)

![Localized title screen](Title.png)

## What is translated

- All game text: menus, orders, lists, dialogs, messages, historical events, battle reports, and all ten endings.
- All unit, airfield, city, port, radar station, aircraft, engine, and weapon names across both scenarios (`Japan` and `Germany`), with official aircraft designations (e.g., `A6M8`) and matching renamed aircraft graphics (`45` picture files).
- Localized title screen and main-screen metal nameplate, plus `README.DOC` and the bundled DOS utilities (`DP.EXE`, `SYSTEMON.EXE`).

## Extra changes

- **Fixed driver paths (`CONFIG.SYS`):** The original disk pointed at a nonexistent folder; updated to `A:\SAF\SYS` so the game's sound/system drivers load properly.
- **Restored title screen & screen-page drawing:** Restored the skipped title picture (press `SPACE` to advance) and fixed battle/ending graphics page selection so the control panel and endings render cleanly without corruption.
- **English unit-naming keyboard & clean save slots:** Replaced the name keyboard with English letters/digits/symbols and removed `10` leftover save files from Slot 1 of the original archive.

## Password (manual check)

After selecting a scenario, the game asks three questions from its printed manual. Click the digits, then `±` for the minus sign, then `OK`. These three answers are accepted every time:

1. `-8001`
2. `-8801`
3. `-9801`

## Good to know

- **Controls:** Arrow keys and `RETURN` pick a scenario; everything else uses the mouse (Left Click selects, Right Click closes windows or pauses a computer-vs-computer war).
- **Saving & quitting:** Choose `Settings -> Save and Play` or `Save and Quit` at the start of each day (10 slots per scenario). `Discard & Quit` returns cleanly to MS-DOS.
- **Abbreviations:** `Pi/Op/As/Mx` = pilots/operational/assigned/maximum; `Skl` = skill; `Mor` = morale; `Du` = durability; `Gn/Bm` = guns/bombs; `Tn` = turning; `Spd.`/`Rng.` = speed/range; `Depl`/`Prod` = deployed/production; `Hvy/Lgt` = heavy/light AA; `Dmg.`/`Alt.`/`Esc.` = damage/altitude/escort.
- **Sound & DOS tools:** Music plays during endings and select events; normal gameplay uses beeps (same as the Japanese original). Do **not** run `SYSTEMON OFF` on the hard-disk image, as it removes startup system files.

## Testing

Playing a full war by hand, finishing the Germany scenario, and running the floppy utility `DP.EXE` were not tested. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, scenario list, 3-question password, settings, renaming a unit (`Chrono`), unit/aircraft/facility lists and blueprints, automatic bombing plan, live battle & reports, all 10 endings (via test values), full AI war to credits, cold-reboot save reload, clean exit to MS-DOS, and ending music spectrum parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): 3-question password, computer-vs-computer war from November 1 to 7, 1944 with raids and beeps, save to Slot 1, full reset, and reload at the exact same date.

## Apply the patch

1. Start with an untouched copy of `Strategic Air Force (Senryaku Kuugun).hdi` from `Strategic Air Force (Senryaku Kuugun) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Strategic Air Force (English).ips`](Strategic%20Air%20Force%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `4ab4d51a0cdc64a366cdcf39854675443b59d03f800bfd913a0a979b010061dd` |
| English | `bf6e19eb8c71a0f782eb8960f512322b1f8198cff2f01b012df56a0d8fd464c2` |
| Patch | `4f92a013769c0453944694bf645681314566b6e75cce0b0ce24c0cfe15ad4d9f` |
