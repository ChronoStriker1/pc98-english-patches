# Lord of Panzers

SystemSoft, 1994.

![Mission briefing in English](Briefing.png)

![Tactical battle in English](Gameplay.png)

![Title screen in English](Title.png)

## What is translated

- All 42 mission briefings and all 41 mission results (one mission goes straight to the ending).
- All menus, questions, status messages and combat reports.
- Names and descriptions of all 24 special abilities and all 29 medals.
- Terrain names, order icons, commander assignment, training missions and ratings.
- All Japanese buttons and graphic labels redrawn to match the game's lettering.
- Both Science Academy ending reports, plus start-up, memory, disk and emblem-editor messages.

English text uses a proportional renderer built from the game's own font so nothing had to be abbreviated. Original English labels such as commander/weapon names and `CONGRATULATION!` are preserved.

## Good to know

- Played with the mouse. Hold the mouse button on `Exit`, `Priority`, `Data`, `Settings` or `End Orders`, drag up to an item and release.
- Click a unit to view its commander and issue orders; click the portrait beside the commander's name to read their special ability.
- `Exit` mid-battle saves progress to resume later (`Resume`); finished missions save to your slot (`Continue`).
- Uses about 8 KB more conventional memory than the original (starts normally with the disk's configuration).
- MS-DOS, its drivers and extra DOS tools remain in Japanese.

## Testing

The campaign has not been played from start to finish. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: new game, emblem editor, campaign map, briefing, commander assignment, DNA synthesis, unit placement, live combat, mission 2, defeat, and cold-restart reload of both mid-battle (`Resume`) and campaign (`Continue`) saves. Remaining briefings, results, medals, abilities, training completion and endings were verified via memory edits. All 215 program texts, briefings and results were read back from the patched image.
- Checked on a PC-9821Cu10: saved a battle, cold-reset and resumed on turn 1 with all units intact.
- Not tested: sound, full end-to-end campaign playthrough, or start-up/disk error messages other than missing-file.

## Apply the patch

1. Start with an untouched copy of `Lord of Panzers.hdi` from `Lord of Panzers [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Lord of Panzers (English).ips`](Lord%20of%20Panzers%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `1f252ff56af1968a102f491374cb76b3f0b984cddb976749d0afcdee1dbd1117` |
| English | `cadbdf02a9670bd76a2c12cc22b723fc7e23dee520f2b475b368183fac7bf622` |
| Patch | `791463bf428871f313dd6e51b2943e1f96e637e52d7caa841e945e8704f73c6a` |
