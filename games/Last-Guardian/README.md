# Last Guardian

Japanese title: Last Guardian ~ Juukai no Shugosha ~. Studio Inferno / Anjin, 1995 (PC-9801 / PC-9821).

![Story dialogue with Maxen in English](Dialogue.png)

![Camp screen and command icons in English](Camp.png)

![Tactical battle combat screen in English](Battle.png)

![Character status sheet in English](Status.png)

![Title screen in English](Title.png)

## What is translated

- All scenario events, camp conversations, battle dialogue, unit names, races, classes, skills, spells, items, configuration options, and system prompts (`LG.EXE` v1.00B and data files).
- Title subtitle (`~ Guardian of the Beastland ~`), Camp command icons (`BATTLE`, `LOOK!`, `MUSIC`, `CONFIG`, `MAP`, `HELP!!`, `LOAD`, `SAVE`, `EXIT!`), Battle HUD labels (`Fine`, `Ch. 1 St. 1`, `DIR`, `NEXT`), and status panels.

## Good to know

- **Controls:** Mouse-driven (Left Click selects icons, choices, camp commands, save/load slots, and battle tiles/targets; Right Click cancels or backs out).
- **Sound:** Uses `NAX.COM` for PC-9801-86 (YM2608 OPNA) FM/SSG music and sound effects. Select a PC-9801-86 sound board in your emulator.
- **Virgin disk:** The patched image ships with all 5 save slots in `LG\SAVEDATA.0` empty.

## Testing

Later stages, bonus events, endings, and the end of the first battle were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, opening narration, skip prompt, Maxen dialogue, Camp, character status and magic list, Config, World Map, Event List, Camp and mid-battle saves across all 5 slots, cold-reboot reload, first battle combat turns, and FM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): start, new game, save with remote input, full reset, and reload of the save.

## Apply the patch

1. Start with an untouched copy of `Last Guardian (Disk 1).hdi` from `Last Guardian [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Last Guardian (English).ips`](Last%20Guardian%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (15,717,376 bytes) | `9c4926e328235328cf2f6e5b6f371188aba003424104ad5ed1be00bb48ab8083` |
| English | `9e09336d3e9192ffffcdb3e2c80036277e314323d4fb1c6f172bbf0ccae58aae` |
| Patch | `8429879cfa31e9497ee4f29d2c4a557ff237830450b064b33d7438f86b135145` |
