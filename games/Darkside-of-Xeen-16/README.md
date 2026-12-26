# Might and Magic V: Darkside of Xeen (16-color)

New World Computing / StarCraft, 1994 (PC-9801 / PC-9821 16-color).

![Zelda the Herbalist dialogue in Castleview in English](Dialogue.png)

![4-column Character Sheet in English](CharacterSheet.png)

![Live 16-color Goblin combat in Castleview](Combat.png)

![Castleview Automap showing North compass direction](Automap.png)

![Might and Magic V: Darkside of Xeen 16-color title screen](Title.png)

## What is translated

- All `3,364` text entries (`4,163` locations), `11` Borland C++ suffix-merged DGROUP constants (`Sorcerer`, `katana `, `rod `, `Armor Class`, `open`, `Poor`, `Low`, and shared format tails), and `3` full-width punctuation format strings across `DOX01\XEEN.EXE`, `DOX01\XEEN.DAT`, `DOX01\DARK.CC`, and `DOX01\INTRO.CC`.
- **Display upgrades in `DOX01\XEEN.DAT`:** Installed a 76-byte word-wrap hook for clean English dialogue paragraphs and adjusted the 4-column Character Sheet layout tables (icon positions, highlights, hitboxes, and tabs).
- **Startup free-space lockout fix (`DOX01\XEEN.EXE@0x6736`):** Changed 6 bytes to zero the startup free-space threshold (`390,000` / `666,000` bytes -> `0`). On the original 10 MB hard-disk image (`1.3 MB` free), making a second save left `176,128` bytes free, causing the original executable to refuse to boot with `"Not enough free space on the hard disk"` even though it only overwrites `DARK.CUR`. With this fix, the game boots and loads cleanly with two saves on disk, overwriting existing slots works, and a third `Save As` cleanly warns `"Not enough space on hard disk to save."`.

## Good to know

- **Save-slot capacity on the original 10 MB disk:** The original hard-disk image has `1.3 MB` free and each save needs ~`380 KB` plus the `DARK.CUR` work file, so the disk holds two saves cleanly (one `New Game` plus one `Save As`), and either slot can be overwritten with `(S)Save`.
- **Memory & controls:** Runs in standard 16-color PC-9801 mode with extended memory (`VEM486.EXE /U`, tested at 13 MB in NP2kai). To quit from the Control Panel, press `Q` and click the raised thumb on `"Are you sure you want to quit?"`.
- MS-DOS and its drivers remain in Japanese.

## Testing

A full campaign was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: NWC intro logo and pyramid subtitle, Darkside of Xeen title and options menu, `Start Game Menu`, Slot 1 `Chrono`, `Zelda the Herbalist` and `Jethro the Cartographer` word-wrapped dialogues, Castleview 3D exploration, `Game Info`, 4-column Character Sheet, Inventory, Quick Reference Chart, Spellbook, Quest Items, Castleview Automap (`North`), live `Goblin` combat, Control Panel, saving 2 slots (`Chrono` + `Second`, `176,128` bytes free), cold-reboot startup and reload of Slot 1, `(S)Save` overwrite, `(A)Save As` full-disk warning, clean Quit to MS-DOS, and live FM music.
- Checked on a PC-9821Cu10: saved a new game in Castleview, rebooted across a full reset, and `Load` brought back the exact same view; opening music matched NP2kai at the same tempo, `Q` + raised thumb exited cleanly, and the monitor picture was clean.
- Not tested in live play: late-game dungeons and quests beyond Castleview, or the ending.

## Apply the patch

1. Start with an untouched copy of `Might and Magic V - Darkside of Xeen (16-color version).hdi` from `Might and Magic V - Darkside of Xeen (16-color version) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Might and Magic V - Darkside of Xeen (16-color version) (English).ips`](Might%20and%20Magic%20V%20-%20Darkside%20of%20Xeen%20%2816-color%20version%29%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `2c35b7fda24c4a57a91c399e0e25d73f8ee9e98cd0bda40833739802fe9b7adb` |
| English | `9f80cc67d3c8ba3c24d2fce8b16873aeebf7524c7c1fb0e5762a85493101b7dc` |
| Patch | `21690a729dfb8b98d9682c5b49fb6dbf459d1f6706f5eec64fd84fb598e1f639` |
