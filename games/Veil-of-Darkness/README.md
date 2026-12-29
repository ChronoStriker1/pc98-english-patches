# Veil of Darkness: Norowareta Yogen

Event Horizon Software / Strategic Simulations, Inc. / Ving, 1993 (PC-9801 / PC-9821).

![Kiril portrait dialogue with clickable red-underlined English keywords](Dialogue.png)

![Disk Menu with clickable English commands](DiskMenu.png)

![Expanded Inventory and Character HUD in English](Inventory.png)

![Opening airplane cutscene over the Carpathian Mountains with English subtitles](Intro.png)

![Opening bedroom dialogue with player name expansion](Bedroom.png)

![Title screen](Title.png)

## What is translated

- **Native Event Horizon proportional English font engine (`VEIL\CODE.1` & `VEIL\CODE.2`):** Restores and hooks the original proportional English bitmap fonts (`RESOURCE[0]`, `RESOURCE[1]`, `RESOURCE[23..25]`) while preserving all PC-98 256-color PEGC graphics and animations.
- **All `2,197` audited rows plus unextracted disk strings across `VEIL\JTEXT`, `VEIL\JA`, `VEIL\KA`, `VEIL\CODE.1`, `VEIL\CODE.2`, `VEIL\VEIL.COM`, and `VEIL\SETUP.EXE`:** All dialogue, narration, examination popups, combat/status messages, prophecy verses, all 269 Ask-About display/lookup keywords with case-insensitive English typing, clickable red-underlined topics, `@` player-name expansion, Backspace input for Name/Save/Ask-About prompts, HUD weight/status labels, all three in-game books (*The Crystal Innate*, *Book of Souls*, *Etheric Rites*), and setup/startup messages.
- **Artwork:** `VEIL\RESOURCE` title logo, credits, icons, maps, parchments, `VEIL\RES1` ending cutscenes, and `VEIL\VING.SCR` exit splash were already native English and are preserved untouched.

## Good to know

- **Controls:** Hold left-click to walk; left-click characters, doors, or items to talk/interact; right-click to examine or take; drag the HUD divider bar up/down to expand or collapse the inventory sheet. Click underlined topics or type keywords directly into Ask-About, Name, and Save prompts (`Backspace` supported, case-insensitive). Press `Esc` during the intro to jump to the Main Menu.
- **Saving & quitting:** Click the red floppy disk icon (top-right of HUD) -> select or type `save` -> saves to `A:\VEIL\SAVES\`. To exit cleanly to DOS (`A:\VEIL>`), open the Disk Menu -> `game` -> `quit` -> press `Y`.
- **Sound:** Digitized sound effects require the PCM hardware of a `PC-9801-86` sound board; on a PC-9821Cu10 without an 86 board, they are silent under plain MS-DOS (FM music plays normally).

## Testing

Combat, the village, later areas, and the ending were not played through on real hardware. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: full intro sequence and 3-line subtitles, Main Menu and Combat Mode selection, name entry (`Chrono`) with Backspace, opening bedroom sequence with Deidre, expanded Inventory HUD, Estate Hallway, First-Floor Foyer, Kiril's Study dialogue with clickable red keywords and typed Ask-About queries, Disk Menu, save to `A:\VEIL\SAVES\d200.sav`, cold-reboot reload restoring Kiril's Study and inventory, Game Options -> `quit` -> clean exit to `A:\VEIL>`, and bit-exact `PC-9801-86` FM/OPNA audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): opening, first room, hall, foyer, save and reload after a full restart, and quit back to the library.

## Apply the patch

1. Start with an untouched copy of `Veil of Darkness - Norowareta Yogen.hdi` from `Veil of Darkness - Norowareta Yogen [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Veil of Darkness - Norowareta Yogen (English).ips`](Veil%20of%20Darkness%20-%20Norowareta%20Yogen%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `d208c8fdfa19ac49448f7e3e799146f0fd856ce58ee5f80e345c9fc53a5c5d0b` |
| English | `a6058c4fc31bedb38ac27ded0ee9af5fb69932ed2d33cc7eab50c8089b9227e1` |
| Patch | `ca733fa4cc94f00e70122ffc5e92b893da16aeb88e848856528b7c34fcb97134` |
