# Shougi Bijin Taikyoku

Shogi Beauty (PC-9801).

![Live shogi board and move log in English](Gameplay.png)

![Redrawn result screen in English](Result.png)

![Main board and top menu bar in English](Board.png)

![Saved game record playback after restart](Replay.png)

![Redrawn title screen](Title.png)

## What is translated

- Redrawn title screen (`SHOGI Beauty`) and all 5 result speech-bubble screens (`WIN`, `LOST1`–`LOST4` in `RESULT.PIC`).
- Unpacked `TAIKYOKU.EXE` covering the top menu bar, `Kyoko's Settings`, `Settings`, `RS-232C Settings`, `Set Side`, kifu move notation, on-screen filename keyboard, tsume-shogi menus, and all status/resign/exit prompts.
- Updated `BAP.INI` and the `TAIKYOKU.EXE` parser format string so multi-word English modem keys match cleanly.

## Good to know

- Controls: mouse-driven interface for piece movement, menus, tsume-shogi, and kifu playback.
- Saves game records as `TAIKYOKU\*.JKF` (shipped with no test saves).
- MS-DOS and its drivers remain in Japanese.

## Testing

A full match to checkmate was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title screen, board UI, `Kyoko's Settings`, `Settings`, `RS-232C Settings`, `Set Side`, live 4-move match, resignation and redrawn `WIN.PIC` result screen, saving `CHRONO.JKF` via the on-screen keyboard, tsume-shogi menu, exit prompt, and cold-restart kifu replay.
- Checked on a PC-9821Cu10: started, played a match, saved, rebooted across a full reset, and loaded the saved match cleanly. Sound was not confirmed on the Cu10 (volume was down); in NP2kai sound matches MS-DOS.
- Not tested in live play: player victory screens `LOST1`–`LOST4` (inspected directly as decoded composites), manual kifu/board entry, printing, RS-232C/modem link play, promotion prompts, or full checkmate.

## Apply the patch

1. Start with an untouched copy of `Shougi Bijin Taikyoku.hdi` from `Shougi Bijin Taikyoku [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Shougi Bijin Taikyoku (English).ips`](Shougi%20Bijin%20Taikyoku%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `9d238f330b8c8d0661e79bb204fcda11bc427b953c690bd5a55539a370963aff` |
| English | `000b19a9d66380e55fec24804b5e6940734ca50e006f36df1b11945f15f56780` |
| Patch | `b7a85a4ea0e3282306b4e73a235b6933cda01f03a03f62bdce34d6793f653626` |
