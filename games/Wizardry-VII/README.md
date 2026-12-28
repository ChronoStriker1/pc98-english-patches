# Wizardry VII: Crusaders of the Dark Savant

Sir-Tech / ASCII, 1994 (PC-9801 / PC-9821, v1.20J).

![Vi Domina rocket encounter with restored Sir-Tech English font](Dialogue.png)

![Turn-based combat against 3 Phoots in English](Combat.png)

![Character sheet and inventory in English](Status.png)

![First-person 3D forest exploration in English](Exploration.png)

![Title screen](Title.png)

## What is translated

- `CDS16/MSGJ.DBS`, `MSGJ.HDR`, `MISCJ.HDR`: All `10,985` Huffman-packed script records (`7,186` dialogue, narration, encounter, puzzle, item, and NPC keyword strings), preserving all control codes and branch keywords.
- `CDS16/SCENARIO.HDR` & `VINIT.OVR`: Restored native Sir-Tech English proportional/bitmap UI rendering (`VBFONT0.VGA`, `VBFONT2.VGA`) across menus, character creation, status sheets, inventory, skills, spells, combat, and disk dialogs while loading the localized data banks.
- `CDS16/VMNPCJ.OVR`: Adjusted NPC typewriter font/line spacing and added case-insensitive English keyword matching (`a-z -> A-Z`) for typed `TALK` prompts.
- `CDS16/SCENARIJ.DBS` (`250` monsters, `96` NPCs), `PCFILE.DBS` (`8` pre-made characters), `MUSE3.DRV`, `VINSTALL.EXE`, and boot scripts.

## Extra changes

- **Unpacked `CDS16/DS.EXE`:** Unpacked the 4-layer copy-protection/anti-debug stub (whose prefetch-queue check rebooted NP2kai) into a clean real-mode MZ executable and fixed English word spacing (`strcat_sp`) across all 5 overlays.

## Good to know

- **Emulator & hardware:** Boot with 13 MB extended memory (`CONFIG.SYS` loads `VMOUSE.SYS` and `MUSE3.DRV`, no `HIMEM`/`VEM486` required) and a **PC-9801-86** sound board for FM music and SFX.
- **Controls:** Mouse or keyboard shortcuts. Click compass arrows to explore, click a party member to view `ITEMS`/`SKILLS`/`MAGIC`, and type English keywords in upper or lower case during NPC `TALK` prompts.
- **Saving & quitting:** Click the Disk icon -> `SAVE & QUIT`, then `QUIT GAME` from the Main Menu to return cleanly to `A:\CDS16>`.

## Testing

Later dungeons/New City typed keyword trees, Wizardry VI import, and the ending were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, Main Menu, Config, Character Creation (`CHRONO`) and party setup, opening cutscenes, Starter Forest 3D exploration, character sheet/inventory/spellbook, Vi Domina NPC encounter, live combat (`3 PHOOTS`), `SAVE & QUIT`, cold-reboot `LOAD SAVEGAME`, clean exit to `A:\CDS16>`, and FM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): party, forest, and panel verified on the real screen, saved, full reset, and reloaded.

## Apply the patch

1. Start with an untouched copy of `Wizardry VII.hdi` from `Wizardry VII [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Wizardry VII (English).ips`](Wizardry%20VII%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `bf49a789d41cf8f826a9421fc41559daf141e27a44ff5143cf6e796ecb10bd8b` |
| English | `cef9dff44d7b51429a2121d563196f353d6407f1942918013b55d13d9be431f2` |
| Patch | `cef489861621ec0f4a11a34252134c5ad8fd8d1fb0f576a382db47c0e2e32c33` |
