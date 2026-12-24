# Soko-ban Select 30

Thinking Rabbit / Kao Corporation, 1989.

![Title screen in English](Title.png)

![Stage 1 gameplay](Gameplay.png)

![Stage clear speech bubble in English](Clear.png)

## What is translated

- The `Soko-ban` and `Kao` logos on the title, stage select and ending screens (with wood grain redrawn behind the title).
- All speech bubbles (`Well done. Great job!!`, `Too slow. Do it over!!`, `Hooray!!`), `YES`/`NO` buttons and save-solution prompt.
- Product labels on the boxes, stage-editor labels, disk/memory/format messages, music/mouse driver messages, and monochrome versions of all graphics.

The credits, menus and score window were already in English.

## Good to know

- Click a stage (01–30) to start; move with arrow keys or keypad; right-click for `TRY AGAIN`, `SELECT STAGE`, `TRACE` and `BGM`.
- Your first solution for each stage saves automatically and can be stepped through via `TRACE`.
- Uses conventional memory right up to 640 KB; loaders that stay resident in the last kilobyte below 640 KB can conflict with it.
- MS-DOS and its tools remain in Japanese.

## Testing

Stages 2 to 30 were not solved by hand. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: Stage 1 cleared, solution saved, cold-restarted and replayed via `TRACE`, overwritten with a second solution and reloaded again; ending, monochrome mode and disk/memory messages verified on test copies.
- Checked on a PC-9821Cu10: saved, cold-reset and reloaded cleanly.

## Apply the patch

1. Start with an untouched copy of `Soko-ban Select 30.hdi` from `Soko-ban Select 30 [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Soko-ban Select 30 (English).ips`](Soko-ban%20Select%2030%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `c3ce519c928d296b433678b488214e27d03feb35250eccf459ed3d980c0b890d` |
| English v1 | `69c7676e4198ae9f25d7e57178ef89a2adf751e05c81c74627dec712098149a1` |
| Patch | `f97a38ea512d985369bb46cd15544e763d04ff7f501247f16b91f4f33e6a2f00` |
