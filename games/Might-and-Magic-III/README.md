# Might and Magic III: Isles of Terra

New World Computing, Inc. / Starcraft, Inc., 1992 (PC-9801 / PC-9821).

![Fountain Head dialogue with English word-wrapping](Dialogue.png)

![Live combat encounter against a Bubble Man in English](Combat.png)

![Character sheet with aligned four-column English attributes](Character.png)

![Weapon shop inventory in English](Shop.png)

![Options menu with redrawn Start New Game and Load Saved Game buttons](Menu.png)

![Title artwork](Title.png)

## What is translated

- **Main executable, text engine, and UI layouts (`MM3/MM3.EXE`):**
  - Relocates all `801` DGROUP text strings and `38` compiler-merged inner-table / shared-suffix strings (`912` verified 16-bit pointer slots across the resident segment, `13` Borland `FBOV` overlays, and `2` DGROUP pointer tables) with zero executable growth.
  - Adds a 64-byte English word-wrapping hook to the Text VRAM renderer to eliminate mid-word breaks across town dialogue, NPC greetings, signs, shrines, riddles, and dungeon scripts.
  - Shifts the Character Sheet four-column icon, highlight, mouse hitbox, and tab layout so full English labels (`Experience`, `Party Gold`, `Party Gems`, `Party Food`, `Resistances`, `Armor Class`, `Personality`) render cleanly without overlapping the `Item` / `Quick` / `Exch` / `Exit` sidebar, and fixes inventory header spacing (`Items of Paladin Sir Canegm`).
- **Complete scenario, town, dungeon, and spell text (`MM3/MM3.CC`):**
  - Translates all `1,931` text entries across `74` `.MAZ` and `.BIN` archive members (towns, dungeons, castles, caverns, pyramids, NPC dialogue, signs, riddles, spellbook entries, and ending script), recompressed with Haruyasu Yoshizaki LZHUF (`N=4096, F=60`).
- **Localized 4-plane graphics (`MM3/MM3.CC` & `MM3/DEMO.CC`):**
  - Redraws the `start.icn` Options Menu buttons (`Start New Game` / `Load Saved Game` in normal and pressed states) over reconstructed pink-marble button art and localizes `mess.vga` (`Enter the correct code!!` / `INCORRECT!!`). Native English title artwork, HUD logo, and icon buttons are preserved untouched.

## Good to know

- **Startup & controls:** Booting launches `MM3.EXE` automatically from `A:\MM3`. Press **Enter** or **Space** on the title screen for the Options Menu (**S** `Start New Game`, **L** `Load Saved Game`). Use arrow keys or mouse to move, **F1–F6** for character sheets, **I** Inventory, **Q** Quick Reference, **C** Cast a Spell, **M** Automap, and **Tab** for the Control Panel (**S** Save, **L** Load, **Q** then **Y** Quit to MS-DOS).
- **Save and load speed on real hardware:** The game copies save data in 4,000-byte chunks, so saving or loading takes roughly 19 seconds on real flash storage (CompactFlash/SD adapters) while the card pauses between writes. This is normal behavior from the original game engine.
- **FM music in NP2kai:** `MM3.EXE` probes ports `E0D0h`/`E0D2h` for a MIDI interface first and uses the FM chip only when none is present. To hear FM music in NP2kai instead of routing to an unconnected emulated MIDI port, set `USEMPU98 = false` under `[NekoProjectIIkai]` in `np2kai.cfg`.

## Testing

Guilds, temples, training grounds, wilderness regions beyond Fountain Head, dungeons, and the ending were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: boot, title, redrawn Options Menu, new-game creation, Fountain Head exploration, four-column Character Sheet, Inventory, Quick Reference, Cast a Spell, Automap, Hen's Outfitters weapon shop, Forty Winks Inn, Create Character, fountain dialogue and coin toss, live combat against a Bubble Man, Control Panel save/quit, and cold-reboot save reload.
- Checked on a PC-9821Cu10 (using the exact released HDI): opening, title, options, new game with typed name, Character Sheet, Inventory, Quick Reference, spell window, buying a Short Sword at the shop (`3000 -> 2985` gold), Inn party list, fountain coin toss, winning a fight against a Bubble Man, Automap, saving, quitting by key and click, full reset and save reload restoring gold and HP, display colors, and opening/town music matching NP2kai at the same tempo.

## Apply the patch

1. Start with an untouched copy of `Might and Magic III.hdi` from `Might and Magic III [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Might and Magic III (English).ips`](Might%20and%20Magic%20III%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `a7bc97c3dcf9fe99c45da6a6bb070e54a41ea5bc3d5ee3eddbdd4d7e3995b9b9` |
| English | `e927fec053b292307034f9bc054aeb41c49c962eb264bded7d8453bcd4136aee` |
| Patch | `72b0324cda46c2605097dd6809562d2cce196f91ec8ce3a95b60ba60e4b18039` |
