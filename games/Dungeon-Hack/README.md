# AD&D Dungeon Hack

DreamForge Intertainment / Strategic Simulations, Inc. (SSI), 1993 (PC-9801 / PC-9821).

![3D dungeon corridor with a Hobgoblin and English Character Info sheet](Gameplay.png)

![Choose Character screen with biography in English](Character.png)

![Dungeon Customization sliders and options in English](Custom.png)

![Camp menu and dungeon seed readout in English](Camp.png)

![AD&D Dungeon Hack 256-color title screen](Title.png)

## What is translated

- All `816` banked text entries across `834` locations (`HACK\OPEN.RES`, `HACK\HACK.RES`, `HACK\AESOP.EXE`, `HACK\SETUP.EXE`, and hardware drivers `FM26K.COM`, `PCM86.COM`, `BLASTER.COM`, `H_EGM.COM`):
  - Blanked the duplicate Japanese opening/ending subtitle set in `HACK\OPEN.RES` so only the original English captions display cleanly without overlapping text.
  - Character creation, all 22 pre-generated character biographies (aligned to canonical names and wrapped to 68 columns), dungeon difficulty and customization menus, items, spells, monsters, exploration and combat messages, camp/rest/save/load prompts, Hall of Fame, and Monsters Vanquished tables.
  - All non-dialogue graphics (`OPEN.RES`, `HACK.RES`, `AP.TIF`) were audited; the title logo, main menu, character creation UI, 3D dungeon HUD, compass, Camp menu, Character Info, Hall of Fame, and Monsters Vanquished graphics were already 256-color English in the original release.

## Good to know

- **Engine fixes (`HACK\AESOP.EXE`):** Fixed character biography pagination so page 2 advances 1 byte per ASCII character instead of 2 Shift-JIS bytes, and replaced the 2-line bottom message bar routine with a word-boundary wrapper at 70 columns.
- **Extra changes (EMS, auto-boot, and default sound driver):** Enabled `DEVICEHIGH=A:\TOOLS\VEMEMM.SYS` in `CONFIG.SYS` (fixing an `INT 67h` boot crash caused by the original image's commented-out line) and added `CD \HACK` / `HACK.BAT` to `AUTOEXEC.BAT` so the game starts automatically on boot. Switched the default sound driver in `HACK\HACK.BAT` and `HACK\DH.CFG` from `PCM86.COM` to `FM26K.COM` (`PC-9801-26K FM / CanBe`) so it boots cleanly on both PC-9801-118 and PC-9801-86 sound configurations; players on a PC-9801-86 sound board can run `SETUP.EXE` in `A:\HACK` to select `PCM86.COM`.
- **Controls:** Mouse-driven for menus, character creation, movement arrows, attack/weapon slots, items, compass, and `CAMP`. `Space` / `Enter` advances intro and dialogs; `Esc` opens Camp, Rest, Save, Load, and Exit Game.
- Uses BPS format because the hard-disk image is 20 MB (over the 16 MB IPS limit). MS-DOS and its drivers remain in Japanese.

## Testing

A full multi-level dungeon run was not played. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai (PC-9801-118 2-boot playtest plus PC-9801-86 boot check): intro logo and single-line English subtitles, title menu, Choose Character (bio page 1 and page 2), Create Character, Difficulty, Custom Dungeon, 3D dungeon view, live combat, Character Info, Camp menu, Monsters Vanquished, Hall of Fame, Rest, Save Game, Exit to Main Menu and Quit to DOS, cold-reboot reload restoring the exact dungeon corridor, level, and seed, and `SETUP.EXE`.
- Checked on a PC-9821Cu10: started, created a new hero in a random dungeon, saved to slot 1, rebooted across a full reset, and loaded back with the same position, heading, and wounds; opening music matched NP2kai at the same tempo.
- Not tested in live play: deep dungeon floors, ending sequence, or `PCM86.COM` / `BLASTER.COM` sound output.

## Apply the patch

1. Start with an untouched copy of `Dungeon Hack.hdi` from `Dungeon Hack [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Dungeon Hack (English).bps`](Dungeon%20Hack%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `069b6b1f5ec102b249ff5296e7f477fb60649c71024eee4b0e537fe4164e16eb` |
| English | `d32e903c3e09dd92eb3142332c59ab63f126766a85040bdb03f4f428dcf2121f` |
| Patch | `5e9fa83ce4badfe3a2aa3ae9b04f4b2e388d33974513edbb29b6dff6a59f5624` |
