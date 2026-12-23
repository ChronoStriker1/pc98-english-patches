# AD&D Eye of the Beholder III: Assault on Myth Drannor

SSI, 1993.

![A conversation in English](Dialogue.png)

![Character generation](Creation.png)

![Title screen](Title.png)

## What is translated

- Story pages, conversations, choices, inscriptions, dungeon messages, item names, spells, camp, rest, save and load screens.
- All 33 picture captions in the introduction, story scenes and ending.
- Character creation, `SETUP.EXE`, `CHARCOPY.EXE` (party transfer from Eye of the Beholder II) and program error messages.

## Good to know

- This translates the Japanese text. It is not the script of the American MS-DOS version, so wording and some hints differ.
- Saves use the same format as the Japanese version. The `Quick Start Party` save and settings on the original image are unchanged.
- **Original image fix:** the original hard-disk image repeats its introduction in NP2kai and never opens the title menu because the title program and game share a memory address that this setup overwrites. The patch moves that byte to a free address so the menu opens.
- MS-DOS and its drivers are still in Japanese.

## Testing

This game has not been played from start to finish. Testing was done in the NP2kai emulator and on a physical PC-9821Cu10.

- Checked in NP2kai: Introduction, story scenes, ending and credits; title, character creation, quick start party, graveyard, forest, ruins, Mages' Guild entrance, mausoleum, story pages, combat, spells, resting, inventory, setup and party transfer. Saved, restarted and loaded the save.
- Checked on a PC-9821Cu10: Boot, four-member party creation by mouse, gameplay, saving, full reset and reloading the save.
- Later scenes were reached by moving the party there directly rather than in one continuous playthrough.

## Apply the patch

1. Start with an untouched copy of `AD&D Eye of The Beholder III - Assault on Myth Drannor.hdi` from `AD&D Eye of The Beholder III - Assault on Myth Drannor [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`AD&D Eye of The Beholder III - Assault on Myth Drannor (English).bps`](AD%26D%20Eye%20of%20The%20Beholder%20III%20-%20Assault%20on%20Myth%20Drannor%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `1b2658ba83e698c4eef1c1d37db9b42fb8f689de857fa59982fa97e64a05540f` |
| English v1 | `d11042557a62581e324682dd90cec32b4edaa909e1c64115671a86e0d90a958c` |
| Patch | `2d78df6ad4810d85f82caf8cea42950c1a7c8264382ec9899a5a2024dff24f3b` |
