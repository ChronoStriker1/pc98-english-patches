# Mega lo Mania

Sensible Software / Imagineer.

![In-game help text in English](Help.png)

![Opening caption in English](Intro.png)

![Title screen](Title.png)

## What is translated

- All 12 opening captions and all 5 Japanese ending captions.
- All 50 in-game help messages, including inserted shield, weapon, god and people names.
- The warning when not ready for the final battle, plus opening and program error messages.

The title, credits, god selection, menus and final ending line were already in English.

## Good to know

- Play with a mouse. Click a god's **face** (not the name) to choose that god.
- Press `T` to toggle help messages on or off (off at start, as in the original).
- The game uses 11-letter passwords (`OPTIONS` → `SAVE`/`LOAD`) rather than save files. Japanese and English passwords are interchangeable.
- Fixes a bug in the Japanese version where pressing Return while the cursor sat on `LOAD` re-triggered code entry and discarded valid codes.
- Help messages use a custom narrow font so every box fits cleanly, and opening/ending captions stay slightly longer for reading time.
- MS-DOS and its startup messages remain in Japanese.

## Testing

This game has not been played from start to finish. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: full opening and credits, god selection, island play, options, research, weapons, army, mining, building, password save and cold-restart restore across multiple epochs; all 50 help messages across every inserted name (153 screens) and all four god endings verified on test copies.
- Checked on a PC-9821Cu10: starts cleanly through island gameplay (the game has no disk saves).
- A full campaign to the ending was not played by hand.

## Apply the patch

1. Start with an untouched copy of `Mega lo Mania.hdi` from `Mega lo Mania [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Mega lo Mania (English).ips`](Mega%20lo%20Mania%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `078c2dc98985c070d027753d7d4ca7c52914fbcdb7bed391138215e95ce6f555` |
| English v1 | `295bf1df4180f5beb45f7e8cf6b2b15c5a0b6ac43ffc1ecd36e7d7ff801c714f` |
| Patch | `a8a74024ff905b85bc2b2f73bd6077daee1b096824e7e3c65c482cde60b1a9e9` |
