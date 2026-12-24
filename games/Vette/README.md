# Vette!: San Francisco City Race

Spectrum HoloByte, 1989 (PC-9801 Japanese edition).

![Corvette ZR1 garage data board in English](Garage.png)

![Course 1 description in English](Course.png)

![Driving across the Bay Bridge](Gameplay.png)

![Title screen](Title.png)

## What is translated

- The garage data boards and bench test for all four cars.
- Side panels for all four courses and route descriptions for Courses 1–3 (Course 4 has no description in the original).
- All menus and switches.
- The policeman's question, all eight player excuses, the four opponent messages and the stolen-car message.
- Drawn speech balloons for the four losing-screen drivers (`LOSER0`–`3.PIC`) and the policeman's let-off caption (`TICKET.PIC`).

Also includes minor polish: period/comma alignment in the small font, slightly taller balloons on two driver screens, spelling corrections (`Sunset Boulevard`, `Battery`), and a fix for an original link-menu redraw bug where toggling one switch overwrote the first letter of the next. Original English text (`NORMAL CORVETTE`, `LAMBGNI.`, `TESTRSA.`) and Japanese-edition figures remain unchanged.

## Good to know

- Garage: left/right selects car, `Space` runs bench test, `Return` selects.
- Driving: `1`–`6` shift gears, `I` accelerates, `U`/`O` accelerate and steer left/right, `P` pauses, `Esc` opens menu, `Ctrl+Q` ends race and shows high scores.
- The top ten times per course are saved in `SCORE.DAT`.
- MS-DOS, its drivers and extra DOS tools remain in Japanese.

## Testing

No full race was driven from start to finish. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: all translated texts except `Link Race: On`, driving on three courses, crash, and cold-restart high-score reload (`Chrono`). End-of-race, police stop, losing screens, stolen-car and opponent messages were verified via memory edits on test copies. All 36 data-board rows, 32 course rows, 4 side panels, 9 police lines, 4 opponent messages, stolen-car message and 11 menu rows were read back from the patched image.
- Checked on a PC-9821Cu10: menus, driving and exit work cleanly. High-score saving was verified using a temporary launcher that altered the end-of-race check in memory so `Ctrl+Q` counted as a finish (`45:07.46`), letting the game write `SCORE.DAT` itself; after a full reset with the normal launcher, the high-score table reloaded the saved time cleanly. No full race has been driven to its finish on the Cu10.
- Not tested: driving a full race to finish, or two-computer link race.

## Apply the patch

1. Start with an untouched copy of `Vette! San Francisco City Race.hdi` from `Vette! San Francisco City Race [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Vette! (English).ips`](Vette%21%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `9c4643f458df3ea3355c71de090b921c163267358ed6b55234f402b5235175e0` |
| English | `2d346ee16e0e6226664aee6ae54668e5173ce93e2dbbe458d6003829467ae0b2` |
| Patch | `7753d7c4eabebaaebaebabc4fd968961844050d6b6d607a2de53c39ebbdaecb1` |
