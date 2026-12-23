# Darwin's Dilemma

Inline Design / André Ouimet (PC-98 Japanese release).

![Help page in English](Help.png)

![TeleSwap bar in English](TeleSwap.png)

![Title screen](Title.png)

## What is translated

- The three help pages: How to Move Creatures, How to TeleSwap and the Score Table.
- The TeleSwap bar and its Cancel button.
- All disk, file error and end-of-game messages.

The title picture, icons, evolution charts and ending were already in English and are unchanged.

## Good to know

- Play with a mouse. The disk starts by itself and needs no floppy disk.
- Help headings use the game's own serif font and the body uses its small evolution-chart font.
- Fixes a bug in the original "No disk is inserted." message where text drew slanted and ran past its box.
- MS-DOS, its startup messages and the tools on the disk remain in Japanese.

## Testing

This game has not been played from start to finish. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: Level 1 cleared with the mouse, saved on Level 2, cold-restarted and reloaded; all three help pages, TeleSwap, evolution charts, and every translated message (disk, file error, goodbye, Level 24 and ending reached via test copies).
- Checked on a PC-9821Cu10: saved, cold-reset and reloaded cleanly.
- Levels 2 to 24 were not played to their end.

## Apply the patch

1. Start with an untouched copy of `Darwin's Dilemma.hdi` from `Darwin's Dilemma [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Darwin's Dilemma (English).ips`](Darwin%27s%20Dilemma%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `6ee9b385295f17089c4d066da7fc7f9bfda4e61913efaeeac120e32e56dcf079` |
| English v1 | `283d1a069ec1559a80dd907095a5b5e310e551187ffb68fbac20cb98a118f69d` |
| Patch | `a206651054a1408f2214e4265a99845f328ae1519a24f202e412621c03a16b29` |
