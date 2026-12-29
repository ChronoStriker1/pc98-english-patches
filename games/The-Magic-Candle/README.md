# The Magic Candle

Mindcraft Software / StarCraft, Inc., 1991 (PC-9801 / PC-9821).

![King Rebnard's Throne Room quest briefing with proportional English word-wrapping](Gameplay.png)

![Castle Deruvia 20-topic Knight inquiry menu and dialogue in English](Dialogue.png)

![Character Sheet with aligned attributes, health, and equipment in English](Character.png)

![Port Avur Supply Shop purchase and discount dialogue in English](Shop.png)

![Overworld of Pheron outside Castle Deruvia with English status under the hero portrait](Overworld.png)

![Settings window inside Castle Deruvia in English](Settings.png)

## What is translated

- **Main executable, proportional word-wrapping engine, and UI geometry (`MCANDLE/MCANDLE.EXE`):**
  - Relocates the Borland Turbo C stack/8087 segment (`SS` `0x5000 -> 0x5300`) to open a 12 KB initialized string/code pool inside `DGROUP` with zero executable growth, and expands runtime script buffers (`_LVARBUF` `0x2000 -> 0x4000`, `_RVARBUF` `0x1000 -> 0x2000`).
  - Translates all `519` banked executable strings plus `"A:New Game"`, relocating the `251`-entry word table, `246`-entry command table, UI/status/menu strings, direction table, and `On`/`Off` labels.
  - Installs a proportional pixel-exact English word-wrapping hook measuring glyphs with the game's own font width routine against the live dialogue box width, with automatic pagination.
  - Adjusts Main Menu, target prompt (`"What or whom?"`), Settings, and Character Sheet layout geometry and ensures all portrait status words (`O.K.`, `Crazed`, `Poison`, `Ill`, `Spent`, `Tired`, `Hungry`, `Starving`, `Dead`) fit strictly within the 64-pixel portrait window without wrapping or overwriting the portrait.
- **All 40 code overlays (`MCANDLE/P*.MCO`):**
  - Translates all `138` overlay strings and tables across shops, inns, guilds, combat, knights' hall, road encounters, hero rename prompt, and location titles.
- **All 96 dialogue, town, and world script files (`MCANDLE/*.MCV`, `MCANDLE/X/*.MCV`), default hero data, and batch launchers (`NEWGM1.MCS`, `MC*.BAT`):**
  - Translates all `3,664` script entries across all six `.MCV` categories and localizes the default hero name (`Lukas`) and DOS batch prompts. All game graphics are native English or text-free and preserved untouched.

## Good to know

- **Controls:** Supports both keyboard and mouse. Use the **Arrow keys** to move on the map, **Space** (or right-click) to open/close the command popup (`A` Ask, `B` Buy in shops, `I` Inspect, `M` Magic, `R` Recall, `U` Use, `E` Eat, `G` Get, `D` Drop/Divide, `K` Key, `S` Split, `J` Join, `T` Trade, `P` Pass, `F` Formation, `W` Settings, `Q` Save/Resume/Quit), and **F1–F6** (or click a portrait) to view the Character Sheet (`Space` cycles Attributes/Inventory/Spells, `ESC` closes).
- **Saving and quitting:** Press **Space -> Q -> A** to save into Slots **A–F**, and **Space -> Q -> C** (`Quit Game`) to unload `MUSDRV.COM` and exit cleanly to MS-DOS.

## Testing

Live combat beyond an early overworld defeat, spell recall and casting, companion recruitment, outlying towns beyond Port Avur, dungeons, and the ending were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: boot, title, Main Menu, Game Mode, hero rename, Throne Room quest briefing, Castle Deruvia, Settings, Character Sheet and Inventory, Knight 20-topic inquiry, Port Avur Supply Shop (`"What or whom?"` left of hero, `6. Medicine`, discount pricing dialogue, Sermin/Gonshi/Rope prices), overworld walking south to Energy `0/99` (`"Tired"` and `"Spent"` under an intact portrait), `"Poison"` status display, Save Slot A and cold-reboot reload, clean Quit Game to MS-DOS, and `PC-9801-86` FM/OPNA audio parity against the original image.
- Checked on a PC-9821Cu10 (using the exact released v2 HDI): boot, new game, Castle Deruvia, overworld walking and combat encounter, `"Spent"` under an intact portrait (`"Lukas can't move!"` with no extra key wait), `"What or whom?"` beside the hero clear of the highlighted column, `6. Medicine` and `"(Lukas 0 Medicine)"`, shop discount dialogue (`"That's a pack of 6, for 55 coins. But for you, I'll make it 51 coins."`), selling, saving, cold-reboot reload, and Quit Game.

## Apply the patch

1. Start with an untouched copy of `The Magic Candle.hdi` from `The Magic Candle [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`The Magic Candle (English).ips`](The%20Magic%20Candle%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `b782083e638da0a466a56abab5f1391322ed6ec1b6f162fece060e3f526a5f27` |
| English | `6d2fd6e237390778e2fe89ea61d1195f07b548912313058c078219028003a4af` |
| Patch | `09454cd94c031c709ecd70a69794eb8baadd7a529d97205fa7b1c3a164dfff71` |
