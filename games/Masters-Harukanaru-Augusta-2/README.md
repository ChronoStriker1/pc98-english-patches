# Masters: Harukanaru Augusta 2

T&E Soft, 1994 (New 3D Golf Simulation Ver. 2.5).

![First tee gameplay in English](Gameplay.png)

![Game settings screen in English](Settings.png)

![Title screen with redrawn subtitle](Title.png)

## What is translated

- All menus, windows, questions, messages, help texts and settings.
- All caddie and official messages during play.
- All five results pages and their file printouts, keeping the original column layout.
- The drawn subtitle under the `MASTERS` logo, the `Day 1`, `Day 2`, `Day 3` and `Final Day` banners, and the `You missed the cut...` screen.
- All game program start-up and error messages, plus the 72 course hole descriptions stored on disk.

## Good to know

- Left mouse button selects; right mouse button goes back or opens `Select Menu` while aiming.
- Saved players, records and rounds keep full format compatibility with the Japanese version.
- Uses up to 12,864 KB of XMS memory when available (with `HIMEM.SYS`).
- With `Printer` set to `FILE`, reports are written to `MASTERS.LST` when exiting via `To MS-DOS`, as in the original.
- The scorecard displays years as `19xx` and the on-screen keyboard retains the `ｶﾅ` key, matching the original.
- MS-DOS, its drivers and extra DOS tools remain in Japanese.

## Testing

No full 18-hole tournament was played from start to finish. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening, title, all menus, player registration/deletion, all game types, swing/caddie/handicap screens, settings and help texts, zoom, penalties, scorecard, leaderboard, all four Masters days, missed cut, ending, all five printed results pages, and cold-restart reload of a saved player and round. Rare events (holes in one, Masters win, water/OB) were verified via memory edits; all 355 texts were read back from the patched image.
- Checked on a PC-9821Cu10: saved a player and round, cold-reset and reloaded player, handicap, hole and distance cleanly.
- Not tested: sound, a physical printer, or a full 18-hole tournament.

## Apply the patch

1. Start with an untouched copy of `Masters - Harukanaru Augusta 2 (New 3D Golf Simulation Ver. 2.5).hdi` from `Masters - Harukanaru Augusta 2 (New 3D Golf Simulation Ver. 2.5) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Masters - Harukanaru Augusta 2 (English).ips`](Masters%20-%20Harukanaru%20Augusta%202%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `504dd5547a4e6bdfad1b719f6ea3bf2d5b15e82ca064a463e9ea12f9aac7afc3` |
| English | `cb2ca177cd4daf935894dee71ea37649c2763da90f4f5be746d365467674fa91` |
| Patch | `ccf096e8e77680a59c527cc751385d25cc8f5c158492afa8d0614b3c109181ea` |
