# Alone in the Dark 2 (FD version)

Infogrames / Arrow Micro-Techs, 1994 (PC-9801).

![A letter page in English](Document.png)

![Inventory and action menu in English](Inventory.png)

![Story cutscene caption in English](Caption.png)

![Outdoor gameplay at the gate](Gameplay.png)

![Title screen](Title.png)

## What is translated

- Messages, item and action names, menu texts, and the parameter screen.
- All 19 letters, notes, and books (74 pages), including the torn papers in both halves, with even English letter spacing.
- All 29 story-picture captions and the telegram picture.
- The setup program (`AITDINST.EXE`, including its picture lettering and buttons) plus `STAY_DRV.EXE` and `REMV_DRV.EXE`.
- Two original spelling errors (`CATRIDGE` and `Dirve`) were corrected.

## Good to know

- Controls: arrow keys to move, `Return` to open the inventory, `Esc` for the game menu (save/load); left/right arrows turn letter/book pages.
- MS-DOS and its drivers remain in Japanese.
- One message (number 515) did not appear when forced on screen on both the Japanese original and the English disk.
- The setup program expects MS-DOS `FORMAT` to build a boot floppy, which this hard-disk image does not include.
- Uses BPS format because the hard-disk image is 20 MB (over the 16 MB IPS limit).

## Testing

The game was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening, main menu, parameter screen, New Game, opening cutscene, movement, inventory, game menu, saving, cold-restart reload, leaving to DOS, and `AITDINST.EXE` option screens; all 74 document pages, 29 captions, and the telegram were also verified on screen.
- Checked on a PC-9821Cu10: started under its own MS-DOS and `VEM486`, played, saved, rebooted across a full reset, and reloaded the saved game.
- Not tested in live play: later chapters beyond the opening area or the ending.

## Apply the patch

1. Start with an untouched copy of `Alone in the Dark 2 (FD version).hdi` from `Alone in the Dark 2 (FD version) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Alone in the Dark 2 (FD version) (English).bps`](Alone%20in%20the%20Dark%202%20%28FD%20version%29%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `5eca78fe3ffc009066758261bc045095dacc3bc7b5fe20f1db48fb94f3be95a5` |
| English | `eef064c4fb47295e8b10159b6e2ec49ed52153f0b4907958193e36f3132967a3` |
| Patch | `dcb41006cbe5bf6acb568f5558be170e84b89d4cd1194604e7f4491a18aacfb4` |
