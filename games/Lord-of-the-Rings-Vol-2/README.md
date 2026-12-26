# The Lord of the Rings, Volume II: The Two Towers

Interplay / Electronic Arts Victor, 1993 (PC-9801). Japanese title: *Yubiwa Monogatari, Dai-2-kan: Futatsu no Tou*.

![Meeting Dorlas of the Rohirrim in English](Gameplay.png)

![Aragorn attributes panel during the Eastemnet ambush](Attributes.png)

![Latin keyword entry grid asking about EAST EMNET](Keyword.png)

![Dorlas reply about Eastemnet in English](Dialogue.png)

![Redrawn The Lord of the Rings Volume II title screen](Title.png)

## What is translated

- All `2,635` banked entries across `3,529` locations plus `1` unbanked executable string (`Man`), covering opening and ending subtitles, all eight map script and paragraph banks, NPC conversations, dialogue keywords, NPC names (`NPCS.DAT` and `NNPCS.DAT`), items, skills, spells, commands, status panels, save/load prompts, and game installer text.
- Redrawn illustrated title logo and subtitle (`The Lord of the Rings / Volume II: The Two Towers`) in the game's native RLE format and 16-color palette with reconstructed cliff rock and filigree frame borders.
- Executable enhancements: uses the game's original proportional Latin alphabet with English word wrapping, a 94-token on-the-fly dual-tile compression table keeping all eight map paragraph banks smaller than the original Japanese data, a 39-entry Latin letter/number keyword entry grid with space- and case-insensitive matching, and fixes for opcode 67 length plus three original `MAP2.DAT` script defects across all `874` verified branch destinations.

## Good to know

- **Controls:** Press `1` for a new game, `2` to continue, or `3` to quit; `Esc` skips the opening sequence. Walk with the arrow keys and right-click for the command bar. `V` shows attributes, `U` then `2` lists items, `L` lists party leaders, and `T` opens the talk menu.
- **Asking questions:** Use `T` then `3`, pick an NPC, press `Q`, type an English keyword, and press `Enter` (case and spaces do not matter; e.g., `NEWS`, `EAST EMNET`, `SARUMAN`).
- **Saving and quitting:** Press `O` then `2` to save (choose a slot and confirm with `1`). Press `O` then `4` then `Y` to quit to DOS.
- MS-DOS and its utilities remain in Japanese.

## Testing

Later chapters and endings were checked structurally, not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening One Ring poem, Eastemnet Orc ambush, attributes, inventory, live Orc combat, party leaders, Dorlas encounter and conversation, Latin keyword grid (`NEWS`, `EAST EMNET`), saving to slot 1 (`SAVEMAP.21`, `NPCS.21`, `DATA.21`), quitting to DOS, cold-reboot reload restoring the party beside Dorlas, and live `SARUMAN` keyword response.
- Checked on a PC-9821Cu10: started a new game, saved after the opening fight, rebooted across a full reset, and loaded back in the exact same position with mouse menus working; title art looked right on the monitor and title music matched NP2kai.
- Not tested in live play: later chapters, endings, or sound effects separately.

## Apply the patch

1. Start with an untouched copy of `Yubiwa Monogatari (Lord of the Rings) Dai-2-kan - Futatsu no Tou.hdi` from `Yubiwa Monogatari (Lord of the Rings) Dai-2-kan - Futatsu no Tou [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Lord of the Rings Vol. 2 (English).ips`](Lord%20of%20the%20Rings%20Vol.%202%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `714afcb762dc2c288e0a085d5d050ca3e85b6d3357b7e5ec72a11b76d303c8fa` |
| English | `9c7d8d0a782d5628821f72bd08ab7035d7341bd6b2a4a67e6dce53156b4a3f6a` |
| Patch | `29ecbbdbe3de0fe266cbd0799918b995a8be46395a510edf2d012c0ab98ec0b5` |
