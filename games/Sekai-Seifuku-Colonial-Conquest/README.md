# Sekai Seifuku: Colonial Conquest

SSI (1985) / Victor Musical Industries (1989).

![Strategic world map gameplay in English](Gameplay.png)

![Game and player setup in English](Setup.png)

![Redrawn WORLD CONQUEST title screen](Title.png)

## What is translated

- All menus, dialogs, prompts, messages, buttons and status-line text.
- All world region names, six great powers and seasons.
- Setup screen, symbol legend, score/war status windows, file windows and the game's disk-error screen.
- The drawn Japanese title (`世界征服`), redrawn as `WORLD CONQUEST` in the original colors (staff credits were already in English).

The text table is relocated and drawn half-width so all English text fits without abbreviations.

## Good to know

- Left mouse button selects; right mouse button switches between the map and menu bar.
- When moving armies or fleets, the **left** arrows add and the **right** arrows subtract, matching the original game.
- Saved games (`.GAM` in the root folder) keep the same format as the Japanese version.
- The original Japanese map labels one inland Chinese region `山川`, which is rendered here as `Shanxi` based on its position between Outer Mongolia, Manchuria, Sichuan and Fujian.
- The original `COLONIAL.EXE` leaves a command-line length byte uninitialized when spawning `MAIN.EXE`; standard MS-DOS boots normally, though custom minimal DOS launchers should zero that byte before exec.
- MS-DOS, its drivers and extra DOS tools remain in Japanese.

## Testing

No campaign was played to its natural end. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, setup, all three scenarios, all menus, war preparations, espionage, army/fleet moves, combat, all four seasons, demo mode, disk-error screen, region labels, and cold-restart save/reload (`CHRONO.GAM`). Both Game Over windows were verified via memory writes; all 372 texts were read back from the patched image.
- Checked on a PC-9821Cu10: saved a 1914 game, cold-reset and reloaded cleanly.
- Not tested: sound or playing a full campaign to natural victory.

## Apply the patch

1. Start with an untouched copy of `Sekai Seifuku - Colonial Conquest.hdi` from `Sekai Seifuku - Colonial Conquest [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Sekai Seifuku - Colonial Conquest (English).ips`](Sekai%20Seifuku%20-%20Colonial%20Conquest%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `2333c726cd1ebf52bbda2b3258625c9f86fc2e771b110ea7b7c974fe16d896de` |
| English | `03313bd3963830d1ebf2476da09a099de001f1b24bd242083e5f95d29abbad1f` |
| Patch | `0e9ba8644066d58e5f57de1e550b6dbf259703d362a3fea7e050abf0fd96b6b5` |
