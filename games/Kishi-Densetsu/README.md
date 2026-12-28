# Kishi Densetsu

Warlock, 1994 (PC-9801 / PC-9821).

![Unit data sheet for the Panzer 35(t) in English](UnitData.png)

![Tactical battlefield and right-click command menu in English](Battle.png)

![Mission orders briefing in English](Orders.png)

![Unit organization screen in English](Organization.png)

![Localized title screen](Title.png)

## What is translated

- All campaign orders, historical WWII briefings, officer biographies, promotions, medal citations, unit transfer orders, company journal entries, system dialogs, and endings (`TITLE.V`, `OPEN.V`, `MISSION.V`, `ADD.V`, `CHANGE.V`, `TST.V`, `UP.V`, `RECV.V`, `REMEMBER.V`, `SAVE.V`, `END1.V`, `LOAD.DAT`, `SCENARIO`, `TITLE.TXT`, `CONFIG.TXT`, `BATTLE.TXT`).
- All 32 rank titles, officer and tank names, and vehicle class labels (`Light Tank`, `Medium`, `Hvy Medium`, `Heavy Tank`, `SuperHeavy`, `Destroyer`, `AssaultGun`, `Heavy SPG`, `Flak Gun`, `AT Gun`, `ArmoredCar`), with the 2-byte ASCII pair-swap bug patched across all 11 `.V` overlays and strict 50-byte tank struct field boundaries preserved.
- All 22 localized graphic assets (`TITLE.BG`, `OPEN05.OP`, all 14 UI `.BG` screens, and all 6 UI `.SP`/`.FP` sheets).

## Good to know

- **Controls:** Mouse-driven (`QMOUSE` loaded at boot) with keyboard text input for campaign/commander naming. Left-click title to begin, buttons (`OK`, `NEXT`, `AUTO`, `Crew`, `Tanks`, `Ammo`, `Done`), and map tiles/units; right-click the map to open `COMMAND` (`Move`, `Fire`, `Ammo`, `Scout`, `Info`). Click the top-right `KISHI DENSETSU` badge for `CONFIG` and `Quit -> END`.
- **Sound:** Uses `MUSIC.COM` for PC-9801-86 FM audio (`INT 14h` / `INT 70h`).
- **Saving:** Campaign slots (`1`–`5`) are stored in `A:\BATTLE_1\`.

## Testing

Later campaign missions, combat resolution, promotions/medals, and endings were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening, title, campaign creation and Slot 1 save, Orders, New Crew, Unit Organization, Unit Data, tactical deployment, unit selection, `COMMAND`/`Move` menus, `CONFIG`, cold-reboot `CONTINUE` reload of Slot 1, and FM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): opening, first battle with remote mouse, live music, campaign saved, full reset, and save reloaded.

## Apply the patch

1. Start with an untouched copy of `Kishi Densetsu.hdi` from `Kishi Densetsu [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Kishi Densetsu (English).ips`](Kishi%20Densetsu%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `ef34233f8fcb1c2b18b983912dcc175d4fff794ea1edb85e1032c4b67a0c0510` |
| English | `e48628d9b9a3824700f6e2bb808bdfb547fdf4d54206fe6dd290175616ea5ecb` |
| Patch | `8c7e73777c0c5896b4cbae8397fe9ac1e6ad72a3a42abb61296beda38c80c5e7` |
