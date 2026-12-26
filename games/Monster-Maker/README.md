# Monster Maker

Sofel / Wiz, 1992 (PC-9801).

![Board gameplay with proportional English card labels](Board.png)

![Character selection cards in English](Characters.png)

![Card Guide character profile in English](Profile.png)

![Title menu in English](Menu.png)

![Redrawn Monster Maker title ribbon](Title.png)

## What is translated

- All 1,656 text entries across 2,131 locations: both main and fortune programs (unpacked from DIET to MZ executables), all 68 Card Guide profiles, all 28 ending scripts, monster type tables, shop controls, disk/loader errors, and mouse/sound driver messages.
- Custom proportional bitmap font for cards and Card Guide (`273`-pixel word-wrapping), widened character class records (`10 -> 14` bytes), and centered 62-column ending text.
- Redrawn title ribbon lettering (`MONSTER MAKER`) over the original scroll shading (`104` GRH and `50` LZ resources audited; card art, portraits, and WIZ logo preserved).

## Good to know

- Controls: arrow keys and `Return` to select cards; right-click to open the action menu (`Card Guide`, `System -> Save` / `Quit`); `Fortune` on the title menu opens the fortune teller.
- Saving: `System -> Save` writes one unnamed save slot (`MM\MM_MAIN.DAT`, shipped empty).
- Mouse driver note: the game's own `MOUSE2A.COM` modifies the previous mouse-interrupt owner; on this disk `QMOUSE` loads in upper memory cleanly, though the game does not require `QMOUSE` at all if you boot a custom `CONFIG.SYS` without upper memory.
- MS-DOS 6.20 and `VEM486.EXE` remain in Japanese.

## Testing

A full campaign and all 28 endings were not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: intro, redrawn title, character select, party expedition, board, Card Guide profile, treasure menu, monster targeting, battle, fortune telling, saving, quitting, and cold-restart reload (plus shop, reward, and ending scenes verified on disposable test copies).
- Checked on a PC-9821Cu10: started, played, saved, rebooted across a full reset, and reloaded the exact same players and cards; title music matched weakly.
- Not tested in live play: a full campaign or every ending script.

## Apply the patch

1. Start with an untouched copy of `Monster Maker.hdi` from `Monster Maker [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Monster Maker (English).ips`](Monster%20Maker%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `b0829ab583e6e23b2986df3bc37aa3d155e34d9a1ef6d082143a6d6319edcafd` |
| English | `d437ed6b86d0bb3c3645ee52b8207ceeff3ab65c17dfba43bd6ac0aca31f915d` |
| Patch | `6146a992e13fd9038f79b7542c1c79267f47d88f26803ef8e18b867e184a352b` |
