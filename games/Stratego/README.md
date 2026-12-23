# Stratego

Cross Media Soft (PC-98 Japanese release).

![A battle on the board in English](Gameplay.png)

![Game menu in English](Menu.png)

![Title screen in English](Title.png)

## What is translated

- All menus, prompts, messages and warnings.
- Full names of all 12 pieces across all five piece sets (60 piece names) using a custom narrow font so long names fit without truncation.
- All 13 sample setup names.
- The title logo and the `RANK`, `TURN` and `CAMPAIGN` signs on all five boards.

## Good to know

- Play with a mouse. Right-click opens menus; `Close Menu` closes one menu at a time.
- Use `File` → `Use a Sample Setup` to deploy all pieces at once, or save custom games (`.STA`) and setups from the `File` menu.
- `STRATEGO.EXE` is uncompressed by the patch and uses about 3 KB more memory than the original.
- MS-DOS, its startup messages and the tools on the disk remain in Japanese.

## Testing

No full match or campaign was played from start to finish. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: all 60 piece names, all 13 setups, all menus and rule toggles, all five boards, battle, rescue, campaign victory, `GAME OVER`, custom setup save, game save and cold-restart reload.
- Checked on a PC-9821Cu10: saved, cold-reset and reloaded cleanly.
- Three disk error messages were read back from the finished disk but not triggered on screen.

## Apply the patch

1. Start with an untouched copy of `Stratego.hdi` from `Stratego [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Stratego (English).ips`](Stratego%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `6e968b02ae35ee02ef3676a199bdc30607b6d86cecf4c9f9ff269eed69211799` |
| English v1 | `b5398a4665be4fd4c24a3827346935f64fbe991793700f9919c486568f927b14` |
| Patch | `8d48733c4127b08510ae74c81afcbfcf8404fb05ac823afe514411df848a1a86` |
