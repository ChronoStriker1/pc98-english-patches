# Laser Squad

Target Games (PC-98 Japanese release).

![Trooper statistics in English](Stats.png)

![Turn screen](Gameplay.png)

![Title screen](Title.png)

## What is translated

- Names of all map objects and items across all five scenarios (198 entries).
- All game messages: arms selection, deployment, action points, credits, ammunition, turns, victory, and load/save errors.
- The eight trooper statistics.
- Both title pictures (`SPACE MARINES` in place of the Japanese subtitle, and furigana removed).
- Messages in `HDINST.BAT` and `FDINST.BAT`.

The Japanese version already had English briefings, equipment screens and trooper names; those keep their original wording.

## Good to know

- Play with a mouse. The disk starts by itself and needs no floppy disk.
- Saved games from the Japanese version work and display English names.
- Long item names are kept as whole words rather than hyphenated.
- MS-DOS, its startup messages and the tools on the disk remain in Japanese.

## Testing

No scenario has been played from start to finish. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: all five briefings, arms screens, maps, deployment, statistics, item list, scanner, scenario 1 movement, turn end, save and cold-restart reload; all map object names, victory screens and most warnings verified on test copies.
- Checked on a PC-9821Cu10: saved (slot 2), cold-reset and reloaded cleanly.
- Full scenarios and the floppy installers were not played through.

## Apply the patch

1. Start with an untouched copy of `Laser Squad.hdi` from `Laser Squad [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Laser Squad (English).ips`](Laser%20Squad%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `121a04c5e711aa2245b9dc0a0a89d01c4eebb79cbe8798c4a69291cd540ab02a` |
| English v1 | `30bdbece3712be20b9268e2677c50e12b3ce77aadefc2a7921e0cccc1a6d52e1` |
| Patch | `e6c26da4f153938a33da260409dcfda074b56fd415efa9cfe220a9b2827b2663` |
