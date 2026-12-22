# Juushin Rogus

Random House / C.MOS, 1987.

![The command screen in English](Gameplay.png)

![Title screen](Title.png)

## What is translated

- The introduction, ending, all dialogue and mission messages.
- Commands, the parameter editor, help and error messages.

## Good to know

- Loads a driver that the original hard-disk image leaves out. This restores the battle backgrounds and terrain radar.

## Testing

This game has not been played from start to finish. Testing was done in the NP2kai emulator.

- Checked: Title, introduction, load menu, strategy map, mission messages and an action battle.
- Saved, restarted and loaded the save.
- Later missions and the ending were not played.

## Apply the patch

1. Start with an untouched copy of `Juushin Rogus.hdi` from `Juushin Rogus [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Juushin Rogus (English).ips`](Juushin%20Rogus%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `a350b1f0c498c80bb312a0241130101c52f5d47f103517e3a748a7f3a74627d3` |
| English v1 | `0c2f57880da0ad753fd86efa6df47a1a4d775665eeaa58eb2ffc9053536c1a8d` |
| Patch | `3326f37c0c83b5e72a3addeae6f62aff25b2d440cdf8164390d827db8f792651` |
