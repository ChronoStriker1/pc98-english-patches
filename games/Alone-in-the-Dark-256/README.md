# Alone in the Dark (256-color)

Infogrames / Arrow Micro-Techs, 1993 (PC-9821 256-color edition, v2).

![A book page in English](Book.png)

![Attic gameplay in 256 colors](Gameplay.png)

![Title screen](Title.png)

## What is translated

- Both introductions (Edward Carnby and Emily Hartwood).
- All 18 books, letters, diaries and parchments in full, with normal word spacing and clean margins.
- All menus, actions, item names and in-game messages.

The title screen, pictures and credits were already in English. This is a fresh translation of the Japanese PC-9821 script; some wording differs from the English DOS release.

## Good to know

- Requires a PC-9821 with 256-color (PEGC) graphics. For the 16-color PC-9801 edition, see [`Alone-in-the-Dark`](../Alone-in-the-Dark/).
- **v2 fix:** fixes a 6-byte MZ-relocation bug in the original `INDARK.EXE` that caused a black screen after `New Game` when loaded at low memory addresses (such as direct CompactFlash launchers). Saves from v1 and the Japanese 256-color version are compatible.
- Arrow keys move/turn, `Return` opens inventory, hold `Space` for the selected action, `Esc` opens options/save/load.
- MS-DOS and its drivers remain in Japanese.

## Testing

This game has not been played from start to finish. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, credits, menus, both characters and introductions, attic gameplay, inventory, options, save, cold-restart reload, low-address boot verification, and all 165 pages of the 18 books plus all 204 messages/names on test copies.
- Checked on a PC-9821Cu10: saved, cold-reset and reloaded cleanly.
- A full playthrough to the ending was not completed.

## Apply the patch

1. Start with an untouched copy of `Alone in the Dark (256-color PC-9821 version).hdi` from `Alone in the Dark (256-color PC-9821 version) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Alone in the Dark (256-color) (English).ips`](Alone%20in%20the%20Dark%20%28256-color%29%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `6d7c988d93c3558d9945cd2f480167601fdbb9db57932286439de3e633dd8cfd` |
| English v2 | `96204c3665e16828e944482ee48880509a9fc519d62a483cf06c7b5ad8c7060c` |
| Patch | `92e51e97ed655144fa57b5507f0a9552731480ed98f9da9b7561d6e49b883b39` |
