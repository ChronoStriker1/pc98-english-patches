# Phantasie IV: The Birth of Heroes

StarCraft / Winston Douglas Wood, 1990 (PC-9801).

![Pendragon Town screen in English](Town.png)

![Live combat encounter in English](Gameplay.png)

![Hall of Glory History narration in English](History.png)

![Character Battle Strategy screen in English](Strategy.png)

![Title screen and Select File menu](Title.png)

## What is translated

- `P4\P4.EXE` (Microsoft EXEPACK unpacked): all title, town, guild, character creation, roster, party, inventory, shop, bank, inn, fortune-teller, overworld, dungeon, spell, combat, strategy, save/load, and system strings, with proportional ASCII rendering, proportional 4-line History wrapping, and a widened 46-byte lore scroll viewer.
- All 21 dungeon and town event bytecode scripts (`P4\O-001`–`O-021`) with recalculated bytecode offsets (preserving all 10 English passwords).
- All 5 in-game lore scrolls (`P4\SCR1`–`SCR5`), paragraph-wrapped for the widened scroll viewer.
- Redrawn `EXIT` icon (`P4\ICON.PIX` #12); all 55 `.PKH` scene graphics were audited and already English or pure artwork.

## Good to know

- Controls: left-click doors, icons, and map directions (`QMOUSE -z`) or press the highlighted single-letter hotkeys (`N`, `G`, `H`, `A`, `B`, `I`, `M`, `L`, `F`, `P`, `S`, `SPACE`, `1`–`3`).
- Saving and quitting: use `S:System -> S:Save Game` (slots `1`–`3`, creating 6 files in `P4\`; the first save expands the `P4` directory by one cluster under MS-DOS). After `E:End Game -> M:Quit to MS-DOS -> O:OK`, click once on the goodbye box to finish returning to MS-DOS.
- MS-DOS 6.20, `VEM486.EXE`, and `QMOUSE` remain in Japanese.

## Testing

A full campaign was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title screen, Pendragon Town, Guild, character creation, Guild Roster, Form Party, Hall of Glory (`EXIT` icon and History slides), Armory Shop, Bank, Inn, Fortune-teller, overworld, Character Details Pages 1–2 (`Battle Strategy`), World Map, Party Info, live combat (`Mantis`), System/Save menu, Quit to DOS, and cold-restart reload.
- Checked on a PC-9821Cu10: started, created and saved a character, rebooted across a full reset, and reloaded the saved character cleanly. Music was not confirmed on the Cu10.
- Not tested in live play: interior `O-001`–`O-021` dungeon exploration, `SCR1`–`SCR5` scroll reading, mixed-race creation, Guild Training / Magic Training, spellcasting, later realms, or ending sequence.

## Apply the patch

1. Start with an untouched copy of `Phantasie IV.hdi` from `Phantasie IV [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Phantasie IV (English).ips`](Phantasie%20IV%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `53673a2d5631408392a751ceebc466b18730a791f2ce4097fe8971c627971382` |
| English | `16bcb1bc3c67da35ddf70f7b545e617543c23b87e3882fb3067798a6d353ae5e` |
| Patch | `9a7979dc40bee3af5de6588d7af6170f0947cd0f07094dfd95f116afb93cdf56` |
