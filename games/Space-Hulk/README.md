# Space Hulk

Electronic Arts / Games Workshop, 1993.

![Mission briefing in English](Briefing.png)

![Squad armoury in English](Armoury.png)

![First-person Terminator combat](Gameplay.png)

![Title screen](Title.png)

## What is translated

- Story introductions for all 51 missions: 5 basic training, 9 advanced training, 16 single missions and the 21-mission Deathwing campaign.
- All spoken mission briefings and random variations.
- Squad panels in the armoury and messages in the weapon room (fixing the original's `Inquistior` typo to `Inquisitor`).
- Mission debriefings, casualty reports, results and button help.

Menus, pictures and the control panel were already in English. A custom half-width whole-word-wrapping text routine was added so nothing had to be shortened. This is a fresh translation of the Japanese PC-98 script, so wording differs from the Western DOS/Amiga release.

## Good to know

- Controls: left click selects/advances text or fires in the main view, arrow keys move/turn, `F1`–`F10` select Terminators, `Space` or `!` switches squads, right click on the minimap toggles the planning map, `FREEZE` toggles freeze-time, `P` pauses.
- Campaign progress saves automatically after completing a mission to `HULK\DAT_DIR\SQUADINF.DAT` (`Continue Campaign` resumes; `Reset Campaign` restarts). Save format stays compatible with the Japanese version.
- MS-DOS, its drivers and extra DOS tools remain in Japanese.

## Testing

The full 21-mission campaign was not played through to the ending. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, all menus, stories and briefings for all 51 missions, armoury, weapon room, two-squad switching, planning map, combat, pause, debriefing, `Reset Campaign`, and cold-restart `Continue Campaign` after winning campaign mission 1 (plus winning single mission `Exterminate` by real play). Later campaign missions, most result messages and the ending were verified via memory edits; all 228 story lines, 63 briefing lines and 84 program texts were read back from the patched image.
- Checked on a PC-9821Cu10: won campaign mission 1, cold-reset, and confirmed `CONTINUE CAMPAIGN` advanced cleanly to mission 2 (`Witch Hunt`).
- Not tested: sound or playing all 21 campaign missions through to the ending.

## Apply the patch

1. Start with an untouched copy of `Space Hulk.hdi` from `Space Hulk [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Space Hulk (English).ips`](Space%20Hulk%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `a1d5ac19221ca64ba26023b716e18ae7e71eebcf1212badff4566e152b6037b3` |
| English | `74df1c2e4978ae96682118dcb56c3a412dfb88b0ad4e2ac720591f6c6454f827` |
| Patch | `aa713915f77f4f34137ca3f64e6ddd36fd43b1dc6eff4346f9fd48def8cd8c7f` |
