# Tetris 2 + Bombliss

Bullet-Proof Software / Chunsoft.

![Bombliss gameplay](Gameplay.png)

![Sound test in English](SoundTest.png)

![Title screen](Title.png)

## What is translated

The game itself (`T2B.EXE` and all 103 pictures in `RGB.DB`) was already in English. This patch translates all five Japanese messages of the FM sound driver `MUSIC.COM`:

- Startup driver banner and sound-board connection advice.
- Missing FM sound board and driver-already-loaded messages.
- The heading of the hidden sound test (`END` → type `MUSIC TEST` in capitals).

## Good to know

- Keypad `4`/`6` move, `8`/`5` rotate, `Space` drops, `Esc` pauses (press again to quit a round).
- After clearing Bombliss puzzles, leave the puzzle list with `Esc` so progress is written to disk.
- Only `MUSIC.COM` is changed; MS-DOS and its tools remain in Japanese.

## Testing

Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: Tetris A, B and C, Bombliss Contest and Puzzle 1, two-player modes, options, name entry, high-score & puzzle save, cold-restart reload, and all five `MUSIC.COM` messages plus the hidden sound test.
- Checked on a PC-9821Cu10: saved, cold-reset and reloaded cleanly.
- Later Contest stages and puzzles 2 to 150 were not played through.

## Apply the patch

1. Start with an untouched copy of `Tetris 2 + Bombliss.hdi` from `Tetris 2 + Bombliss [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Tetris 2 + Bombliss (English).ips`](Tetris%202%20%2B%20Bombliss%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `67df56efda8ca77fe05aa5667d575a4db0e506fe5f13bfdcfc1a3aea480576e5` |
| English v1 | `61056d35d2e286a2d766a176c81db658d02687b78980d5b7d7f823dbb70f6c2c` |
| Patch | `4e7e8f09ff3425b5c7a58fa64d7da66ad0ec644e329c04fd7ca4cefcdddf2b34` |
