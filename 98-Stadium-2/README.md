# 98 Stadium 2: Shoko's Challenge

Japanese title: 98 Stadium 2. Nihon Softec.

![Story mode dialogue in English](Story.png)

![Parameter editor](ParameterEditor.png)

![Title screen](Title.png)

## What is translated

- All modes, match menus, the parameter editor, and the save and load lists.
- The whole story mode, team and player names, and text in the artwork.

## Good to know

- Starts without the separate boot floppy. The patch adds its files to the hard-disk image.
- Needs a mouse for the title, story and editor.
- In a match, arrow keys move, X confirms and Z cancels. Hold F1 for the menu.

## Testing

This game has not been played from start to finish. Testing was done in the NP2kai emulator.

- Checked: Title, exhibition setup, lineup, match, match menus, scoreboard, editor, the story opening, all four story matches and the ending.
- Saved, restarted and loaded the save.
- Later story parts were reached with test shortcuts.

## Apply the patch

1. Start with an untouched copy of `98 Stadium 2.hdi` from `98 Stadium 2 [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`98 Stadium 2 (English).ips`](98%20Stadium%202%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `6a93adf85eeba84e37ed1cb3ed62fe5fb86b162defed9aefe32d81b04af0bd00` |
| English v1 | `a2ccad0030bfdb4aafa79042318cc4de42a3d218e6237bb6ad49d7011e9b80c0` |
| Patch | `6f9950171990e0dc31f5c8232cf371890a91189a46d8f338f0b9b3877c1cf05f` |
