# Quarterstaff: The Tomb of Setmoth

Infocom / StarCraft, Inc., 1990 (PC-9801 / PC-9821).

![Descending Passage with proportional English word-wrapping and full room name](Gameplay.png)

![Looking at the Skeleton illustration in the Cave Entrance](Skeleton.png)

![Character Profile window with aligned stats and resistances](Profile.png)

![Localized Action 1 pull-down menu and bottom toolbar](Menus.png)

![Room Hint and party status in English](Hint.png)

![Title artwork](Title.png)

## What is translated

- **Main executable, proportional word-wrapping, and long-name token expansion (`QS/QS.EXE`):**
  - Unpacks Microsoft EXEPACK (`3,424` MZ relocations), appends an 8 KB far segment, and localizes all `801` executable strings (the 74-entry verb/command table, all 66 picture captions, UI labels, dialogs, menus, profile strings, combat/action messages, and list separators).
  - Adds a proportional pixel-exact English word-wrapping hook measuring glyphs via the engine's own proportional font width routine to eliminate mid-word breaks across all room descriptions, hints, and dynamically formatted messages.
  - Adds a 2-byte token expansion hook across all 83 object, room, and menu names exceeding the original 15-character menu or 17-character struct buffers (`Ring of Cold Resistance`, `Small Leather Pouch`, `Descending Passage`, `Return on Item Select`, `Description Mode`, etc.), preserving full names and save-struct compatibility.
  - Adjusts bottom toolbar spacing, Profile window layout, and Load dialog width for clean English display.
- **Complete narrative, clues, and world tables (`QS/TXT.COD`, `QS/TXT.TXT`, `QS/OBJ.0..3`, `QS/ROO.0..3`, `QS/SPE.0..3`, `QS/CRE.0..3`, `QS/HD.BAT`):**
  - Translates all `660` XOR-encoded narrative/event/clue entries (preserving all control tags and puzzles including `ASTRAL`), all `408` objects, `116` Japanese room names, `46` special/pronoun entries, `36` creatures/characters across all four data sets, and `HD.BAT`. All 66 `.CP3` images are native English or text-free and preserved untouched.

## Good to know

- **Pre-existing saves in Slots 1 and 2:** The original hard-disk image already contains two late-game saves in Save 1 and Save 2 (`Titus`, `Eolene`, `Bruno`; Level 3 Graveyard and Gate). Saving into Slot 1 or Slot 2 overwrites those pre-existing saves; use Slot 3 if you want to keep them.
- **Closing prompts and windows:** `<MORE>` prompts and `"died!"` windows close with **Space** (not Return). The final closing window at the end of a game closes with **Return** or a mouse click (not Space).
- **Controls:** Supports mouse and keyboard (`A`–`K` for top-bar menus; bottom toolbar **P** Pass, **R** Repeat, **M** Mimic, **Enter** Return, **C** Cancel, **K** Keyword, **H** Room Hint, **Space** Profile; **System -> Save** to save and **System -> End Game** to exit cleanly to MS-DOS).
- **PC speaker samples on fast Pentium PC-98s:** Digitized speaker sounds use CPU busy loops from the original executable, so on fast Pentium PC-98 systems they play shorter than intended (this is from the original release, not the translation).

## Testing

Spells, recruiting, `ASTRAL`, and the dungeon levels between the first cave and the final rooms were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: boot, title, new game, all top-bar menus and toolbar spacing, Look/Skeleton, Pick Up `Small Leather Pouch` (token expansion), Profile, View Party, Room Hint, Keyword input, Descending Passage, Save 3 and cold-reboot reload, six late rooms from Saves 1 and 2, heat damage, the ending (`You Win !` and closing text), and `PC-9801-86` FM/OPNA audio parity against the original image.
- Checked on a PC-9821Cu10 (using the exact released HDI): title, new game, menus, Look, Take, Profile, Keyword, walls, next room, save, full reset, load, End Game, plus loading Save 1 to open the tomb, fight Setmoth with all three heroes until party defeat, and return cleanly to the library; verified music, speaker sounds, colors, and English text.

## Apply the patch

1. Start with an untouched copy of `Quarterstaff - The Tomb of Setmoth.hdi` from `Quarterstaff - The Tomb of Setmoth [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Quarterstaff - The Tomb of Setmoth (English).ips`](Quarterstaff%20-%20The%20Tomb%20of%20Setmoth%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `ffbb131ef6e84d56c8a2f0fafd2dfa198d78e8e3bfd070d1028d101e747be4ec` |
| English | `93e5294b7d2b2dfb1fd51d6b5cc2bc76b2fa8cfb12abdd3e4b516edf71d35173` |
| Patch | `81a90c00053a88d9b858d323b8e48d8ca4ce60e44f10a69e1291da15fc397c1b` |
