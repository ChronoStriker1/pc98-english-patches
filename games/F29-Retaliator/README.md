# F29 Retaliator

Digital Image Design / Ocean, 1989–1992; PC-98 port by Imagineer (PC-9801/PC-9821).

![Europe theater war update briefing in English](Briefing.png)

![Middle East base selection and description in English](Base.png)

![3D cockpit and runway view](Cockpit.png)

![Mission outcome debriefing in English](Outcome.png)

![Title screen](Title.png)

## What is translated

- War updates, base descriptions, secret missions, Zulu Alert and endings.
- Mission outcomes, enrolment questions and head-to-head messages.
- Disk and pilot log messages, plus start-up error messages.

The title, menus, mission names, cockpit and pilot ranks were already in English in the Japanese version and are left unchanged (including spellings such as `SOLOMOS ISLANDS`, `Syrias` and `Egypta`).

Only `RETAL\RETAL.EXE` changes (3 of its 89 packed blocks). Because the game's built-in font has no lowercase, translated text uses thickened PC-98 half-width lettering and is re-wrapped to fit the screen without truncation. `Chel Ha'Avir` renders the Hebrew name of the Israeli Air Force, `Tele-Von` matches the game's own `TELE-VON AIR BASE`, and `Nueven` is a reading of the Japanese `ヌエベン`.

## Good to know

- Press `Space` to skip the opening. At `INPUT NAME`, enter a pilot name, press `Return`, and press `Y` to enlist.
- In the main menu: `2` selects a theater/scenario, `3` selects aircraft, `4` selects weapons, and `7` opens Mission Control.
- Flight controls: arrows steer, keypad `+`/`-` adjust thrust, `B` brakes, `F` flaps, `G` gear, `Space` fires, `Return` cycles weapons, `F1`–`F9` change views.
- Pressing `Esc` three times in the air ejects (in a war campaign, that results in a court-martial and deletes the pilot); pressing `Esc` on the ground ends the mission without ejecting.
- Pilot progress (`RETAL\RETAL.LOG`) is saved only by pressing `ESC` and then `Y` in the main menu. A newly enlisted pilot replaces `ERIGUCHI`, the last entry in the original log.
- MS-DOS, its drivers, the unused `MAOIX` floppy installer and `RETAL\RETAL.SUP` remain in Japanese.

## Testing

No mission was won and no campaign was finished during testing. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening, title, credits, enlisting `CHRON`, menus, all base descriptions, first war updates across theaters, mission selection, take-off, 3D flight, outside views, crash, ejection, debriefing, pilot log save, and cold-restart reload with `CHRON` enlisted. Later war updates, secret missions, endings, head-to-head messages, disk messages and alternate outcomes were verified via memory edits; all 151 entries were read back from the finished disk.
- Checked on a PC-9821Cu10: opening, title, credits, enrolment, main menu, Pacific war update, Mission Control, top guns list, take-off, flight, outside view, ejection, debriefing, opening music (matched NP2kai clearly at the same tempo), audible in-flight engine noise, and `ESC`+`Y` pilot save persisting across a full restart.
- Not tested: winning a mission, weapon sound effects in isolation, mouse, joystick, head-to-head play, or the non-Pacific theaters on physical hardware; start-up error messages were read back from disk only.

## Apply the patch

1. Start with an untouched copy of `F29 Retaliator.hdi` from `F29 Retaliator [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`F29 Retaliator (English).ips`](F29%20Retaliator%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `524619983f0f12e33ed10b90345341a53c7fe6408739aeefd49fc9bd01a04adf` |
| English | `bfa10111814f3d2bfdcca98e61e009ec124318ea12cdbd9f6b033580f4a50985` |
| Patch | `36d3eaedde08c4809bcfdb2bc43d49e44f26f374066e7173788173f01ff64186` |
