# Blandia 98 (FD version)

Ving, 1995; original arcade game by Allumer, 1992 (PC-9821).

![Opening story narration in centered half-width English](Story.png)

![256-color arcade sword fight](Fight.png)

![Post-match quote in English](Victory.png)

![Hardware setup program in English](Setup.png)

![Title screen](Title.png)

## What is translated

- The opening story and all six character endings.
- Post-match fighter quotes and final boss dialogue.
- The hardware setup program (`SETUP.EXE`).
- Start-up and memory error messages.

The title, menus, fighter names and profiles, map, ranking and staff roll were already in English in the Japanese version and are left unchanged (including original spellings such as `CRASY` and `EXECTIVE`).

Texts are relocated inside `BLANDIA.EXE` and `SETUP.EXE` so nothing is truncated, and story, ending and quote lines use the game's centered half-width font. One fighter called `Zen` in the Japanese ending is unified as `Retsuzen` to match every other screen.

## Good to know

- Requires a PC-9821 (or compatible 256-color graphics board) and expanded memory (`VEM486`).
- Controls: Player 1 uses arrow keys plus `Z`, `X`, `C` (`Z` skips the opening and confirms); Player 2 uses the numeric keypad (`*` confirms). `GAME END` returns to MS-DOS.
- To change graphics or sound settings, choose `GAME END`, run `SETUP`, then run `BLANDIA` to restart. `SETUP.EXE` writes `BLANDIA\SETUP.VAL` (default `PC-9821 MULTI/MATE A` + `FM Sound Board 86`).
- The game does not save rankings or `SET UP` options to disk; they reset on exit, matching the original.
- Voices and hit sound effects play only on a real FM Sound Board 86 (port `A460h` hardware check). Machines that return `80h` there — such as the PC-9821Cu10 or a PC-9801-118 board — play music only and `SOUND TEST` is silent; this is original game behavior, not a translation issue.
- MS-DOS and its drivers remain in Japanese.

## Testing

No arcade run was played through to an ending during testing. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening, menus, options, character select, map, fights, win/loss quotes, continue, game over, high-score initials (`CHR`), ranking, and exit to MS-DOS. Other quotes, final boss lines, all six endings and the staff roll were verified via memory edits; `SETUP.EXE` matched the Japanese program byte-for-byte across eight key combinations, and a changed setting persisted across a cold restart; all 332 texts were read back from the finished disk.
- Checked on a PC-9821Cu10 (running through the disk's MS-DOS and `VEM486`): opening story, title menu, `SET UP`, character select, versus screen, 256-color fight with moves and attacks at normal speed, FM music (`MUSIC TEST` track 01 recording matched NP2kai), `GAME END`, `SETUP.EXE`, restarting with `BLANDIA`, and persisting a changed setting (`020`) across a full reset.
- Not tested: finishing a fight or arcade run on physical hardware, two-player fighting beyond character/stage select, non-MULTI graphics cards, or error messages on screen (readback-checked only).

## Apply the patch

1. Start with an untouched copy of `Blandia 98 (FD version).hdi` from `Blandia 98 (FD version) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Blandia 98 (FD version) (English).ips`](Blandia%2098%20%28FD%20version%29%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `c7405a125de28b799321a33427f46c242e689597908433de7ebf4cd29626cee3` |
| English | `e74de4e78fcbd02e62ffab938c6d4ca5859c4824dab66a529f948f707d866080` |
| Patch | `3ec31dd76148e265fa55e8066ca6de34022665f8320cc5ab468e420d65f7ad72` |
