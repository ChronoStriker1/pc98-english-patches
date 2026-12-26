# Fushigi no Umi no Nadia: The Secret of Blue Water

GAINAX, 1992 (PC-9801).

![Dialogue between Nadia and Jean on the Nautilus bridge in English](Dialogue.png)

![Nautilus bridge sonar report in English](Bridge.png)

![Nautilus mechanical System save and load panel](System.png)

![Centered anti-aliased serif chapter date card in English](DateCard.png)

![Redrawn Nadia: The Secret of Blue Water title logo](Title.png)

## What is translated

- All 41 scenario and cutscene `.TXT` scripts across `NADIA\LIB2.LBX`–`LIB8.LBX` (`5,855` entries / `8,348` locations): all dialogue, narration, opening/ending `VIS` cinema subtitles, `%` command popups, and choices, re-scrambled and LZ-repacked with custom `AUTOEXEC.EXE` parser/renderer hooks for clean 8x16 ANK rendering, 60-column word-wrapping, and multi-word `%` menu labels.
- All 4 executables/utilities (`AUTOEXEC.EXE`, `EXELOAD.SYS`, `INSTALL.COM`, `PSHELL.EXE`): sound/display/EMS startup menus, save/load/delete/quit prompts, and error messages.
- All 109 drawn graphic labels across 16 `.PT1` image archives: redrawn `THE SECRET OF BLUE WATER / NADIA` logo (preserving the plane-0 Nautilus pass-through silhouette), 4 location banners over clean original frames, `Produced by GAINAX`, 12 anti-aliased serif date/chapter cards, 12 ending title cards, and all 76 staff roll name/role plates.

## Good to know

- **Extra change (standalone HD boot):** Three minimal key-disk bypasses in `AUTOEXEC.EXE` remove the original `"Please insert Disk A into Drive 1"` floppy check so the hard-disk image boots standalone.
- **Controls:** Mouse-driven (`QMOUSE -z`). Holding `Space` shortens the opening sequence from about 3.5 minutes to about 2 minutes. Click `SYSTEM` for `DATA SAVE 1`–`6`, `DATA LOAD 1`–`6`, `MESSAGE SPEED`, and `SYSTEM OUT`.
- **Loading and quitting notes:** After `Loaded Data 1.` appears, click twice before the top command menus respond. Choosing `SYSTEM OUT -> Quit Game` plays a short animation and stops on the game's static `"The Secret of the Blue Water"` end logo (same behavior as the original Japanese version under MS-DOS).
- Uses BPS format because the hard-disk image is 20 MB (over the 16 MB IPS limit). MS-DOS and its drivers remain in Japanese.

## Testing

The story was not played past the opening Nautilus bridge chapter. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: sound/display startup menus, opening `VIS` subtitles, redrawn title logo, July 13, 1889 date card, Nautilus bridge opening sequence, `LOOK`/`TALK`/`THINK`/`MOVE` popups, `SYSTEM` panel, saving to `DATA 1` (`NADIA000.GNX`), `Quit Game`, and cold-restart `Load Data 1` reload with live `LOOK` interaction.
- Checked on a PC-9821Cu10: started, played to the bridge, saved in `Data 1`, rebooted across a full reset, and reloaded `Data 1` cleanly with live `Look` dialogue; opening music matched NP2kai at the same tempo.
- Not tested in live play: chapters beyond `#3 Bridge`, mid-game location banners, later date/chapter cards, ending cards/staff roll (all redrawn `.PT1` assets audited offline), `INSTALL.COM`, or MIDI sound.

## Apply the patch

1. Start with an untouched copy of `Fushigi no Umi no Nadia.hdi` from `Fushigi no Umi no Nadia [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Fushigi no Umi no Nadia (English).bps`](Fushigi%20no%20Umi%20no%20Nadia%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `001c8a2a9de87145b726071b7fa9a88e4654f80107d568e67f6cef65bdebefd2` |
| English | `fd0b6e49f84139a37782d7f863b68fe5c680de7769ef5850e4926e1f0d106c33` |
| Patch | `4d3011a838d463340c54643d5c4452698a5d986d55932959f21346108b88ca2f` |
