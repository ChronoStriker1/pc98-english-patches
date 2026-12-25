# Future Wars

Delphine Software / StarCraft, 1991 (PC-9801).

![Action menu on the skyscraper gondola in English](Gameplay.png)

![Opening narration in English](Opening.png)

![Dialogue with Ed in English](Dialogue.png)

![System menu in English](Menu.png)

![Title screen](Title.png)

## What is translated

- `FW\FW.EXE` (DIET 1.45f unpacked): dedicated `ENFONT` segment with a proportional 95-glyph ASCII font, GRCG blitter, width measurer, and whole-word wrapper; all action verbs (`Examine`, `Take`, `Inventory`, `Use`, `Operate`, `Speak`), command-bar connector, system menu (`PAUSE`, `Restart game`, `Quit game`, `User disk A:`, `Load`, `Save`), default response table, save/load prompts, and error dialogs.
- All 5 scenario archives (`FW\PART01`, `PART02`, `PART03`, `PART04`, `PART04B`): all 632 `.MSG` dialogue/narration entries and all 249 `.OBJ` interactive hotspot and inventory object names.
- Original PC-98 title, credits, copy-protection, and ending graphics were already in English and are kept as-is.

## Good to know

- Controls: left-click to walk, pick targets, or dismiss text; right-click for the action menu; left+right click together for the system menu.
- The original startup copy-protection check (`TOTO.PRC`) is preserved unmodified.
- Saves to `FW\LVDT.DIR` and `FW\LVDT.*` (shipped with no test saves).
- MS-DOS 6.20, `VEM486.EXE`, and `QMOUSE` remain in Japanese.

## Testing

The game was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: startup copy-protection check, title screen, skyscraper gondola opening narration, Ed cutscene, movement, action menu (`Examine`, `Take`, `Inventory`, `Use`, `Operate`, `Speak`), bucket and control box interactions, raising the gondola, system menu, setting User disk A:, saving, and cold-restart reload.
- Checked on a PC-9821Cu10: started, played, saved, rebooted across a full reset, and reloaded the saved game. Sound was not confirmed on the Cu10 (volume was down).
- Not tested in live play: later rooms and chapters beyond the opening gondola (`PART01` interiors through `PART04B`), disk-swap prompts, `Restart game` / `Quit game` confirmations, or ending sequence.

## Apply the patch

1. Start with an untouched copy of `Future Wars.hdi` from `Future Wars [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Future Wars (English).ips`](Future%20Wars%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `9e337ab8da2519d40f74ec8f46c9c92a8b8b385b0a046720e3741ae066280957` |
| English | `b034188f8b1dc5d8ef8077ea9f54ee37a800b4a72eb2d268d84085048e2132ee` |
| Patch | `e12040af954c549147017350d6e74af75a91b6054d8d7f6b2518977fba5164be` |
