# Star Striders

KSS Inc., 1994 (PC-9801 / PC-9821).

![Opening dialogue with localized portrait nameplates in English](Dialogue.png)

![Axle Village with localized Red Lantern signs and dialogue](Village.png)

![Ken's House field menu in English](Menu.png)

![Character status screen in English](Status.png)

![Title screen](Title.png)

## What is translated

- All 105 scenario, event, menu, and dialogue scripts (`TALK*.TOS`, `4,435` text runs plus all `161` place-name fields), with a resident 16-bit PC-98 CG-ROM ASCII rendering hook in `RPG.EXE` and every script kept within the engine's `12,288`-byte (`0x3000`) script buffer.
- All `245` items, weapons, armor, ship gear, and key items in `ITEM.BIN`, plus `RPG.EXE`, `HELP_S.EXE`, `IBGM.EXE`, startup scripts, and virgin save slot labels.
- All `80` character portrait nameplates (`PIC000.DAT`–`PIC098.DAT`), town and village signage (`RED LANTERN`, `FLOWER LANTERN`, `CRAB`, `INN`, and vertical `TRADE` exchange signs across `MAP201`/`MAP210`/`MAP411`), and the `VIS409.CRP` comic scene.

## Good to know

- **Controls:** Arrow keys or numpad `8`/`2`/`4`/`6` to move; `Enter`, `Space`, or `X` to confirm/talk; `Z`, `C`, Numpad `0`, or Right Click to cancel; `ESC`, `HELP`, or Left+Right Click simultaneously to open the Field Menu.
- **Sound (`Sound: BEEP`):** Speech and sound effects use the PC-98 beeper by default (`Sound: BEEP`, pausing about a second while a sample plays, matching the original). `PCM86` is silent on PC-9821 systems without an 86 PCM chip, so leave `Sound` set to `BEEP` on those machines.
- **Saving & quitting:** Open the Field Menu (`ESC`) -> `Save` (32 slots across 4 pages). On `CONTINUE` or `System -> Quit Game`, move the cursor from `Cancel` to `OK` to confirm.

## Testing

Live shop transactions, real-time combat and boss fights, space travel, later towns, endings, and MIDI/RS-232C audio were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, SYSTEM menu, virgin CONTINUE, BEGINNING intro, Ken's House `Esc -> Talk -> Esc`, Equip, Status, Axle Village (`RED LANTERN` sign and dialogue), Save Slot 0, clean `Quit -> OK` unloading `IBGM` to `A:\STRIDERS>`, cold-reboot `CONTINUE -> Slot 0` reload, and FM/beeper audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): title, new game, first scene, `Talk` followed by `Esc`, Save in Slot 1, full reset and reload of that save, live music verified by microphone, and `Quit Game` returning cleanly to the launcher.

## Apply the patch

1. Start with an untouched copy of `Star Striders.hdi` from `Star Striders [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Star Striders (English).bps`](Star%20Striders%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (31,177,216 bytes) | `c02266c839e541fb98371396b71ff18c2974a0501b5846d4959ac22f3cb672c8` |
| English v2 | `37ff899a45e7710e716e14d63e6b5bebf1b4943b3f63b06fe7eb185a38141623` |
| Patch | `c082463a7a4160c43b149cfa58e36815593e1e05d12c8f42f558e1def82f4890` |
