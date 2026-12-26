# Might and Magic V: Darkside of Xeen (256-color)

New World Computing / StarCraft, 1994 (PC-9821).

![Castleview NPC dialogue in English](Dialogue.png)

![4-column Character Sheet in English](Character.png)

![Spellbook screen in English](Spellbook.png)

![Live 256-color Goblin combat](Combat.png)

![Title screen](Title.png)

## What is translated

- All 3,300 text entries across 4,099 locations in `DOX21\XEEN.EXE`, `DOX21\XEEN.DAT`, `DOX21\DARK.CC` (353 members: all NPC dialogues, Castleview and overworld/dungeon scripts, quests, mirror destinations, signs, spells, item/monster descriptions, and endings), and `DOX21\INTRO.CC`.
- Custom 76-byte x86 word-wrap hook in `XEEN.DAT` preventing mid-word line breaks across dialogues, quests, popups, and signs.
- Adjusted 4-column Character Sheet layout tables so full English stat labels (`Intellect`, `Personality`, `Endurance`, `Accuracy`, `Armor Class`, `Hit Points`, `Spell Points`, `Resistances`) display cleanly with zero icon overlap, while keeping colored first-letter hotkeys intact.
- Original 256-color title logo, 3D HUD frame, and UI button graphics were already English.

## Good to know

- **Requirements:** PC-9821 with 256-color PEGC graphics and extended memory (`VEM486.EXE /U`, tested with 13 MB).
- **Controls:** Hold keys for about a third of a second for reliable input. Arrow keys move/turn, `Space` interacts, `F1`–`F6` open Character Sheets, `M` Automap, `TAB` Control Panel (`S` Save, `Q` Quit). To confirm `Are you sure you want to quit?`, click the raised-thumb icon (`Y` and `Return` do nothing on that dialog).
- Uses BPS format because the hard-disk image is 31 MB (over the 16 MB IPS limit). MS-DOS and its drivers remain in Japanese.

## Testing

The full campaign was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai (PEGC 256-color): intro logo/subtitle, Title Menu, Start/Load menus, Slot 1 creation, Castleview opening (`Zelda the Herbalist`), Character Sheet, Inventory, Quick Reference, Spellbook, Quest Items, Automap (`North`), live Goblin combat, `Jethro the Cartographer` quest, Control Panel, saving (`DARK.CUR` and `DARK01.SAV`), quitting to DOS, and cold-restart reload.
- Checked on a PC-9821Cu10: started, created and saved a new game in Castleview, rebooted across a full reset, and reloaded the exact same view. Music was not confirmed on the Cu10; in NP2kai sound matches MS-DOS.
- Not tested in live play: full opening cutscene, towns/dungeons beyond Castleview, shops/tavern/bank/guilds, Clouds of Xeen linking, late-game quests, or endings.

## Apply the patch

1. Start with an untouched copy of `Might and Magic V - Darkside of Xeen (256-color version).hdi` from `Might and Magic V - Darkside of Xeen (256-color version) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Might and Magic V - Darkside of Xeen (256-color version) (English).bps`](Might%20and%20Magic%20V%20-%20Darkside%20of%20Xeen%20%28256-color%20version%29%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (31,177,216 bytes) | `1d79ce85321cf283aab44db49cd5f629a5a38796331e786f83d02ed105aed28d` |
| English | `17abfc5b540fbaa1230f050a11b41d0de4ad9bf702a3fade69e4430d64617548` |
| Patch | `4b58ef425f54032ac5271c8dbd4fb1956b9a1e19b23a0ab727ed52b5c88eef59` |
