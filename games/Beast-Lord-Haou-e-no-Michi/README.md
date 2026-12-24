# Beast Lord: Haou e no Michi

Hobby Japan, 1991 (PC-9801).

![Strategic hex map gameplay](Gameplay.png)

![Tactical hex battle](Battle.png)

![World conquest victory message in English](Victory.png)

![Title screen](Title.png)

## What is translated

- All menus, prompts, battle results, world-conquest messages and ending text in `BL.EXE` (longer lines moved to fit cleanly, and the world-conquest message laid out across two lines above the knight portrait).
- The system transfer utility (`SYSTEMON.EXE`).
- Startup and error messages in all four `SYS` drivers.

All graphics, menus and monster icons were already in English or language-independent. MS-DOS 6.20 startup lines remain in Japanese.

## Original-disk fixes included

- **Hard-disk drive fix:** The original hard-disk image still pointed at floppy drive `B:` in three places (default save path, default graphics path, and `b:\pressed0.dat`), so saving silently did nothing without a floppy disk. All three now point to drive `A:`.

## Start-up copy-protection quiz

After the title screen, the game shows a monster portrait and asks `What's name?`. Click its name in capital letters on the on-screen keyboard, then click `CR` (two wrong answers return to DOS). The protection is kept intact; use the reference chart below for all 23 portraits:

![Monster quiz reference guide](Quiz-guide.png)

## Good to know

- Mouse-driven: in yes/no prompts, the left button is Yes and the right button is No.
- Both of your armies must move before `MOVE-END` is accepted.
- There is one Multi save slot (`A:\TITAN.MLT`) and one Campaign slot; the disk keeps the two original pre-existing saves (Multi turn 29, Campaign turn 38).
- The save list displays years since 1900 (2026 shows as `126`), matching the original.

## Testing

No full game or Campaign mode playthrough was completed to its natural end. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, start-up quiz, new game, army setup, movement, recruiting, computer turns, tactical battle with both yes/no prompts, menus, ranking, and cold-restart save/reload. Turn limit, lord conquest, battle results, world conquest and ending screens were verified on altered test copies. All 46 bank texts and driver messages were read back from the patched image.
- Checked on a PC-9821Cu10: start-up quiz, loading the shipped save, army movement, saving, cold-reset and reloading cleanly.
- Not tested: Campaign mode, a full playthrough to natural victory, sound, or driver/file error messages on screen.

## Apply the patch

1. Start with an untouched copy of `Beast Lord - Haou e no Michi.hdi` from `Beast Lord - Haou e no Michi [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Beast Lord - Haou e no Michi (English).ips`](Beast%20Lord%20-%20Haou%20e%20no%20Michi%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `61f9e62416fbc0bcc93aec274b57d6a2aaefea1ac5d750c12b1b03f32c617ee0` |
| English | `f364a8a1cb057fe200ba5dcd464d909fe4b4c169ccfb751951dd694e4e869e04` |
| Patch | `150144f2cb74131a6d5ff7fc65f9c350cacb471fa63bf0c806ff3c01d38d723d` |
