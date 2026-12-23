# Alone in the Dark

Infogrames / Arrow Micro-Techs, 1994 (16-color PC-9801 version).

![A book page in English](Book.png)

![Options menu](Options.png)

![Title screen](Title.png)

## What is translated

- Both character introductions (Edward Carnby and Emily Hartwood).
- All 18 books, letters, diaries and parchments in full.
- All menus, actions, item names and in-game messages.

## Good to know

- This translates the Japanese PC-98 text. It is not the script of the English MS-DOS release, so some names and wording differ.
- The title screen, pictures and credits were already in English; layout and spelling fixes were applied to the credits.
- The book reader now uses normal word spacing and an even left margin, and the options menu is shifted right so it no longer overlaps the preview picture.
- Saves use the same format as the Japanese version. The game shows no confirmation message after saving, matching the original.
- MS-DOS and its drivers are still in Japanese.

## Testing

This game has not been played from start to finish. Testing was done in the NP2kai emulator and on a physical PC-9821Cu10.

- Checked in NP2kai: Title, credits, menus, both character introductions, the attic, finding and reading books, inventory, options, save, load and quit. All 165 pages of the 18 books and letters and all 204 messages were drawn in the game. Saved, restarted and loaded the save.
- Checked on a PC-9821Cu10: Boot, Emily's introduction, attic gameplay, saving, full reset and reloading the save.
- The ending was not reached.

## Apply the patch

1. Start with an untouched copy of `Alone in the Dark (16-color PC-9801 version).hdi` from `Alone in the Dark (16-color PC-9801 version) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Alone in the Dark (English).ips`](Alone%20in%20the%20Dark%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `4fbba70b3eb6e9d5665a10a7f5f4247a6f3a70955eec73bfbc0f5a7c5b7d8498` |
| English v1 | `5cda390a348e0b3070eadd2b0a2373f30c348af497db9956b4b92761d3bda294` |
| Patch | `f42e75cb43abd3e06ad02ab9f5f5785975d97092145bec61f485793de8dd12a4` |
