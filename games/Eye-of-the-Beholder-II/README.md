# AD&D Eye of the Beholder II: The Legend of Darkmoon

Westwood / SSI. Japanese version by Capcom, 1993.

![A conversation in English](Dialogue.png)

![Character creation](Creation.png)

![Title screen](Title.png)

## What is translated

- Introduction, story scenes, dungeon messages, hints and the ending.
- Character creation, camp, items, combat, spells, settings, save and load.

## Good to know

- This translates the Japanese text. It is not the script of the American MS-DOS version, so wording and some hints differ.
- Works with saves from the Japanese version.
- Importing a party from the first game was not tested with a real save.

## Testing

This game has not been played from start to finish. Testing was done in the NP2kai emulator.

- Checked: Introduction, character creation, forest, catacombs, temple, conversations, combat, spells, resting, inventory, the final fight, ending and credits. All 122 story texts were shown in the game.
- Saved, restarted and loaded the save.
- Later scenes were reached by moving the party there directly.

## Apply the patch

1. Start with an untouched copy of `AD&D Eye of the Beholder II - The Legend of Darkmoon.hdi` from `AD&D Eye of the Beholder II - The Legend of Darkmoon [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`AD&D Eye of the Beholder II - The Legend of Darkmoon (English).ips`](AD%26D%20Eye%20of%20the%20Beholder%20II%20-%20The%20Legend%20of%20Darkmoon%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `69e13f932a4a78e4b9572c6c32a88ca6b74bf5ace12942eff59877e5382aab61` |
| English v1 | `ee99e240b4127a435336f7a15112c8a07e7e94a6760aa60535d4ded2469e32ca` |
| Patch | `a4bf6f8edeb41662f9b132526195267ebc46bf068230aa77a49e114bd37e9ed1` |
