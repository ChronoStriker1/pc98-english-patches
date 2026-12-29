# Call of Cthulhu: Shadow of the Comet

Infogrames / Electronic Arts Victor, 1995 (PC-9801 / PC-9821).

![Harbor portrait dialogue with Dr. Cobble in English](Dialogue.png)

![Dialogue choices outside Dr. Cobble's house in English](Porch.png)

![Reading the Telegram in Parker's bedroom in English](Telegram.png)

![Word-wrapped Notebook diary page in English](Diary.png)

![In-game Inventory window in English](Inventory.png)

![Title card in 256-color mode](Title.png)

## What is translated

- **All `1,826` audited strings across all 8 sub-tables of `CTU\JJJ.CC4` plus all `52` strings in `CTU\CTU.EXE`:** Setup menus (`Game Setup`, `Display`, `Sound Card`, `SB16 IRQ`, `SB16 DMA` with relocated 32-bit pointers and zero abbreviations), system prompts, item names, all 30 Notebook/Diary entries (word-wrapped cleanly for the 24–25 column parchment book pages with zero orphan lines), all 10 Town Map location nameplates (`Cobble residence`, etc., within the 20-byte stack stride), and all dialogue tables.
- **Engine buffer fixes (`CTU\CTU.EXE`):** Raised internal heap allocation and load limits for `JJJ.CC4` Table 1 (item names) from `0x898` to `0x1000` and Table 0 / dialogue scratch buffers from `0x3E8` to `0x800` so longer English strings never overflow.
- **Artwork:** All `.RAW` screens, title cards, credits, and icon menus were audited and are already native English or textless icons.

## Good to know

- **Setup:** First boot prompts for **Display** (`256-color graphics mode(31Khz)` recommended on PC-9821 / PEGC) and **Sound Card** (`Use type 86 sound`). Subsequent boots default to `PLAY with last setup`.
- **Controls:** Arrow keys to move/navigate, `Space` to advance dialogue, `Enter` to confirm, `Esc` to skip intro/close menus, `Tab` for Action Bar, `T`/`G`/`U`/`L` for Talk/Get/Use/Look, `O` for Inventory (`Enter` then `U` to use/read), `I` for Notebook/Diary, `M` for Town Map, and `D` for Disk/Options Menu (`Save`, `Load`, Sliders, `EXIT`).
- **Leaving the bedroom:** To leave Parker's bedroom at the start, Parker must read the Telegram **and** take and read "Lord Boleskine's diary" from the dresser by the door (otherwise he says `"No, I feel as if I'm forgetting something."`).
- **Sliders & sound:** In the slider menu, `Enter` keeps a change and `Esc` drops it (same under MS-DOS). Under plain MS-DOS, the original PC-9801-86 driver plays 8,000 Hz digitized effects at 5,513 Hz so they sound slower (this is present in the Japanese original, not caused by the translation). On a PC-9821Cu10 without a real 86 board, the effects slider works while the music slider does not.
- **Town Map:** The map displays locations, though arrow keys do not move Parker across it (same under MS-DOS).

## Testing

The story after the first walk through town, Sound Blaster 16, and MIDI were not played through on real hardware. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: setup menus, 256-color opening and title cards, harbor & porch dialogue choices, Parker's bedroom, trunk inspection, Telegram, Inventory, Diary, leaving the bedroom into town, Miss Picott's dialogue, Dead Horse Inn (outside), forest, 16-color mode (random input), 10 random-input runs without a fault, save in slot 1, cold-reboot reload restoring exact room state, clean DOS exit, and `PC-9801-86` FM/OPNA audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): setup menus, 256-color opening, harbor, Dr. Cobble & Mayor Arlington dialogue, both porch choices, carriage ride, Parker's room, Telegram, Boleskine's diary, house, pharmacy, town square, map, notebook, action bar, save, `EXIT` twice, reload after a full reset, and matching music and surf audio.

## Apply the patch

1. Start with an untouched copy of `Call of Cthulhu - Shadow of the Comet.hdi` from `Call of Cthulhu - Shadow of the Comet [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Call of Cthulhu - Shadow of the Comet (English).ips`](Call%20of%20Cthulhu%20-%20Shadow%20of%20the%20Comet%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `cbd5674f9c78393ba075b6ff7995993b8417a27cb545d850c89eb7055760c35c` |
| English | `88efa26ad0bb35868f6bdc4fe9b86bc005ab269263d559f564549cb2829e3fa9` |
| Patch | `f1bca12c571c323b9de391a966f8f1d020eaddfda5d9377683ab1809b13dc038` |
