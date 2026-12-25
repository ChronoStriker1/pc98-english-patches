# El Dominion

Japan Clary Business / Riverhill Soft / Team Mega Brain, 1994 (PC-9801).

![Weapon equipment screen in English](Equipment.png)

![Construction commands menu in English](Commands.png)

![Daily population and construction report in English](Report.png)

![Technology list in English](Technologies.png)

![Title screen](Title.png)

## What is translated

- Title menu, name entry (with a redrawn English on-screen keyboard), castle setup and save/load prompts.
- Construction, action, resource, population, technology, level and daily report menus.
- All weapons, armor, spells, classes and equipment screens (`ITEM.TBL` widened from 30 to 36 bytes per entry; `TECHNICE.KKK` widened from 37 to 64 bytes with paginated display).
- Six in-game `.MBG` graphic plates.

## Good to know

- Controls: mouse-driven interface; use the English on-screen keyboard to enter a lord/kingdom name.
- Saves progress inside the game directory on disk (shipped in its original clean state).
- MS-DOS and its drivers remain in Japanese.

## Testing

The full campaign was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title screen, new game, name entry, first castle placement, construction/action/display/technology/equipment menus, daily report, saving, and cold-restart save reload.
- Checked on a PC-9821Cu10: started, saved, rebooted across a full reset, and reloaded with the same daily report. Sound was not confirmed on the Cu10 (volume was down); in NP2kai sound matches MS-DOS.
- Not tested: late-game combat, ending scenes, or rare error dialogs.

## Apply the patch

1. Start with an untouched copy of `El Dominion.hdi` from `El Dominion [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`El Dominion (English).ips`](El%20Dominion%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `54b5c2a64361e362a2d755e60f3f8406631e0bfac82b40f2b72512289fa64f51` |
| English | `d9590155af930426c817b07349205aa0c44834b2733e3a1490415d420a5c3598` |
| Patch | `328e51c047ae0cf0375045a187b775aa23b489d7498703a6e2ff1350b5947dab` |
