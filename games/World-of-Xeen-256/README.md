# Might and Magic: World of Xeen (256-color)

New World Computing / StarCraft, 1995 (PC-9821 PEGC 256-color).

![Mayor Gunther dialogue in Vertigo in English (256-color)](Dialogue.png)

![4-column Character Sheet in English](CharacterSheet.png)

![Norman's Ironworks weapons shop in English](Blacksmith.png)

![Live 256-color combat in Vertigo](Combat.png)

![Might and Magic: World of Xeen 256-color title screen](Title.png)

## What is translated

- All `4,467` text entries (`6,028` locations: `4,463` banked entries plus `4` unbanked compass directions `North`/`East`/`South`/`West`), `11` Borland C++ suffix-merged DGROUP constants (`Sorcerer`, `katana `, `rod `, `Armor Class`, `open`, `Poor`, `Low`, and shared format tails), and `3` full-width punctuation format strings across `WOX21\XEEN.EXE`, `WOX21\XEEN.DAT`, `WOX21\DARK.CC`, `WOX21\XEEN.CC`, and `WOX21\INTRO.CC`.
- **Combined World of Xeen mode fix:** Raised the hardcoded `XEEN.CC` `fstat().st_size` upper bound (`0x00b8723a -> 0x00c00000`) in both `WOX21\XEEN.EXE@0x8572` and `WOX21\XEEN.DAT@0xacc8` so the expanded English `XEEN.CC` keeps full combined **World of Xeen** mode active (World of Xeen title screen, both Darkside and Clouds intros under `Other Options`, combined `DARK??.SAV` + `XEEN??.SAV` saves, and cross-side travel).
- **Display upgrades in `WOX21\XEEN.DAT`:** Installed a 76-byte word-wrap hook for clean English dialogue paragraphs and adjusted the 4-column Character Sheet layout tables (icon positions, highlights, hitboxes, and tabs).

## Good to know

- **Video & memory:** Requires a PC-9821 with PEGC 256-color and extended memory (`VEM486.EXE /U`).
- **Controls & intros:** Press `Esc` to skip the opening intro to the World of Xeen title screen; `O` opens `Other Options` to view either the Darkside or Clouds intro at any time. To quit from the Control Panel, press `Q` and click the raised thumb on `"Are you sure you want to quit?"`.
- **Patch format:** Uses **BPS** because the original hard-disk image is 41.5 MB (FAT16), beyond IPS's 16 MB limit.
- MS-DOS and its drivers remain in Japanese.

## Testing

A full campaign across both sides of Xeen was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: Darkside and Clouds intro subtitles, `Other Options`, `World of Xeen` title and options menu, `Start Game Menu`, Slot 1 `Chrono`, Vertigo 3D exploration, `Game Info`, 4-column Character Sheet, Weapons Inventory, Quick Reference Chart, Spellbook, Quest Items, Vertigo Automap, live `Slime` combat, Blacksmith, word-wrapped `Mayor Gunther` dialogue, Control Panel, saving combined `DARK01.SAV` + `XEEN01.SAV`, clean Quit to MS-DOS, cold-reboot reload restoring `1 Chrono A 1`, and live FM music.
- Checked on a PC-9821Cu10: saved a new game in Vertigo, rebooted across a full reset, and `Load` brought back the exact same view; opening music matched NP2kai at the same speed, `Q` + raised thumb quit cleanly, and colors and control-panel text were clean on the real monitor.
- Not tested in live play: cross-side pyramid travel into Darkside Castleview, late-game quests, or the combined World of Xeen ending.

## Apply the patch

1. Start with an untouched copy of `Might and Magic - World of Xeen (256-color version).hdi` from `Might and Magic - World of Xeen (256-color version) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Might and Magic - World of Xeen (256-color version) (English).bps`](Might%20and%20Magic%20-%20World%20of%20Xeen%20%28256-color%20version%29%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (41,568,256 bytes) | `ea450692c297a4e2dc560b380addca68d87dd84f5995c8ae36fca28f6cde9ab6` |
| English | `6b4ca650fecacccc84b4f706966075ea7380696afbdd94f125ca2838fb8deb50` |
| Patch | `6af14b9c4a5fc35b58c2d02a358eb51211aad79c0fc46efe2e21b5afd93c9747` |
