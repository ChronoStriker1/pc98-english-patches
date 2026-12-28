# Golf Links 386 Pro (FD version)

Access Software / Cybelle, 1994 (PC-9821).

![First tee at Harbour Town with localized HUD and swing meter](Tee.png)

![Front Nine scorecard in English](Scorecard.png)

![Main menu overlay on the course in English](MainMenu.png)

![Title screen](Title.png)

## What is translated

- All menus, windows, instructions, statistics pages, course panels, and messages — 63 drawn UI pictures redrawn in English on their original backgrounds.
- The setup program (`SETUP.EXE`), startup menu (`MOVEDIR.EXE`), game program messages, and bundled sound, display, and mouse drivers.

## Extra changes

- **Startup & sound (`CONFIG.SYS`, `AUTOEXEC.BAT`, `GOLF.BAT`):** Loaded `HIMEM.SYS` (in place of `VEM486.EXE`) and `PRINT.SYS`, removed `QMOUSE` (the game loads its own mouse driver), added auto-launch, and added fallback from the Mate-X / CanBe sound driver to the PC-9801-86 sound driver.

## Good to know

- **Requirements:** PC-9821 with 256-color `640×400` graphics, mouse, and extended memory (tested with 13 MB). Run `SETUP` from DOS to change sound or graphics drivers.
- **Controls:** Mouse-driven (keyboard for golfer/file names in uppercase). Create a golfer under `PLAYERS` (or use `BEGINNER`), start via `GAME -> New Game -> HARBOUR TOWN`. Hold Left Click on `SWING`, release near the top of the arc, and click again at the bottom mark.
- **PC-9821 YMF701 / WSS sound-chip note:** On real PC-9821 hardware with a YMF701-family WSS codec at port `0F40h`, the stock `CYBELLE/LINKS386/XPCM.COM` starts the codec inside its mode-change state, causing the first swing to hang waiting for a sound interrupt (NP2kai does not exhibit this fault). Patching `XPCM.COM` at file offset `0xB8` (`B4 49 B0 83` -> `B4 09 B0 01`) and `0xD3` (`B8 00 49` -> `B8 04 49`) resolves the hang on YMF701 hardware.
- **Saving & quitting:** Save via `Menu -> GAME -> Save Game Data`. Load via `GAME -> Load Game Data`. Quit via `Menu -> GAME -> Return to OS -> Yes`.

## Testing

Completing a full 18-hole round, real printer output, and alternate graphics boards were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, golfer creation, sound options, new game, profile/top views, stance setup, tee shot and second shot, scorecard, Save Game Data, cold-reboot reload, `SETUP`, clean exit to DOS, and audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI, with the `XPCM.COM` YMF701 workaround applied by the launcher): seven consecutive swings with sound and no hang, round saved, full reset, and reload of the saved round.

## Apply the patch

1. Start with an untouched copy of `Golf Links 386 Pro (FD version).hdi` from `Golf Links 386 Pro (FD version) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Golf Links 386 Pro (English).bps`](Golf%20Links%20386%20Pro%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `039d09d26575dbe7f3fcde896d71c74bd1b691f0f429169f60d87da5022ae0f2` |
| English | `33c7d7a89a8269c5b1cc7c28a2f323b842be72f745e9520c898637cc3917d14c` |
| Patch | `cdb062a2b620db2c79efaa8e73cc5e2afe1dd36d8e0707d2dd590d65b28d7258` |
