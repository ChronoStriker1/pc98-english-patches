# Flappy Plus

dB-SOFT, 1990.

![Stage 1 gameplay](Gameplay.png)

![Error message in English](Message.png)

![Title screen](Title.png)

## What is translated

The game itself was already in English (title, menus, stage select, play screens, `GAME OVER`, ending and credits). This patch translates all ten Japanese error messages in `FLAPPY.EXE`, covering EMS memory, main memory, missing or damaged files, and saving.

## Good to know

- Arrow keys or numeric keypad `2`/`4`/`6`/`8` move; `Space` chooses in menus and throws mushrooms (Return does not confirm menus); `Home` pauses; `F1` restarts the stage; `Esc` saves and quits to DOS.
- `CONTINUE` deletes the saved game when loaded, as in the original.
- The walls of some stages form Japanese characters (such as stages 31, 39 and 57); these are part of the puzzles and are unchanged.
- Only `FLAPPY.EXE` is changed; MS-DOS and its drivers remain in Japanese.

## Testing

This game has not been played through all 200 stages. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: stage 1 solved, stage 2 started, mushroom, pause, give up, game over, configuration, stage list, save and cold-restart reload; all ten error messages and the ending verified on test copies.
- Checked on a PC-9821Cu10: saved, cold-reset and reloaded cleanly.
- The other 199 stages were not solved.

## Apply the patch

1. Start with an untouched copy of `Flappy Plus.hdi` from `Flappy Plus [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Flappy Plus (English).ips`](Flappy%20Plus%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `3a2b04819cd3cde304acfb24ee90d3032e374702beec6bcc021d152b4f40adb3` |
| English v1 | `1e01681a72e29badeadf3679f9487b833921d7c43ee9c1db215379a8538f8dec` |
| Patch | `f0babea95de4729de47787535d86fd9beebe69ba20d59ac51192959bdb4d156c` |
