# TFX

Digital Image Design / Ocean Software / Imagineer, 1995 (PC-9821).

![Flash Point Libya briefing in English](Mission.png)

![Official UN Communique in English](Communique.png)

![Cockpit flight gameplay](Gameplay.png)

![TFX Configuration menu](Config.png)

![Title screen](Title.png)

## What is translated

- All story and mission pages across `DID.DAT` and `TFX.DAT`: the introduction, 10-flight training, Tour of Duty for all three squadrons, Flash Points, news and radio reports, debriefings, and endings.
- Between-flight messages plus startup and error messages in the game and `CONFIG.EXE`.
- Added lowercase letters to the story font so briefings and communiques render in natural mixed case without shortening.
- Corrected several factual errors present in the original Japanese text (coordinates in Colombia, Somalia, and training flight 8; 190-mile radar range; weather storm front; 0200 hours meeting; anti-aircraft missiles at Mogadishu Airport; Operation Penetrate naming).
- Original menus, cockpit, map notes, UN Commander, and configuration screens were already English.

## Good to know

- **Requirements:** Extended memory (tested with 13 MB in NP2kai; stops at 3 MB).
- Controls: mouse to fly and navigate menus; `F1`–`F10` views; `Esc` in-flight settings/quit; `Space` or right-click to advance pages. Press `Ctrl+Return` after entering your call sign to skip training.
- Saving: pilots auto-save to their slot (`LOAD PREVIOUS GAME`); save UN Commander missions with `SAVE CURRENT MISSION`; to save config persistently, quit to DOS and run `CONFIG`.
- Uses BPS format because the hard-disk image is 20 MB (over the 16 MB IPS limit). MS-DOS remains in Japanese.

## Testing

A full campaign or training track was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: intro, pilot enrolment, training flight, arcade flight and views, simulator menus, all three squadron starts, two Flash Points, UN Commander, configuration screens, saving pilot/mission/settings, quitting to DOS, and cold-restart reload; all story pages were also checked on screen via test copies.
- Checked on a PC-9821Cu10: started, enrolled/saved a pilot, rebooted across a full reset, and loaded the saved pilot. (The PC-98 version had no sound on the test setup to compare.)
- Not tested in live play: joysticks, completing training or a full campaign, or six unusual fault messages (verified by readback).

## Apply the patch

1. Start with an untouched copy of `TFX.hdi` from `TFX [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`TFX (English).bps`](TFX%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `a02857b688fce7e60999ab9de26c8e298d77c0cead698a89e94e5e2f242c36a2` |
| English | `a056bcaf099e00dd286670923839074c3b45d12fa19baa6f011efac917cef2e9` |
| Patch | `9cf1253be44a8767c45722b45d3566b2125acf18e5f2f2d2f1773b4edc794a0d` |
