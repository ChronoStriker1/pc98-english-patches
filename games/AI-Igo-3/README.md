# AI Igo 3

Bruce Wilcox / Something Good.

![A 9x9 game in English](Gameplay.png)

![Settings window](Settings.png)

![Title screen](Title.png)

## What is translated

- All menus, settings, prompts, game messages, move comments, hints, joseki, tactics, edit mode, printer messages and error messages.
- The title screen and panel logo, now `Bruce Wilcox's AI IGO 3`.
- Mouse driver messages (`AIMOUSE.COM`).

## Good to know

- Saved games use the same format as the Japanese version.
- The message table was enlarged and the settings and file windows were widened so nothing had to be cut short.
- MS-DOS and its drivers are still in Japanese.

## Testing

This game has not been played through every mode and message. Testing was done in the NP2kai emulator and on a physical PC-9821Cu10.

- Checked in NP2kai: Title, menus, settings, 9x9, 13x13 and 19x19 games, passing, scoring, hint, undo, replay, position evaluation, joseki practice, tactics, edit mode, save, load, overwrite, text record, print menu and quit. Saved, restarted and loaded the save.
- Checked on a PC-9821Cu10: Boot, 9x9 game by mouse, saving, full reset and reloading the save.
- Not tested: a printer, the atari announcement and some rarer move comments.

## Apply the patch

1. Start with an untouched copy of `AI Igo 3.hdi` from `AI Igo 3 [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`AI Igo 3 (English).ips`](AI%20Igo%203%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `27d07a52b6a0786fb092504f9eb1b84e10fbb1777af449dac378baf2ce29fe4b` |
| English v1 | `0fec32e903e04a1f6b7dcb386a464b684f091c5de697869c19e53c97f84824ff` |
| Patch | `efaafcd2fae697d5823c48552b7886c32cdb6ac1bac494e71a294fd88eea2446` |
