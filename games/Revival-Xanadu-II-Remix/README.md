# Revival Xanadu II Remix

Falcom, 1995.

![Opening story in English](Opening.png)

![Title screen](Title.png)

## What is translated

- The opening story, title, ending and credits.
- The startup menu and error messages. The game itself was already in English.

## Good to know

- Made for the FD version, installed as a hard-disk image. It does not fit the CD version.
- Skips the check for the original floppy.

## Testing

This game has not been played from start to finish. Testing was done in the NP2kai emulator.

- Checked: Startup menus, opening, title, character naming, training grounds, the first level, and the ending and credits, which were started directly.
- Saved, restarted and loaded the save.
- Later levels were not played.

## Apply the patch

1. Start with an untouched copy of `Revival Xanadu II Remix (FD version).hdi` from `Revival Xanadu II Remix (FD version) [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Revival Xanadu II Remix (English).ips`](Revival%20Xanadu%20II%20Remix%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `22ecc266291952f63da7566715eaa56b025bf07d048352efd7d8598c35628a85` |
| English v1 | `70d05a8b4bc01547d5d8d6fce6cd5c54ef850dedae570cac7fd3870bce783801` |
| Patch | `cf46718cef48d4689122f43d7d877f5320afdfdbe9f0aa81b639e033896a3785` |
