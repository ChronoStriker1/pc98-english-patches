# Worlds of Ultima: The Savage Empire

Origin Systems, Inc. / Pony Canyon, Inc., 1992 (PC-9801 / PC-9821).

![Intanya conversation in Eodon with English keywords and centered Name button](Dialogue.png)

![Looking at Triolo inside Intanya's hut with portrait and English text](Look.png)

![Party inventory and combat mode display in English](Inventory.png)

![Character status screen in English](Status.png)

![Opening story page in Origin's proportional English font](Story.png)

![Title screen and main menu](Title.png)

## What is translated

- **Main game executable and Ultima VI engine hooks (`SAVAGE/GAME.EXE`):**
  - Translates all executable UI, HUD, combat, inventory, status, action, compass, and prompt strings while preserving native binary data tables.
  - Forces pure English ASCII input at the `TALK` prompt, updates `F1`/`F2`/`F3` shortcuts (`Name`/`Job`/`Bye`), centers the bottom-bar `Name` button, and fits combat modes (`Manual`, `Ranged`, `Charge`, `Flee`, `Melee`) and status labels cleanly inside their frames.
  - Restores Origin's native English word-wrapping path, preserves trailing spaces after highlighted `@keyword` tokens, and upgrades the `TALK` keyword matcher to 4+ character English prefix matching (with exact matching for short words).
- **Complete 68-NPC dialogue bank, object descriptions, and midgame cutscenes (`SAVAGE/TALK.LZC`, `SAVAGE/LOOK.LZC`, `SAVAGE/MIDGAME1.LZC`–`MIDGAME5.LZC`):**
  - Translates all `68` LZW-compressed NPC conversation scripts (updating all `1,780` jump offsets and `8` string-table pointers, standardizing recurring names while preserving `15` deliberately distorted dialect/drunken speech passages from the Japanese script), all `471` `LOOK.LZC` descriptions, and all `32` `MIDGAME1..5.LZC` cutscene messages sized to fit within the `16×8` message window.
- **Intro, character creation, endings, save utility, and virgin save state (`SAVAGE/SAVAGE.EXE`, `SAVAGE/SFORM.EXE`, `SAVAGE/SAVEGAME/OBJLIST`):**
  - Translates all `11` opening story pages, character creation prompts, both ending sequences (`13` Aiela screens and `12` Tristia screens, all sized to fit cleanly within the 5-line narration box with zero arrow overlap), and `SFORM.EXE`.
  - Localizes Triolo's starting roster name and clears the pre-created flag so `Create New Character` works out of the box. All native English pixel-art assets are preserved untouched.

## Good to know

- **Controls:** Use arrow keys to walk, `L` (Look), `T` (Talk), `U` (Use), `G` (Get), `M` (Move), `A` (Attack), `R` (Rest), `B` (Begin/Break off combat), `F1`–`F6` (party inventory/status), `S` (Save), and `Ctrl+Q` (Return to DOS). During `TALK`, press `F1`/`F2`/`F3` for `Name`/`Job`/`Bye` or type English keywords (first 4+ letters or full short words).
- **Intanya's opening manual questions:** Accepted English keywords by topic are `waterproof` (notepad), `cold` or `reptilian` (eyes), `memory` (missing), `bowie` or `knife` (trusty friend), `time` or `capsule` (valley), `clash` (between tribes), `wilde` or `beige` (expedition), `coatl` (page 1), and `nahuatla` (tribe).

## Testing

A full campaign playthrough, later tribes/caves, live combat, and the floppy formatting utility (`SFORM.EXE`) were not played through. The `Charge` mode and the `15` restored speech-distortion passages were checked in emulator/data rather than live on hardware. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: all `11` opening story pages, character creation, Intanya's quiz, English `TALK` conversations, Look, inventory, status, movement, Rest, saving, cold-reboot reload, returning to DOS, both ending sequences (`13` Aiela and `12` Tristia screens), all `32` `MIDGAME1..5` cutscene messages, `Charge` and extreme status values, a v1 save loading in v3, and `PC-9801-86` FM/OPNA audio parity against the original image.
- Checked on a PC-9821Cu10 (using the exact released v3 HDI): opening story, Intanya's manual question, conversation with the `Name` button, `Manual`/`Ranged`/`Flee`/`Melee` combat modes, walking with keys and mouse, village music, saving, cold-reboot reload, and returning to DOS.

## Apply the patch

1. Start with an untouched copy of `Worlds of Ultima - The Savage Empire.hdi` from `Worlds of Ultima - The Savage Empire [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Worlds of Ultima - The Savage Empire (English).ips`](Worlds%20of%20Ultima%20-%20The%20Savage%20Empire%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `5d598ae0902254d742a30b36bf8bd34a93e0a0f4743c334c8730f46c5daa10fe` |
| English | `efe1a62bbc1a798ec0899aa953493b9601fdd481ce6a52b9df927059eb1d0a2c` |
| Patch | `7ef2a69f5614ede5e8fe0b033f0cf337d280d86b2160bde6951496d59f8aa7c2` |
