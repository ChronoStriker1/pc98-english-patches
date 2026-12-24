# Slip Stream '93

BIT TOWN / DATT JAPAN, 1994.

![Course description in English](Course.png)

![Title screen with translated slogan](Title.png)

![Opening slipstream page in English](Opening.png)

![Cockpit racing view](Gameplay.png)

## What is translated

- The opening slipstream page, redrawn in matching italic lettering and shading.
- The title slogan (`The moment I saw the wind`) and hidden title slogan (`The moment I saw the wall`, hold `K`+`A`+`B`+`E` during the opening).
- Descriptions for all eight courses.
- All six staff profiles under `STAFF CREDIT` in full, without abbreviations.
- All start-up, memory and disk error messages.

The race HUD, menus, results and credits were already in English and remain unchanged (including original spellings such as `CONFIGULATION` and `PARSONAL FILE`).

## Good to know

- This patch is for the original **Slip Stream '93**. For the later edition with replay/video mode, see [`Slip-Stream-93-Rev-LIMIT`](../Slip-Stream-93-Rev-LIMIT/).
- Default controls (type A): `Shift` accelerate, `Ctrl` brake, numpad `4`/`6` steer left/right, numpad `8`/`2` shift up/down, `Esc` pause, `Stop` end run.
- Driver records and season progress save automatically; sound, key and crash-judge settings reset on each boot as in the original.
- Fixes a minor original-game display issue where staff profiles could draw over the previous page without clearing.
- MS-DOS and its drivers remain in Japanese.

## Testing

Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening, title, hidden title, driver entry, all 6 cars, menus, all 8 course descriptions, time attack, spot race, qualifying, an 8-lap championship race, full 8-round season through credits/ending, watch mode, all 6 staff profiles, all error messages (on test copies), and cold-restart reload of driver and lap records. All 26 program texts, 60 staff fields and 58 course lines were read back from the patched image.
- Checked on a PC-9821Cu10: created a driver, saved, cold-reset and reloaded cleanly in the driver list.
- Not tested: sound/MIDI devices or joystick input.

## Apply the patch

1. Start with an untouched copy of `Slip Stream '93.hdi` from `Slip Stream '93 [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Slip Stream '93 (English).ips`](Slip%20Stream%20%2793%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `02fa1548428454fc31b5dc8a06d173df58c77312fedac929ebc58e201c763348` |
| English | `bde79cc71c7c2daea69dd2f481d5bde41a2a16a916a8c017d126ff20ab1ef221` |
| Patch | `8853a0acacf56c427fbc7e12f6dcaa011f025031f530881004e8fc33b3d60cbb` |
