# ShadowCaster

Raven Software / Origin / Infinity, 1995 (PC-9821).

![Obelisk message in English during first-person exploration](Obelisk.png)

![First-person dungeon combat](Gameplay.png)

![Shapeshifted into Maorin form](Maorin.png)

![Opening story text in English](Story.png)

![Title screen](Title.png)

## What is translated

- Opening and ending story text.
- All 66 item names, all in-game messages, health/power readings, and all 15 obelisk, spirit, journal, and book messages.
- Save, load, and difficulty prompts, Japanese staff credits, and startup/DOS-extender error messages inside `SHADOW.EXE` (preserving exact file size).
- Original title screen, menus, difficulty names, and Raven/Origin credits were already English.

## Good to know

- **Requirements:** i386 or better, 256-color PEGC graphics, a mouse, extended memory (at least 3 MB; tested with 13 MB), and a **PC-9801-86** sound board (with a PC-9801-118 the game stops with `Digital Sound hardware not found`).
- **Extra changes:** `CONFIG.SYS` loads `HIMEM.SYS` instead of `VEM486.EXE` (the game did not start under `VEM486.EXE` in NP2kai), and `AUTOEXEC.BAT` starts the game automatically instead of stopping at the DOS prompt.
- Controls: arrow keys or left mouse button in the view to move; `K` to attack, `J` to jump, right-click to pick up/use items and obelisks; stone buttons at bottom-right switch shapeshift forms.
- Uses BPS format because the hard-disk image is 20 MB (over the 16 MB IPS limit). MS-DOS remains in Japanese.

## Testing

The game was not played past the opening area. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening story, new game, first combat, Health Potion and Fire Wand pickups, first obelisk, Maorin shapeshift, automap, saving, and cold-restart reload; ending and later obelisk/message texts were also verified on screen via test copies.
- Checked on a PC-9821Cu10: started, played, saved, rebooted across a full reset, and reloaded the saved game. Sound was not confirmed on the Cu10.
- Not tested in live play: playing past the first area or speech audio clips.

## Apply the patch

1. Start with an untouched copy of `ShadowCaster.hdi` from `ShadowCaster [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`ShadowCaster (English).bps`](ShadowCaster%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `ca043eddb5515dc622699717bad06cede84fc4f80822f287fd6174d118e901b9` |
| English | `ab4d79af10f79e1dc04a37f1262a5c38cfb5b584513b15609c67b4fd16f5cf71` |
| Patch | `de8a58c960a07c056369cdf052b7de6fd62add4ee1e6d7171e1928d273f093af` |
