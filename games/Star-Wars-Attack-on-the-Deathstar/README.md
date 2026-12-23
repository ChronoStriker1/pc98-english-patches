# Star Wars: Attack on the Deathstar

M.N.M. Software / Victor Musical Industries, 1992.

![Space dogfight gameplay](Gameplay.png)

![Staff credits in English](Credits.png)

![Title screen](Title.png)

## What is translated

The game itself (opening, menus, cockpit text, ending and score tables) was already in English. This patch translates:

- The staff credits shown while loading.
- All four messages of the sound driver `F.COM`.
- Two copy-check messages in `SW.EXE`.

Kanji staff names use the most likely readings (`T.K` and `K.T` in the original score tables match Toshiyuki Kuwabara and Koji Tsuchida).

## Good to know

- Menus use keypad `8`/`2`/`4`/`6` and `Space` (arrow keys do not move menus). Flying uses keypad `4`/`6` to turn, `2`/`8` to pitch (`CONTROL REVERSE` by default) and `Space` to fire.
- To save high scores, open `CONFIG` and turn `RECORD ON` before playing (and again after restarting to load saved scores).
- The credits flash briefly on fast PC-98 systems.
- Only `SW.EXE` and `F.COM` are changed; MS-DOS and its tools remain in Japanese.

## Testing

No full run was completed without emulator memory shortcuts. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening, menus, staff credits, all four `F.COM` messages, all three stages, ending, high-score entry and cold-restart reload on `HARD`.
- Checked on a PC-9821Cu10: saved trace, cold-reset and verified saved trace listed again.
- `EASY` and `NORMAL` runs were not played through.

## Apply the patch

1. Start with an untouched copy of `Star Wars - Attack on the Deathstar.hdi` from `Star Wars - Attack on the Deathstar [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Star Wars - Attack on the Deathstar (English).ips`](Star%20Wars%20-%20Attack%20on%20the%20Deathstar%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `2657162d6461ec4ac0b3da62d14809e7b41b7833dd657825ec4fbc46af53786c` |
| English v1 | `70e13ef74874b597333305f1ff319fd223221fa399ad79c38765b16bbc66ab83` |
| Patch | `1ad612c1e6b551aff198a3fa0534e118d58fbd65e49bae43d1059f504bd58024` |
