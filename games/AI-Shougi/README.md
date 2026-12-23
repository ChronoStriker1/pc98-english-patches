# AI Shougi

Hiroshi Yamashita / Something Good, 1993.

![A game in progress in English](Gameplay.png)

![File menu](Menus.png)

![Title screen](Title.png)

## What is translated

- All menus, settings, prompts, game messages, file windows, disk errors, the move list and the printed game record and board.
- The title screen, side logo (`AI SHOGI`), company strip (`Something Good Inc.`) and board rank labels (`1`–`9`).

## Good to know

- The wooden shogi pieces keep their traditional kanji (`K` King 王将/玉将, `R` Rook 飛車, `B` Bishop 角行, `G` Gold 金将, `S` Silver 銀将, `N` Knight 桂馬, `L` Lance 香車, `P` Pawn 歩兵, with `+` for promoted pieces).
- Move notation uses file then rank with the origin square in parentheses, such as `P-76 (77)`, `B-22+ (88)` for promotion and `B*55` for drops.
- Saved games (`.KIF`) use the same format as the Japanese version.
- `SHOGI.EXE` is unpacked on disk to make room for the English text; its built-in integrity check still works.
- MS-DOS and its drivers are still in Japanese.

## Testing

This game has not been played through every error condition. Testing was done in the NP2kai emulator and on a physical PC-9821Cu10.

- Checked in NP2kai: Title, every menu, games against the computer and between two players, promotion, drops, illegal drops, take back, suspend, resign, board editing, handicaps, save, overwrite, load, delete, replay, file and disk errors, printed record output and quit. Saved, restarted and loaded the save.
- Checked on a PC-9821Cu10: Boot, moves, function-key menus, saving, full reset and reloading the save.
- Not tested: a printer and a few rare error messages.

## Apply the patch

1. Start with an untouched copy of `AI Shougi.hdi` from `AI Shougi [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`AI Shougi (English).ips`](AI%20Shougi%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `34b515f3b44f961a5a22282c048a43963e26eadf8d3b7051478dab5838d15b2f` |
| English v1 | `21122bb619f8f009266f6baa12a5516a7ec62c6d151af58e27e980c69bdade53` |
| Patch | `e7ad879abbb8d750961f21a97fc21e27d12f399f505704b7035e8d7f9af72374` |
