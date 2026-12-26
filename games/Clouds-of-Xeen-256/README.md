# Might and Magic IV: Clouds of Xeen (256-color)

New World Computing / StarCraft, 1993 (PC-9821).

![Mayor Gunther dialogue in Vertigo in English](Dialogue.png)

![4-column Character Sheet in English](Character.png)

![Norman's Ironworks blacksmith weapon list in English](Shop.png)

![Live 256-color Slime combat in Vertigo](Combat.png)

![Title screen](Title.png)

## What is translated

- All `2,160` banked entries across `2,899` locations plus `24` Borland C++ suffix-merged DGROUP string constants and `2` full-width punctuation format strings across `COX21\XEEN.EXE`, `COX21\XEEN.DAT`, and `COX21\XEEN.CC` (`87` patched members: all NPC dialogues, Vertigo and overworld/dungeon scripts, quests, mirror destinations, signs, spells, tavern rumors, Crodo opening narration, and endings).
- Custom `76`-byte x86 word-wrap hook in `COX21\XEEN.DAT` preventing mid-word line breaks across dialogues, quests, popups, and signs.
- Adjusted 4-column Character Sheet layout tables so full unabbreviated English stat labels (`Might`, `Intellect`, `Personality`, `Endurance`, `Speed`, `Accuracy`, `Luck`, `Age`, `Level`, `Armor Class`, `Hit Points`, `Spell Points`, `Resistances`, `Skills`, `Awards`, `Experience`, `Party Gold`, `Party Gems`, `Party Food`, `Condition`) display cleanly with zero icon overlap, while keeping colored first-letter hotkeys intact.
- Original 256-color title logo, 3D HUD frame, and UI button graphics were already English.

## Good to know

- **Requirements:** PC-9821 with 256-color PEGC graphics, extended memory (`VEM486.EXE /U`), and NEC's `AVGDRV.SYS` driver (included in `\DOS` on the disk image).
- **Controls:** Press `Esc` during the opening intro to reach the title screen, then any key for the options menu (`S` Start a New Game, `L` Load a Saved Game, `C` Credits). In play: arrow keys move/turn, `Space` interacts, `F1`–`F6` open Character Sheets (`I` toggles Inventory), `I` Game Info, `Q` Quick Reference, `C` Cast Spell, `V` Quest Items, `M` Automap, `TAB` Control Panel (`S` Save Game, `Q` Quit to MS-DOS).
- Uses BPS format because the hard-disk image is 20 MB (over the 16 MB IPS limit). MS-DOS and its drivers remain in Japanese.

## Testing

The full campaign was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai (PEGC 256-color): Crodo intro subtitle, Title screen, Title Menu, Save Game Menu, Slot 1 creation, Difficulty menu, Vertigo start, Game Info, 4-column Character Sheet, Inventory, Quick Reference, Spellbook, Quest Items, Automap (`West`), live Slime combat, Norman's Ironworks Blacksmith and Browse Goods, Mayor Gunther word-wrapped dialogue, Control Panel, saving (`COX21\XEEN.CUR` and `COX21\XEEN01.SAV`), quitting to DOS, and cold-restart reload.
- Checked on a PC-9821Cu10: loaded a save, turned to a new view, saved again, rebooted across a full reset, and reloaded the exact same view with correct colors and readable text; opening music matched NP2kai.
- Not tested in live play: full opening cutscene past Crodo's narration, Character Creation inside the Inn, towns/dungeons beyond Vertigo, Tavern/Bank/Temple/Training/Guild interiors, late-game quests, endings, or sound effects separately.

## Apply the patch

1. Start with an untouched copy of `Might and Magic IV - Clouds of Xeen (256-color version).hdi` from `Might and Magic IV - Clouds of Xeen (256-color version) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Might and Magic IV - Clouds of Xeen (256-color version) (English).bps`](Might%20and%20Magic%20IV%20-%20Clouds%20of%20Xeen%20%28256-color%20version%29%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `b3dd3ee7637ef0accdd68ee035719e7838987d9bd67e14adf99eb6381b0c2994` |
| English | `af2cc5e3846c2bc4af8b52297d5e24baae70d610533875edec444b67d362e74c` |
| Patch | `d086a19a99d3dc6e93549030e99eca1826916a922983b586c8a6717902ec33b3` |
