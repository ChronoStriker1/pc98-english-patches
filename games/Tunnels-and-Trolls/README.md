# Tunnels & Trolls: Crusaders of Khazan

New World Computing / StarCraft, 1990 (PC-9801 / PC-9821).

![City of Gull encounter and party HUD in English](Dialogue.png)

![Tavern prologue narration in English](Prologue.png)

![Exploring the City of Gull with translated movement and command icons](Gameplay.png)

![Character sheet for Chrono with stats and action icons in English](Status.png)

![Auto-Map grid in the City of Gull](Automap.png)

![Title screen with Analog/Digital and Game Start menus](Title.png)

## What is translated

- **Main game executable and UI (`TNT/TNT.EXE`, `TNT/T_INST.EXE`):**
  - Translates all `976` executable text entries, menus, character creation, character sheets, party order, movement modes, shop prompts, battle messages, status badges (`Good`, `Hurt`, `Pois.`, `Blind`, `Sick`, `KO'd`, `Petr.`, `Dead` — padded uniformly so each new status cleanly clears the previous word), and installer prompts.
  - Formats shop offers onto separate item and price lines (for example `Light crossbow` followed by `120 Gold`) and aligns proportional font widths and pointer tables.
- **Event script, spells, rumors, prophecies, and prologue (`TNT/EVED`, `TNT/PROLOG.DAT`, and supporting data tables):**
  - Translates all `4,001` event strings across `54` blocks, `63` spells, `77` rumors, `56` prophecies, and all `10` prologue blocks.
  - Joins fixed mid-sentence line breaks across event texts so the game's built-in word wrap flows cleanly, preserves paragraph breaks in the prologue, and harmonizes Khazan setting names (`Khazan`, `Gull`, `Phoron`, `Tallymark`, `Anthelios`, `Dhesiri`, `Goloe`, `Khara Kang`, `Lerotra'hh`, `Randall Twelveoaks`, and `Khazad Island`).

## Good to know

- **Controls:** Choose **First** on the title screen for a new party or select a numbered save (`Save 1` and `Save 2` are retained from the original disk; slots `3–5` are empty). Use the arrow keys or mouse to explore. Press **A** for Auto-Map and **M** for Move Selection (`Walk normally`, `Walk & search`, `Run`, `Climb`).
- **Character sheets & party commands:** Press **F1–F4** for character sheets (`U` items, `V` food, `X` spells, `Y` languages, `Z` exit). Press **R** to rest, **O** to change party order, **C** then **4** to save, and **C** then **5** then **1** to quit to DOS.
- **Lantern bearer:** The map view goes dark if the character carrying the light dies; the original Japanese edition behaves the same way.

## Testing

A complete playthrough, every screen state, and spells in live combat were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening prologue, party creation, City of Gull, Archers' Guild, all `23` event texts updated in v3, all `64` ordered status transitions across each character memo, saving, cold-boot reload, clean return to DOS, a v1 save loading in v3, and FM/OPNA audio parity against the original disk image.
- Checked on a PC-9821Cu10 (using the exact released v3 HDI): prologue, new party creation, Gull welcome, haggling and buying a crossbow at the Archers' Guild (`Light crossbow` / `120 Gold`), the spike pit in Anthelios, combat status transitions (`Good`, `Hurt`, `Dead`) with no leftover glyphs, saving, full restart, reload, and clean quit.

## Apply the patch

1. Start with an untouched copy of `Tunnels & Trolls.hdi` from `Tunnels & Trolls [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Tunnels & Trolls - Crusaders of Khazan (English).ips`](Tunnels%20%26%20Trolls%20-%20Crusaders%20of%20Khazan%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `b73bdb3e94080940f84ae0bbe2c3ed4e153f79f8845296a46948f18273ce995e` |
| English | `2126bb6c69237e32a5403f9bba77f3dd0a7777bd0991c0c65e30eb465aa2c0b1` |
| Patch | `3b9105e2e296fdb35805bdd355314fe9cf2344eb3c7375a4dc6c27ef65ea52ce` |
