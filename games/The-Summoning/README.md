# The Summoning: Asu e no Shoukan

Event Horizon Software / Strategic Simulations, Inc. / Ving, 1993 (PC-9801 / PC-9821).

![Malachi portrait dialogue with clickable red-underlined English keywords](Dialogue.png)

![Skull signpost read in English](Signpost.png)

![Expanded Character and Inventory HUD in English](HUD.png)

![Character creation attributes screen in restored proportional serif font](Attributes.png)

![Main menu in English](Menu.png)

![Title screen](Title.png)

## What is translated

- **Native Event Horizon proportional English font engine (`SUMMON\CODE.1` & `SUMMON\CODE.2`):** Restores and hooks the original proportional serif (`RESOURCE[0]`) and body (`RESOURCE[1]`) bitmap fonts with silver/gold palette remapping preserved.
- **All `2,733` audited rows plus unextracted disk strings across `SUMMON\JTEXT`, `SUMMON\JA`, `SUMMON\KA`, `SUMMON\CODE.1`, `SUMMON\CODE.2`, `SUMMON\SUMMON.COM`, and `SUMMON\SETUP.EXE`:** Opening/ending narration subtitles, Main Menu (`Load Data`, `Create Character`, `Select Character`), pre-made character selector, character creation (ASCII name entry with Backspace, attributes, weapon/magic training, Rowena's handoff), NPC dialogue with `@` player-name expansion and clickable red-underlined `(Topic:display)` tags, all 254 Ask-About display/lookup keywords (case-insensitive English typing with internal keyword fallback), status bar (`HP`, `SP`, `W`, `A`), expanded Character & Inventory sheet (`ST`, `AG`, `EN`, `AC`, `TL`, `PW`, `lb`, `EXP`), Disk/Game Options menus, and all `1,107` level signpost entries (`395` unique signs) decoded via a lossless 16-bit bigram table.
- **Artwork:** `SUMMON\RESOURCE` title logo, icons, portraits, and `SUMMON\VING.SCR` exit splash were already native English and are preserved untouched.

## Good to know

- **Controls:** Hold left-click on the dungeon floor to walk; left-click NPCs, doors, or skull signposts to talk/open/read; click the sword/staff area (or press `/`) to toggle the `HP / SP / W / A` status bar; click the character portrait to open the Spell Gesture casting bar (`Esc` to close); drag the stone HUD divider upward to open the expanded Character & Inventory sheet. Click underlined topics or type keywords into Ask-About, Name, and Save prompts (`Backspace` supported, case-insensitive). Press `Esc` or `Enter` during the opening to jump to the Main Menu.
- **Saving & quitting:** Open the expanded HUD -> click the red floppy disk icon -> choose `save` (`A:\SUMMON\SAVES\`). To exit cleanly to DOS (`A:\SUMMON>`), open the Disk Menu -> `game` -> `quit` -> press `Y`, then `Enter` at the VING splash screen.

## Testing

Winning a fight, spells, later floors, bosses, the ending, `SETUP.EXE`, and Roland MIDI modules were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: fresh boot through opening subtitles, title, Main Menu, `Select Character`, full character creation (`Chrono`), Antechamber HUD & expanded Character/Inventory sheet, Malachi dialogue with clickable red keywords and typed `coins`/`bye`, live Skull Signpost reading, saving to `A:\SUMMON\SAVES\d200.sav`, cold-reboot reload restoring position, stats, and Bag of Coins, clean exit to `A:\SUMMON>`, and `PC-9801-86` FM/OPNA audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): opening and title with music at the right tempo, `Select Character` and `Create Character` (name, random attributes, sword and magic training), talk to Malachi, walking through the first area into the second, combat (loss returning to opening), saving from the red disk, loading from the disk menu and from `Load Data` after a full restart, and quitting cleanly.

## Apply the patch

1. Start with an untouched copy of `The Summoning - Asu e no Shoukan.hdi` from `The Summoning - Asu e no Shoukan [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`The Summoning - Asu e no Shoukan (English).ips`](The%20Summoning%20-%20Asu%20e%20no%20Shoukan%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `dd3b9627841c051a944faf995ad84cdc143dc2fac97c8b0ee6ce38f0ab3de029` |
| English | `e4aa9896d6dfad48a30b1f6d5fbd2519514673392d9e874d62f636d2d1e89eed` |
| Patch | `e978f8e34219b565debce4433f4f49667c2bfc67dfff34c84f25f05d35529af6` |
