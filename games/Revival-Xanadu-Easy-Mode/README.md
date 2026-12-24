# Revival Xanadu Easy Mode (FD version)

Nihon Falcom, 1995 (PC-9801 / PC-9821).

![Opening story prose in English](Opening.png)

![Training hall with redrawn Might banner](Training.png)

![Labyrinth exploration gameplay](Gameplay.png)

![Ending poem in English](Ending.png)

![Title screen](Title.png)

## What is translated

Gameplay menus, messages, items and monsters were already in English in the Japanese release and are kept as-is (including original spellings such as `Ochre Jely` and `STRENG`). This patch translates the remaining Japanese text and graphics:

- All four opening story screens (`OP_TEXT1._DT`–`OP_TEXT4._DT`), redrawn using Liberation Serif (SIL Open Font License).
- All seven training hall banners (`GRAPH_01._PC`–`GRAPH_07._PC`): `Might`, `Knowledge`, `Wisdom`, `Skill`, `Agility`, `Charm`, and `Magic`.
- The ending poem and credits (`X_END.EXE`; also fixes `Programing` → `Programming`).
- Startup utility (`X_UTIL.EXE`, with column alignment and drive-letter offset fixed for English) and loader (`X_LOAD.EXE`) messages.

`X_MAIN.EXE` is untouched, so Easy Mode gameplay behaves identically to the original.

## Still in Japanese

- The parchment map image (`FALCOM\RX_E\GRAPH_19._PC`) retains its small handwritten Japanese columns rather than guessing unclear characters.
- MS-DOS and its drivers remain in Japanese.

## Good to know

- Saving is free and works inside the labyrinth; the game also auto-saves when leaving town. No test saves remain on the patched disk.
- In the startup utility, `User Disk` and `Cache` do nothing on this hard-disk installation, matching the original.

## Testing

The game was not played through to King Dragon or the ending during testing. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: startup menu, opening story, title, town, castle, naming `Chrono`, all seven training halls, paid training, labyrinth gate, labyrinth, combat, defeat and Elixir revival, saving, and continuing after a cold restart. Ending poem/credits and startup utility disk prompts/errors were checked on throwaway test copies.
- Checked on a PC-9821Cu10: direct boot without MS-DOS, startup menu, opening, castle and name entry, town, caves, fights, elixirs, game-over reload, manual save (832 HP) persisting across a full reset, auto-save on leaving town, `Quit` / `Esc` exit, and opening music matching NP2kai in two microphone recordings (weak match due to room noise; not confirmed by ear).
- Not tested: later labyrinth levels, King Dragon, the ending in normal play, sound effects in isolation, CD-ROM prompts, or loader error messages.

## Apply the patch

1. Start with an untouched copy of `Revival Xanadu Easy Mode (FD version).hdi` from `Revival Xanadu Easy Mode (FD version) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Revival Xanadu Easy Mode (FD version) (English).ips`](Revival%20Xanadu%20Easy%20Mode%20%28FD%20version%29%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `8836569a8bfe18cd61a3e6ca40c4703bbdbd06680a824a2e18a6f5ed77a0d45d` |
| English | `e372417369209fcc93e092d7b7390cf5318f513ad8c04e0e4e953bea50a30e54` |
| Patch | `386170870cb18fcbcd688f6830ca92865b73aecf7a0ba4ee3175667327174385` |
