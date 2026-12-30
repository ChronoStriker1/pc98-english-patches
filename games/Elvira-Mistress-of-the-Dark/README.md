# Elvira: Mistress of the Dark

Horror Soft / Acclaim Japan, 1992 (PC-9801 / PC-9821).

![Elvira dialogue in Castle Killbragant with English word-wrapping](Dialogue.png)

![Guard Captain interrogation dialogue in English](GuardCaptain.png)

![Spell Book recipe list redrawn in the original 6x8 serif bitmap font](SpellBook.png)

![Castle library item examination in English](Library.png)

![Localized Pause menu parchment overlay](Pause.png)

![Localized Japanese Version Staff credits with dark outline](Credits.png)

## What is translated

- **Adventure script and dialogue database (`ELVIRA/GAMEPCJ.DAT`):**
  - Translates all `666` Japanese entries out of `688` total strings (`22` existing ASCII/engine strings preserved untouched), preserving inline `Yes`/`No` click columns, seamless split-line joins, and canonical Horror Soft spell and recipe names matching `ELVIRA/34.GR2`.
- **Main game executable (`ELVIRA/RUNV98.EXE`, unpacked from LZEXE 0.91):**
  - Re-enables Horror Soft's native word-boundary English wrapper across `43` half-width columns so sentences wrap cleanly inside the parchment text box without mid-word splits or right-border clipping.
  - Translates all `12/12` system panel prompts (`Game paused` / `Continue` / `Quit`, `Are you sure?`, overwrite confirmations, Save/Restore filename prompts, disk-swap, and error panels) while keeping all `158/158` MZ relocation entries intact.
  - **v2 31 kHz raster palette split fix:** Measures the live display frame rate in the vertical-sync handler so the mid-screen 16-color palette swap lands on the exact dividing line on both 24 kHz and 31 kHz PC-98 monitors (fixing the original Japanese game's blue panel tint at 31 kHz).
- **Hard-disk installer (`ELVIRA/INSTALL.EXE`):**
  - Translates all `15/15` Japanese installer prompts in-place with all `6/6` MZ relocations intact.
- **Localized graphics (`ELVIRA/34.GR2`, `ELVIRA/33.GR2`, `ELVIRA/66.GR2`):**
  - `34.GR2`: Redraws all `25` spell book recipes in the game's original `6×8` serif bitmap font aligned to original hitboxes.
  - `33.GR2`: Localizes the Japanese Version Staff credits with a crisp dark outline over the castle wall while preserving the original English credits untouched.
  - `66.GR2`: Replaces the 6-line Japanese ending screen with bold 2-pixel-stroke English ending text.
- **v2 text refinements:** Removes duplicate trailing periods on ten item descriptions, adjusts punctuation on one item remark, and restores a missing opening quotation mark in Elvira's Spell Book dialogue. Saves from v1 work in v2.

## Good to know

- **Controls:** Mouse-driven (`QMOUSE`). Press Enter at `SOUND SELECT` for `FM Sound Board` (or choose Internal Speaker / MIDI LA / MIDI GM). Click an inventory or room item icon first to highlight valid verbs on the right panel, then click the verb. Use `SAVE` / `RESTORE` to save/load by filename and `PAUSE` → `Quit` → `Yes` to exit cleanly to DOS.
- **NP2kai display setting:** Enable **Real Palettes** (`np2kai_realpal = ON`) in NP2kai so the mid-frame 16-color palette switch renders both the scene artwork and lower status panel with accurate colors.
- **Virgin save state:** Only the `6` localized files are modified; all other `133` files are preserved untouched with zero leftover save files.

## Testing

A full playthrough to the ending, mixing a spell from ingredients, `INSTALL.EXE`, Internal Speaker / MIDI LA / MIDI GM, and booting the image's bundled MS-DOS on real hardware were not tested. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: full boot through `SOUND SELECT`, title, Castle Killbragant gatehouse, Guard Captain capture, cell rescue, Elvira dialogue, courtyard, library, item examination, saving and cold-boot `RESTORE`, `PAUSE` → `Quit` → `Yes`, spell list, ending screens, credits, "Do you want to play again?", 24 kHz and 31 kHz raster palette split timing across timer modes, 12 randomized input runs without fault, `158/158` + `6/6` MZ relocation integrity, and `PC-9801-86` FM/OPNA audio parity against the original disk image.
- Checked on a PC-9821Cu10 (31 kHz monitor, using the exact released v2 HDI): verified scene and panel colors on real hardware, title, gatehouse, captain, cell, item descriptions, a won battle (`BLOCK`, `PARRY`, `LUNGE`, `HACK`), save reload after a full restart, music tempo parity, and clean exit via `PAUSE` → `Quit` → `Yes` (the final credit-outline color adjustment was rechecked at title and gatehouse on Cu10 and verified visually in NP2kai).

## Apply the patch

1. Start with an untouched copy of `Elvira - Mistress of the Dark.hdi` from `Elvira - Mistress of the Dark [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Elvira - Mistress of the Dark (English).ips`](Elvira%20-%20Mistress%20of%20the%20Dark%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `4f737efb7c7c6cc8151608c48c1af2a6f1313f2369117f1d1e89237e1d2f7737` |
| English | `6ed188d81d081a6352a5dede6549b3756ef72232e047841e8812e7df9f927dfa` |
| Patch | `7884b60652a9839486140d254daaeed33efe6c506d1efdb9dd10a70027c47716` |
