# 2601: The Rise and Fall of the Imperial Task Force

Japanese title: 2601 - Teikoku Kidoubutai no Koubou. Nexus Interact, 1994.

![An operation briefing in English](Briefing.png)

![Ship information for the Kongo](ShipInformation.png)

![Title screen](Title.png)

## What is translated

- Opening, menus, briefings, battle screens, reports, all four endings and the credits.
- Text in the artwork, and the ship, aircraft, base and event data.

## Good to know

- Fixes a timer fault, a crash in the Ships Sunk list and a black screen after Continue. All three are in the Japanese hard-disk image.

## Testing

This game has not been played from start to finish. Testing was done in the NP2kai emulator.

- Checked: Startup, opening, planning screens, battle map, flight deck, air attack, fleet defence, reports and endings.
- Saved, restarted and loaded the save. This was done in both phases of the game.
- Creating a user disk with a real floppy was not tested, and not every ship, aircraft and base record was seen on screen.

## Apply the patch

1. Start with an untouched copy of `2601 - Teikoku Kidoubutai no Koubou.hdi` from `2601 - Teikoku Kidoubutai no Koubou [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`2601 - Teikoku Kidoubutai no Koubou (English).ips`](2601%20-%20Teikoku%20Kidoubutai%20no%20Koubou%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `9f3e6c71e91ca530656a5cb7f36f530f42143f60b75de9ef75f8196ee7d397e6` |
| English v1 | `f88ecc249f13c3f661639666431ce29993051ed4f7dfdcf26be079d76d253dc6` |
| Patch | `2f1882a1f3a8f5e175b0061307c53182bddcd33f31c218ddefc8dab26540de71` |
