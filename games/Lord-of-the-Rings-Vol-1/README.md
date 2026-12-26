# The Lord of the Rings, Volume I: The Fellowship of the Ring

Interplay / Electronic Arts Victor, 1992 (PC-9801). Japanese title: *Yubiwa Monogatari, Dai-1-kan: Tabi no Nakama*.

![Leaving Bag End with Sam and Pippin in English](Gameplay.png)

![Frodo Baggins character attributes panel in English](Attributes.png)

![Latin keyword entry grid asking about GREENDRAGON](Keyword.png)

![Griffo Boffin reply about the Green Dragon in English](Dialogue.png)

![Redrawn The Lord of the Rings Volume I title screen](Title.png)

## What is translated

- All `2,447` banked text entries across `3,392` locations: opening and chapter subtitles, map descriptions, NPC conversations, keyword questions and replies, NPC names, inventory, commands, status panels, save prompts, and game installer text.
- Redrawn illustrated title logo and subtitle (`The Lord of the Rings / Volume I: The Fellowship of the Ring`) in the game's native image format and palette.
- Executable enhancements: uses the game's original proportional Latin alphabet with English word wrapping and a Latin letter/number keyword entry grid; preserves oak-tree vs. orc distinctions across both map volumes; fixes a stray byte between `SHADOW` and `QUEST`, a branch count, and two missing wildcard bytes across all `656` verified script branch destinations.

## Good to know

- **Controls:** Press `1` for a new game or `2` to continue; `Esc` skips the opening sequence. Walk with the arrow keys and right-click for the command bar. `V` shows attributes, `U` then `2` lists items, `L` lists potential leaders, and `T` opens the talk menu (`T` then `1` recruits Sam and Pippin near Bag End).
- **Asking questions:** Use `T` then `3`, pick an NPC, press `Q`, type an English keyword, and press `Enter` (case and spaces do not matter; e.g., `news`, `green dragon` or `GREENDRAGON`, `OLDFOREST`, `STRIDER` / `RANGER`).
- **Saving and quitting:** Press `O` then `2` to save (choose a slot and confirm with `1`; there is no save-name field). Press `O` then `4` then `Y` to quit to DOS.
- MS-DOS and its utilities remain in Japanese.

## Testing

Later chapters and endings were checked structurally, not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening birthday scene, Bag End and Hobbiton, party recruitment, attributes, items, Griffo Boffin's keyword replies (`NEWS`, `GREENDRAGON`), saving in slot 1, quitting to DOS, cold-reboot reload restoring the party inside Griffo's house, asking another question, and opening the attack target list.
- Checked on a PC-9821Cu10: started a new game, walked to the road below Bag End, saved in slot 1, rebooted across a full reset, and loaded the saved game back cleanly; title music matched NP2kai at the same tempo.
- Not tested in live play: hostile combat, later chapters, or endings.

## Apply the patch

1. Start with an untouched copy of `Yubiwa Monogatari (Lord of the Rings) Dai-1-kan - Tabi no Nakama.hdi` from `Yubiwa Monogatari (Lord of the Rings) Dai-1-kan - Tabi no Nakama [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Lord of the Rings Vol. 1 (English).ips`](Lord%20of%20the%20Rings%20Vol.%201%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `47a5593bccdd47d2fed26a7964fd99eaa0f32312ea3526358edf84831f0abd67` |
| English | `3fcbe4dab76ed14a7a55d558181a9e414a5c2f3ede146ae02ca89a200294a285` |
| Patch | `29bdee52faba47cb565d226397dd2941ec842ea63d80aec35180f44ca4159b60` |
