# Lunatic Dawn II

Artdink, 1994 (PC-9801 / PC-9821).

![Quest briefing at the Oldeburg Inn with English word-wrapping and deadline markers](Quest.png)

![Character creation screen with English traits and attribute allocation](CharacterCreation.png)

![Weapon Shop Broadsword details in English](Shop.png)

![Item Shop key purchase window in English](ItemShop.png)

![World map of the Giza Empire with English travel days dialog](WorldMap.png)

![Live isometric tactical battle with English speech bubble](Battle.png)

## What is translated

- **Main game executable (`LUNA2/LUNA2.EXE`, root MZ + 13 overlays):**
  - Inline PC-98 CG-ROM 8×16 ANK text renderer for crisp half-width English across menus, status sheets, shops, inns, quests, combat logs, and speech bubbles.
  - SJIS-aware word-boundary English wrapping across full window widths, `.ENC` single-byte terminator and `%` placeholder fixes, procedural day-unit kanji removal, and all `808` DGROUP strings (`741` in-place + `67` single-pointer table entries, with all `8,421/8,421` MZ relocations intact).
- **Script, dialogue, UI forms, and master tables:**
  - All `35` referenced `LUNA2/O/*.ENC` files (`5,219` lines covering NPC dialogue, rumors, quests, combat narration, monsters, items, spells, dungeons, endings, and credits), `LUNA2/LUNA2.FMT` (`107` `#STR` labels across `64` forms), `32` town names (`TOWNDATA.MST`), `157` active NPC/shopkeeper names (`LUNACHAR.MST`), `128` monster names (`MONSTER.DAT` & `MONS.DAT`), and `ADSETUP.EXE` / `ADSETUP.DEF` / `ADMOUSE2.COM`.
- **Localized graphics and HUD assets:**
  - `NOCOPY.DDT` English notice, `MOJI0..5.DDT` 6-line Nietzsche opening quote, `KANJI.DDT` character-input keyboard tabs (`Hira`, `Kata`, `ABC`, `Rus`, `Grk`, `Sym`), and `Y`/`M`/`D` calendar/travel markers across town, world map, dungeon, boat, and stagecoach HUDs.
- **v2 text refinements:** Pluralized item-shop key labels (`5 Keys` / `10 Keys` / `30 Keys`), cleaned item-shop quantity windows (`10 Keys`, `60 Meals`), polished post-battle messages (`You won the fight!` / `You were defeated.`), item/dungeon names (`Sancha Halberd`, `Headbutt Helm`, `Water Ruins`), and battle remarks. Saves from v1 load in v2.

## Good to know

- **Controls:** Mouse-driven (`ADMOUSE2`). Left-click to select menus, enter buildings, pick world-map destinations, and advance speech bubbles; right-click to cancel or leave town. During character creation, click `SET` next to the name field and choose `ABC` to type custom English names.
- **Saving and exiting:** Use `SYSTEM` → `Save` / `Load` for the `3` hard-disk save slots (`USER0`–`USER2`) and `SYSTEM` → `Exit Game` to quit cleanly to DOS.
- **Virgin save state:** All `39` original factory files across `USER0`–`USER2` are preserved untouched.
- **24-bit IPS compatibility:** `LUNA2/ADSETUP.DEF` is relocated below the 16 MB boundary inside the FAT12 filesystem so standard 24-bit IPS reproduces the full `20,955,136`-byte HDI byte-for-byte.

## Testing

A full playthrough to an ending, late events, `ADSETUP.EXE`, FM3/GM MIDI modes, and booting the image's bundled MS-DOS on real hardware were not tested. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: full intro/opening demo, character creation, town HUD, weapon and item shops, inn rumors and quests, stagecoach, castle, status sheet, multi-week world map journeys, dungeons, won and lost battles (attacks, magic, special actions, shouts, items, flight), saving and cold-boot reload across v1 and v2 saves, `Exit Game`, 24 randomized input runs without fault, `8,421/8,421` MZ relocation integrity, and `PC-9801-86` FM6 audio parity against the original disk image.
- Checked on a PC-9821Cu10 (using the exact released v2 HDI): new hero, item shop, save, journey, Manor Ruins dungeon, a lost fight, game over, Retire with the staff roll, `Exit Game`, save reload after a full reset, and town music tempo/audio parity.

## Apply the patch

1. Start with an untouched copy of `Lunatic Dawn II.hdi` from `Lunatic Dawn II [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Lunatic Dawn II (English).ips`](Lunatic%20Dawn%20II%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `fc98f62cd31289e27f79cc3237feef4fa8e6eba5c171d78558fa81f345ec5085` |
| English | `4baa33089d6f9a58e08278966da3310297ce7494a24799f21978e5e8c1b0b867` |
| Patch | `59fcc31245f6dec0039b17328cd49ade90cd49002a41a51197835bbed69c1468` |
