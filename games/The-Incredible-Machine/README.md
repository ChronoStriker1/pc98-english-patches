# The Incredible Machine

Dynamix / Sierra On-Line (PC-98 version by Cybelle).

![Puzzle goal in English](Goal.png)

![Machine building gameplay](Gameplay.png)

![Title screen](Title.png)

## What is translated

- Goals of all 87 puzzles and Freeform Mode text.
- All 22 in-game messages (quit, restart, passwords, saving/loading, solved puzzles and errors).
- The entire setup menu (sound, animation speed, installer and error messages) and the goodbye message.

Puzzle titles, window titles and button labels were already in English and are unchanged.

## Good to know

- Play with a mouse. Right-click in the work area to return to the control panel; click the wrench for Freeform Mode.
- Uses a custom English font (Liberation Sans Bold) in place of full-width Japanese characters, and switches setup help lines to yellow for readability.
- Progress is saved in `TIM.CFG` alongside puzzle passwords; Freeform Mode saves custom machines to disk.
- Only `TIM.EXE` and `CSUM.EXE` are changed; MS-DOS and its startup messages remain in Japanese.

## Testing

Not all 87 puzzles were solved by hand. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: all 87 puzzle goals, all 22 messages, setup menu, installer run, puzzle 1 solved, Freeform machine saved, cold-restart reload and password restore.
- Checked on a PC-9821Cu10: saved, cold-reset and reloaded cleanly.
- MIDI sound and solving puzzles 2 to 87 were not tested.

## Apply the patch

1. Start with an untouched copy of `The Incredible Machine.hdi` from `The Incredible Machine [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`The Incredible Machine (English).ips`](The%20Incredible%20Machine%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `56e69d135e08f29b612bc1dd2d7a1dde6225201e43f7df4b487beb4ff575860c` |
| English v1 | `57f5982cdba3535559b6aaff1db43dbbc030da151ca08671a7e209777e6b639e` |
| Patch | `67e1773d6bf89b002fd3d946b1bc71b82f9df044936c4d8c2cf2901c4c2b7126` |
