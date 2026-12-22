# Vain Dream II

Glodia, 1992.

![Dialogue in English](Gameplay.png)

![Main menu](Menu.png)

![Title screen](Title.png)

## What is translated

- All story scripts, menus, items, names and stage banners.
- The opening, including its picture text, and error messages.

## Good to know

- **Extra change:** one byte in `GLODIA.EXE`, the program that shows the logo at startup, moves its working memory 4 KB lower. It is there for Relay98, my own private setup for running these games, and is not part of the translation. Nothing else in that program uses the new location, and the game itself is not affected. If something odd happens on your PC-98 or emulator, this might be why, so please [open an issue](https://github.com/ChronoStriker1/pc98-english-patches/issues).

## Testing

This game has not been played from start to finish. Testing was done in the NP2kai emulator.

- Checked: Opening, start menu, first dialogue, stage banners, main menu, status and settings.
- Saved, restarted and loaded the save.
- Later chapters and the ending were not played.

## Apply the patch

1. Start with an untouched copy of `Vain Dream II.hdi` from `Vain Dream II [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Vain Dream II (English).ips`](Vain%20Dream%20II%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `0725a19c3494d0d3ee68d9d9118c32430c85fe1e0f8f750a246e7c367bbf9f5e` |
| English v1 | `dea4a9a0b126ace1ebc80cc085601b28f60779f38640f6804b8095199021b169` |
| Patch | `aa9a09d3c3e7353064c4699ae0c81d357cd807699c501525c71df10fcf9650fb` |
