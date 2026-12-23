# Sichuan

Tamtex / Irem, 1989–1990.

![Title screen in English](Title.png)

![Board gameplay in English](Gameplay.png)

![Victory screen with redrawn phrase](Victory.png)

## What is translated

- The large brush title, redrawn as **Sichuan**.
- Every menu, message, prompt, score box and result.
- All nine drawn victory and Time Out phrases.

Mahjong tiles keep their traditional faces, and the 360 built-in board names were already in English.

## Good to know

- Click a mouse button at the title for mouse play, or press a key for keyboard play (keypad `8`/`2`/`4`/`6` move, `7` left-click, `9` right-click).
- Click the top-right button for the menu (`Select File`, `Help`, `Hint`, `Try Again`, `Time Out`).
- Saving stores a board layout and records your best clear time for built-in or custom boards; tournament rankings reset on power-off, as in the original.
- MS-DOS, its startup messages and the tools on the disk remain in Japanese.

## Testing

Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, all menus, hint, time out, blocked board, complete one-player, challenge and tournament games, board save, best-time save and cold-restart reload; all nine drawn phrases verified on screen.
- Checked on a PC-9821Cu10: saved, cold-reset and reloaded cleanly.

## Apply the patch

1. Start with an untouched copy of `Sichuan.hdi` from `Sichuan [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Sichuan (English).ips`](Sichuan%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `279d3ef2a20a85f6ff8e2fb136ec57ca54b20c8137ed7bde3bb91c464b4557f7` |
| English v1 | `b6bf6feaffae616729236dedaef0b4cbcf9cb6c49041fc119f72a389b805f56f` |
| Patch | `dec2f53178ac120fd7a44b35b3777ec920554b28537cf05f31da4ba3de396523` |
