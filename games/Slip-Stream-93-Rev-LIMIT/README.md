# Slip Stream '93 Rev-LIMIT

BIT TOWN, 1994.

![Cockpit racing view](Gameplay.png)

![Redrawn opening slipstream page](Slipstream.png)

![Title screen](Title.png)

## What is translated

- The opening slipstream definition page, redrawn in matching italic serif style.
- All six staff profiles under `STAFF CREDIT` in full.
- Both hidden title slogans (`The moment I saw the wall` — hold `K`+`A`+`B`+`E` during the opening — and the unused `The moment I saw the wind`).
- All startup, license, memory and disk error messages.

The menus, race HUD, results and credits were already in English and keep their original spellings.

## Good to know

- Type A controls: `Shift` accelerate, `Ctrl` brake, keypad `4`/`6` steer left/right, `8`/`2` shift up/down, `F1`–`F5` camera views, `Esc` pause, `Stop` end run.
- Driver profiles, season progress, lap records and `VTR ON` replays save to disk.
- MS-DOS and its drivers remain in Japanese.

## Testing

Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: setup, opening, title, hidden title, driver entry, configuration, free run, qualifying, 8-lap race, full 5-round Easy season to credits and ending, watch mode on all 15 courses, video replay, all six staff profiles, error messages, and cold-restart reload of driver, lap record and saved replay.
- Checked on a PC-9821Cu10: saved, cold-reset and reloaded cleanly.
- Middle and Expert seasons, MIDI devices, analog controllers and two-PC link play (`VS.BATTLE`) were not tested.

## Apply the patch

1. Start with an untouched copy of `Slip Stream '93 Rev-LIMIT.hdi` from `Slip Stream '93 Rev-LIMIT [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Slip Stream '93 Rev-LIMIT (English).ips`](Slip%20Stream%20%2793%20Rev-LIMIT%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `54433d9e39d74bf4d2449d071b6ac07fce409bd6636d530279950a7b3a8be9eb` |
| English v1 | `51fcbe977a7a703d227d142cc5fe07908ff64f720eb4ba7b7443768e55666aed` |
| Patch | `f933e872a50a107e76830e85169051ade64ccb62d1725f9096c3a11da7c58ada` |
