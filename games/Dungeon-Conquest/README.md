# Dungeon Conquest

ASCII Corporation, 1993 (PC-9801).

![Dungeon map, top buttons, and monster capture prompt in English](Gameplay.png)

![Story cutscene dialogue in English](Story.png)

![Monster evolution chart with redrawn resistance labels](Evolution.png)

![Title screen](Title.png)

## What is translated

- The opening, all story scenes, letters of advice, endings and the staff roll.
- All 100 stage names and all monster names.
- Menus, settings, prompts, reports, monster information and result messages.
- Drawn lettering on the four top bar buttons (`Game`, `Magic Circle`, `Info`, `Move`) and the vertical resistance labels (`Blow Resist`, `Fire Resist`, `Cold Resist`) in the evolution chart.
- Disk and error messages, plus the technical notes in `DC\README.DOC`.

The title logo and the letters on the magic-circle command icons were already in English.

`DC.EXE` and `OPEN.EXE` are unpacked so longer English strings move to a new section without truncation, half-width letter drawing is added for windows, and opening text types faster to stay in step with the art (the last paragraph of the opening uses slightly shorter wording for timing). `DC.DAT` is rebuilt with the translated stories, stage names and four redrawn graphic planes.

## Good to know

- You lead the blue magic circles; yellow circles are neutral and red ones belong to the enemy. Capture every circle to clear a stage.
- Controls: mouse selects circles, commands, menus and the mini-map; command icons show keyboard shortcuts; `ESC` skips the opening; `Return` advances windows.
- Saves automatically to `DC\SAVEFILE.DC` when clearing a new stage or leaving via `Game` → `Quit game` (changed settings persist only after one of these; save format matches the Japanese original).
- The original hard-disk image includes a save starting at stage 2 with stage 1 open; `Game` → `Initialize` resets progress to stage 1.
- The title logo appears briefly before the game starts, matching the original.
- MS-DOS and its drivers remain in Japanese.

## Testing

No stage was won by normal play during testing. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening, menus, capturing, summoning, targets, lost and won stages (stage 2 win assisted by two memory edits, final circle captured in play), next stage, quitting, and cold-restart reload into stage 3 (`SAVEFILE.DC`). Story scenes, letters of advice, endings, staff roll, most monster names, reports and disk prompts were verified via memory edits; all 267 texts and references were read back from the finished disk.
- Checked on a PC-9821Cu10: direct boot without MS-DOS, opening text, map, `Game` menu, settings, circle commands, monster capture and battle with mouse, FM music via `MUSE3.DRV` on IRQ12 (two opening microphone recordings matched NP2kai), saving a changed setting via `Quit game` and verifying it persisted across a full reset, and clean exit.
- Not tested: clearing a stage by normal play, later stages, story scenes/endings on physical hardware, or sound effects in isolation.

## Apply the patch

1. Start with an untouched copy of `Dungeon Conquest.hdi` from `Dungeon Conquest [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Dungeon Conquest (English).ips`](Dungeon%20Conquest%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `bb47881d60ddbe799080fedb831d42aa91d182fdf2cfd0c04cb52062bd6c8920` |
| English | `27bf1ced3f33240fcaed6c05210cc559bb87867be6758d77189ddf7a4ff720d2` |
| Patch | `05faa3954573bc70eae171535c2a51481ae3db3f2cb9e9afefb6ec8305066491` |
