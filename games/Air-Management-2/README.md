# Air Management II: Become King of the Skies

Japanese title: Air Management 2 - Koukuuou o Mezase. Koei, 1993.

![A city screen in English](City.png)

![Aircraft list](Aircraft.png)

![Title screen](Title.png)

## What is translated

- The whole game: menus, reports, advisers, events, endings and saving.
- 89 cities, 53 aircraft, airlines and scenarios, and text in the artwork.

## Good to know

- Needs a mouse.
- Starts by itself. The original image stops at MS-DOS.
- Skips the floppy check and restores a line that the original ending leaves out.
- Choose "400-line analog color display" for a normal color screen.

## Testing

This game has not been played from start to finish. Testing was done in the NP2kai emulator.

- Checked: Opening, new games, routes, slots, aircraft, businesses, campaigns, reports and user disk menus. More than 300 messages were also collected from the demonstration mode in all five scenarios.
- Saved, restarted and loaded the save.
- The victory, defeat and ending screens were reached by changing the program for the test. Some rare messages were checked only as text, and writing a user floppy was not tested.

## Apply the patch

1. Start with an untouched copy of `Air Management 2 - Koukuuou o Mezase.hdi` from `Air Management 2 - Koukuuou o Mezase [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Air Management II (English).ips`](Air%20Management%20II%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `c4abc5b32186cd30a5eae2a57ea2f9415b521d9fcfcd2349de38b3ae8b4709aa` |
| English v1 | `f4019b7cc82a68f7871289a407d4c4e6cd69eba9b7dc8c9641161453f145e787` |
| Patch | `e09b9f9e908459810b3f080e9f1ef486da2091779a2a4aa9cb9969e2ce52dae6` |
