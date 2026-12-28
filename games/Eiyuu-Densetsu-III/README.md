# The Legend of Heroes III: The White Witch

Japanese title: Eiyuu Densetsu III - Shiroki Majo. Nihon Falcom, 1994 (PC-9801 / PC-9821).

![Dialogue in Ragpick Village in English](Dialogue.png)

![Exploring Ragpick Village in English](Village.png)

![Equip and Status menu in English](Menu.png)

![Title screen in English](Title.png)

## What is translated

- All story scripts, books, NPC dialogue, chapter titles, all 129 map location names, items, equipment, magic, enemies, and save-slot location labels, with half-width 8x16 ASCII rendering and 48-column word-boundary wrapping.
- Start Menu, System Settings (`Display`: `Analog RGB` / `LCD 8-Shade`; `Sound Board`: `Beep` / `PC-9801-26K` / `PC-9801-73/86`; `Cache`; `Save Settings`), in-game Camp menus, Save/Load lists, and DOS startup/error messages.
- Title screen logo (`The Legend of Heroes III`, `The White Witch`, `Another Tale of Heroes`) redrawn over the original planetary astrolabe background.

## Good to know

- **Controls (keyboard only):** Arrow keys or numpad to move, `Space` or `Return` to confirm/talk/advance dialogue, `ESC` for the Camp menu or cancel. There is no mouse support.
- **Opening & quick start:** The ~8-minute animated opening played by `Start a New Adventure` cannot be skipped. Before any save exists, `Continue the Adventure` starts a new game directly in Ragpick Village.
- **Sound:** Choose `Beep`, `PC-9801-26K`, or `PC-9801-73/86` under `System Settings -> Sound Board` (uses Falcom's built-in sound drivers; no external DOS TSR is needed).
- **Virgin disk:** The patched image ships with zero saved games and preserves the HD edition's no-key-disk boot.

## Testing

Battles beyond the opening area, later chapters, magic/shop menus, and the ending sequence were not tested in live play. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: Start Menu, System Settings (Display and all three Sound Board options), full animated opening and title screen, Ragpick Village intro and outdoor exploration, Camp / Equip / Items / Other / System menus, saving to Slot 1 (`L 1 Ragpick`), clean quit to `A:\ED3-98>`, cold-reboot reload restoring exact position and stats, and FM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): booted into Ragpick Village, saved to Slot 1, rebooted across a full reset, and reloaded cleanly at the saved position.

## Apply the patch

1. Start with an untouched copy of `The Legend of Heroes (Eiyuu Densetsu) III - Shiroki Majo.hdi` from `The Legend of Heroes (Eiyuu Densetsu) III - Shiroki Majo [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Eiyuu Densetsu III - Shiroki Majo (English).bps`](Eiyuu%20Densetsu%20III%20-%20Shiroki%20Majo%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `c001da6f01f01fb8d97df94ddccec337c2e5bea4330c30702dafb9dfddc8cbad` |
| English v2 | `d822080a4a86dee6bdbf542915854a304c68bc6308a5121bbe073d36a1cb6127` |
| Patch | `659e80f990d8198368fea1afb7a8b53fe1be933ba463870c96ada95116f9bac2` |
