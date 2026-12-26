# Mr. Pro Yakyuu Perfect

T&E Soft, 1992 (PC-9801).

![Live baseball gameplay HUD in English](Gameplay.png)

![Hanshin Tigers Set Starting Lineup in English](Lineup.png)

![Pennant Race Game Result screen in English](Result.png)

![Season Manager menu with redrawn logo](Menu.png)

![Redrawn title screen](Title.png)

## What is translated

- Core runtime, drivers, setup, season manager, live baseball engine, and ending (`PBS98.COM`, `EXEC.PRC`, `CRTV.PRC`, `MOUSE.PRC`, `SOUND_*.PRC`, `SETUP.PRC`, `B_MODE.PRC`, `GAME.PRC`, `GSTART.PRC`, `ENDING.PRC`): all menus, rule/settings dialogs, save-slot screens, name entry, active/reserve rosters, standings, awards, live batting/pitching/fielding HUD, offensive/defensive orders, `Game Progress`, `Game Result` (with `#<num>` home run formatting and `W/L/S` records), play-by-play commentary, and ending screens.
- All 1992 NPB player, manager, team, and dataset records across all 28 `.PDT`/`.MDT`/`.TDT` files (all 12 Central and Pacific League teams plus All-Star rosters, including both full names and short names for all domestic and foreign players).
- Redrawn localized graphics: title screen (`MR. PRO BASEBALL PERFECT`), setup/season backgrounds (with reconstructed cloud texture), opening credits, `GAME` header, all 8 ending graphics, and all 11 stadium nameplates.

## Good to know

- Controls: mouse-driven (`QMOUSE` / `MOUSE.PRC`); right-click to go back in menus or open Orders/Utilities during a game. Use the `ABC` tab on the name-entry keyboard for English names.
- Saving cleanly: use `Utilities -> Save & Quit` before resetting or powering off so `PBS98\USER\*` saves flush cleanly (shipped with no test saves).
- MS-DOS 6.20 and `VEM486.EXE` remain in Japanese.

## Testing

A full season or Japan Series was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening credits, title screen, Start Game / Settings / Game Type / Pennant Race / Exhibition / Rule Setup / Team Select / Name Entry, Season Menu, Active Roster, Starting Lineup (including foreign-player short names), `Player Selection Error` dialog in both Set Starting Lineup and Defensive Subs, `Game Progress`, `Game Result` (home run formatting), live gameplay, Defensive Orders, Player List, Utilities, saving, and cold-restart reload.
- Checked on a PC-9821Cu10: started, played, saved after 2 pitches, rebooted across a full reset, and continued cleanly at pitch 3; title music matched NP2kai.
- Not tested in live play: full season/tournament/Japan Series completion, live ending playback (redrawn graphics inspected directly), or floppy swap utilities.

## Apply the patch

1. Start with an untouched copy of `Mr. Pro Yakyuu Perfect.hdi` from `Mr. Pro Yakyuu Perfect [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Mr. Pro Yakyuu Perfect (English).ips`](Mr.%20Pro%20Yakyuu%20Perfect%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `5cf56d5ba11c2b5f047303448d5f4924d016be04c6d1e274b2c1111711feefbc` |
| English | `a3ad33bb4618aa349af5ee4c847ebf21708e9e82f943def415ed5d88837e794b` |
| Patch | `ea23f9e3779225163fb0eefe05bb3974ba3206544765e33595f18e14a1b82298` |
