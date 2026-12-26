# Might and Magic IV: Clouds of Xeen (16-color)

New World Computing / StarCraft, 1993 (PC-9801 / PC-9821).

![Mayor Gunther dialogue in Vertigo in English](Dialogue.png)

![4-column Character Sheet in English](Character.png)

![Norman's Ironworks blacksmith weapon list in English](Shop.png)

![Live 16-color Slime combat in Vertigo](Combat.png)

![Title screen](Title.png)

## What is translated

- All `2,157` banked entries across `2,806` locations plus `24` Borland C++ suffix-merged DGROUP string constants and `2` full-width punctuation format strings across `XEEN\XEEN.EXE` (relocated cleanly inside original DGROUP spans with zero file growth) and `XEEN\XEEN.CC` (`87` members: all NPC dialogues, Vertigo and overworld/dungeon scripts, quests, mirror destinations, signs, spells, tavern rumors, Crodo opening narration, and endings).
- Custom `76`-byte x86 word-wrap hook in `XEEN\XEEN.EXE` preventing mid-word line breaks across dialogues, quests, popups, and signs.
- Adjusted 4-column Character Sheet layout tables so full unabbreviated English stat labels (`Might`, `Intellect`, `Personality`, `Endurance`, `Speed`, `Accuracy`, `Luck`, `Age`, `Level`, `Armor Class`, `Hit Points`, `Spell Points`, `Resistances`, `Skills`, `Awards`, `Experience`, `Party Gold`, `Party Gems`, `Party Food`, `Condition`) display cleanly with zero icon overlap, while keeping colored first-letter hotkeys intact.
- Original 16-color title logo, 3D HUD frame, and UI button graphics were already English.

## Good to know

- **Requirements:** Standard PC-98 16-color mode with extended memory (`VEM486.EXE /U`, tested with 13 MB in NP2kai).
- **Controls:** Press `Esc` during the opening intro to reach the title screen, then any key for the options menu (`S` Start a New Game, `L` Load a Saved Game, `C` Credits). In play: arrow keys move/turn, `Space` interacts, `F1`–`F6` open Character Sheets (`I` toggles Inventory), `I` Game Info, `Q` Quick Reference, `C` Cast Spell, `V` Quest Items, `M` Automap, `TAB` Control Panel (`S` Save Game, `Q` Quit to MS-DOS).
- MS-DOS and its drivers remain in Japanese.

## Testing

The full campaign was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai (16-color mode): Crodo intro subtitle, Title screen, Title Menu, Save Game Menu, Slot 1 creation, Difficulty menu, Vertigo start, Game Info, 4-column Character Sheet, Inventory, Quick Reference, Spellbook, Quest Items, Automap (`West`), live Slime combat, Norman's Ironworks Blacksmith and Browse Goods, Mayor Gunther word-wrapped dialogue, Control Panel, saving (`XEEN\XEEN.CUR` and `XEEN\XEEN01.SAV`), quitting to DOS, and cold-restart reload.
- Checked on a PC-9821Cu10: started a new game in Vertigo, saved in slot 1, rebooted across a full reset, and reloaded the exact same view; opening music matched NP2kai at the same tempo.
- Not tested in live play: full opening cutscene past Crodo's narration, Character Creation inside the Inn, towns/dungeons beyond Vertigo, Tavern/Bank/Temple/Training/Guild interiors, late-game quests, or endings.

## Apply the patch

1. Start with an untouched copy of `Might and Magic IV - Clouds of Xeen (16-color version).hdi` from `Might and Magic IV - Clouds of Xeen (16-color version) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Might and Magic IV - Clouds of Xeen (16-color version) (English).ips`](Might%20and%20Magic%20IV%20-%20Clouds%20of%20Xeen%20%2816-color%20version%29%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `ad6dbd8d70018865a25359e2e0bb4d871afb26bf9e54a907bd61ffde9e9539c2` |
| English | `19bdd96d8b8d33ee2cfd3e18aa21dfc1d0f46588df970d5951d6b43c964a22cf` |
| Patch | `8207fc8ac9d46d52e6b4498a1ac008844e60eeb3f5c6331c69346e5169f63e88` |
