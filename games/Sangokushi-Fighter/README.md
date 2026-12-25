# Sangoku Bushou Souha: Sangokushi Fighter

Panda Entertainment / Imagineer, 1995 (PC-9821 PEGC 256-color port of *Sango Fighter*).

![Versus matchup screen in English](Versus.png)

![General selection screen in English](Roster.png)

![Story mode campaign briefing in English](Story.png)

![256-color fighting gameplay at Changban Bridge](Gameplay.png)

![Redrawn title screen](Title.png)

## What is translated

- All drawn graphic text across 27 files: bamboo-scroll opening credits, PC-98 title screen, Main Menu (with realigned sword cursor), Equipment Setup, Select a General, Roll of Heroes, Continue screen, Quit dialog, all 12 fighter names, 36 story banners, 13 win/draw banners, 7 campaign briefings, opening/ending/VS subtitles, bonus hunting header, and 7 stage landmarks.
- Sound and video driver messages in `SANGO.EXE`, `X9821.COM`, `GA98.COM` and `WAB98.COM`.

## Good to know

- Requires a PC-9821 with 256-color PEGC graphics (such as NP2kai in PC-9821 mode or a PC-9821Cu10).
- Controls: keyboard or joystick; `ESC` opens the quit prompt during a match.
- Saves settings and high scores to `SANGO\SANGO.CFG` (shipped with factory defaults).
- MS-DOS and its drivers remain in Japanese.

## Testing

The full Story Mode campaign was not played to the ending. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: `X9821.COM` messages, opening credits, title screen, Main Menu, Equipment Setup, Arcade Mode (`Select a General`, `VS`, live combat, win banner, Continue screen, high-score save to `SANGO.CFG`), Story Mode briefing/banner/combat/quit prompt, Two-Player Duel stages, and cold-restart high-score reload.
- Checked on a PC-9821Cu10: started, played a match, entered a score of 29,509 on the Roll of Heroes, rebooted across a full reset, and confirmed the score remained on the table. Sound was not confirmed on the Cu10 (volume was down); in NP2kai sound matches MS-DOS.
- Not tested in live play: opening cutscene subtitles, bonus hunting stage, Story Mode ending sequence, alternate video drivers (`GA98.COM`, `WAB98.COM`), or joystick calibration (their redrawn graphics were inspected directly).

## Apply the patch

1. Start with an untouched copy of `Sangoku Bushou Souha - Sangokushi Fighter.hdi` from `Sangoku Bushou Souha - Sangokushi Fighter [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Sangokushi Fighter (English).ips`](Sangokushi%20Fighter%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `8b74eb5504cceecad7a43f88f07ce6cd6d14014367c7a32c788c2a15b705811d` |
| English | `645ff74af1219064641575fbd5bed5434604e230ddfd3903830b07b3e3ec83f4` |
| Patch | `56e0606b045a93fec8c666fcdc648eb3e427a0e88aae5eb868b0d6f4ba70f031` |
