# 98 Stadium

Nihon Softec.

![Match menu in English](MatchMenu.png)

![Player editor](PlayerEditor.png)

![Title screen](Title.png)

## What is translated

- All modes, match menus, the parameter editor, and the save and load lists.
- All 8 teams and 143 players, the logo and the scoreboard.

## Good to know

- Starts without the separate boot floppy. The patch adds the missing program and skips the floppy check.
- Arrow keys move, X confirms and Z cancels. Hold F1 in a match for the menu.

## Testing

This game has not been played from start to finish. Testing was done in the NP2kai emulator.

- Checked: Title, exhibition setup, lineup, match menus, scoreboard, cut-scenes, free batting, a complete home run derby, watch mode, the opening games of a tournament and the parameter editor.
- Saved, restarted and loaded the save.
- No full match was played by hand, and no tournament was finished.

## Apply the patch

1. Start with an untouched copy of `98 Stadium.hdi` from `98 Stadium [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`98 Stadium (English).ips`](98%20Stadium%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `a3a3d0b5eeacb635e7310ca3c791e386a966547d3a4ff45e5aba3bd7caed0f1a` |
| English v1 | `40330a029c3b6c99c20a7ad99d1764494821f763f01d23c00267e9f1db627e8f` |
| Patch | `3d85326f19f29e8a15b3298a4c1a4e9ecd4386553269421f8200ffefe65f6544` |
