# Puyo Puyo 2

Compile.

![Mode selection, a biography, a rule screen and a tutorial in English](Gameplay.png)

![Title screen](Title.png)

## What is translated

- All modes, rules, options, tutorials, the rule editor and high scores.
- All 34 opponent biographies and the messages during a match.

## Good to know

- The title logo stays in Japanese.
- **Extra change:** the patch adds one file, `SCORE.DAT`, with the default options and high scores. It is there for Relay98, my own private setup for running these games, and is not part of the translation. The original game creates this file itself the first time it runs, and the options screen looks the same either way. If something odd happens on your PC-98 or emulator, this might be why, so please [open an issue](https://github.com/ChronoStriker1/pc98-english-patches/issues).

## Testing

This game has not been played from start to finish. Testing was done in the NP2kai emulator.

- Checked: Title, mode select, opponent select, biographies, a match, pause, rule and level select, Edit Mode, tutorials, high scores and options.
- Changed options were still there after a restart.
- The tower was not finished. The real ending was not reached.

## Apply the patch

1. Start with an untouched copy of `Puyo Puyo 2.hdi` from `Puyo Puyo 2 [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Puyo Puyo 2 (English).ips`](Puyo%20Puyo%202%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `1317a0a34227a7e8e76f7682a43cb89616625a1e942977bb669163133b4c5c6d` |
| English v1 | `8b6f9b07013c1b60c14a48359766f6355e8073297d08731afda3439adf21156e` |
| Patch | `d326e5f322d1a2f737736ea8b846aef12073e25bf2784ddbdfa0c06c10be9b95` |
