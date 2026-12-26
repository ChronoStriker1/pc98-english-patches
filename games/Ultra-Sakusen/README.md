# Ultra Sakusen: Katokutai Shutsugeki Seyo!

Banpresto / Tsuburaya Productions, 1992 (PC-9801).

![Episode 1 mission briefing and command panel in English](Briefing.png)

![Conference dialogue and target choices in English](Dialogue.png)

![Tactical combat against Goldking in English](Combat.png)

![Tactical map and redrawn unit panels](Tactical.png)

![Redrawn Ultra Operation title screen](Title.png)

## What is translated

- All 2,499 text entries across 6,446 locations: all six Huffman-compressed episode scenarios (`SC.1`–`SC.6`), speaker and place names, choices, system messages, tactical battle messages, and ending credits, with an expanded script buffer and proportional bitmap rendering for 142 panel labels.
- Redrawn **132 image labels across 47 graphics** (out of 313 audited graphics), including the title screen (`ULTRA OPERATION — SSSP, MOVE OUT!`), mission briefings, command buttons, tactical unit nameplates, status badges, and credits with clean background reconstruction.

## Good to know

- Controls: mouse-driven (`QMOUSE`); left-click to advance dialogue, pick commands in the upper-right panel, and move/attack on the tactical grid.
- Saving: choose `Save` and one of the six `DATA` slots; wait until the command panel returns before resetting or closing the emulator (the game has no in-game exit to DOS).
- Save compatibility: the English disk clears the six pre-populated Japanese save slots (whose stored byte offsets only match the Japanese scripts) while keeping all six episodes selectable from `Start from Beginning`.
- MS-DOS 6.20 and `VEM486.EXE` remain in Japanese.

## Testing

A full campaign across all six episodes was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: episode selection, opening, conference choices, saving to `DATA 1`, cold-restart reload, patrol, mission briefing, tactical unit movement, and combat with Goldking (plus long choice lists across Episodes 1, 2, and 6, Episode 3 closing narration, and ending credits verified on disposable test saves).
- Checked on a PC-9821Cu10: started Episode 1, saved to `DATA 1`, rebooted across a full reset, and reloaded `DATA 1` cleanly; title music matched NP2kai.
- Not tested in live play: every story route or a full 6-episode campaign playthrough.

## Apply the patch

1. Start with an untouched copy of `Ultra Sakusen - Katokutai Shutsugeki Seyo!.hdi` from `Ultra Sakusen - Katokutai Shutsugeki Seyo! [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Ultra Sakusen - Katokutai Shutsugeki Seyo! (English).ips`](Ultra%20Sakusen%20-%20Katokutai%20Shutsugeki%20Seyo%21%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `72eaf60e9a83dfb848da8b159cae048b7ea36a241877a667c7074a7ecc48ccce` |
| English | `ef5a129e772f9fcd31f2c73de666b7d5c62e98bcab331018dab29389c15d3ccd` |
| Patch | `91892f7b02ebc419a21a60137cd44792695d92698b398573dde3ce303079aa84` |
