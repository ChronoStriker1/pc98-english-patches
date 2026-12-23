# Oozumou Kao Basho

Bit Town / Kao Corporation, 1992 (*Grand Sumo: Kao Tournament*).

![A sumo bout in English](Gameplay.png)

![English ring-name entry](NameEntry.png)

![Title screen in English](Title.png)

## What is translated

- Every menu, window, message, rank, move, wrestler name and tournament result.
- Title screen, staff roll, newspaper page and both ending pictures, redrawn in the original colors.
- Ring-name entry replaced with English letters (supports both keyboard typing and grid selection).
- Messages in `SYSCOPY.EXE`.

Wrestler names use a custom English brush font matching the look of the original calligraphy, and body text uses proportional half-width letters.

## Good to know

- Player 1 (East): `W`/`A`/`D`/`X` move, tap `Shift` to build strength, `Ctrl` for a move. Player 2 (West): keypad `8`/`4`/`6`/`2`, `↓`, `←`.
- Press `HELP` on the pre-bout card between matches to open the menu (`Continue the Match`, `Save Data`, `Quit Game`). `Esc` pauses a bout.
- Leaving the ring name blank assigns default names (`Great King Kikumaru` / `Cannon Kenji`).
- MS-DOS and its drivers remain in Japanese.

## Testing

Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, keyboard and grid name entry, default names, a full 20-day one-player tournament, a full 20-day watched tournament, pausing, saving on Day 1 and Day 3 and cold-restart reloading; promotion, retirement, Final Day, Autumn Tournament, two-player victory and the 20-win ending verified via test copies.
- Checked on a PC-9821Cu10: saved, cold-reset and reloaded with tournament day and record restored.
- Joysticks and six of the ten move names were not seen on screen directly.

## Apply the patch

1. Start with an untouched copy of `Oozumou Kao Basho.hdi` from `Oozumou Kao Basho [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Oozumou Kao Basho (English).ips`](Oozumou%20Kao%20Basho%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `852f26bb8673a3f6db6403c24d50abc8a729580b58109467937eba70d7ff8cb5` |
| English v1 | `0e161b4fa2781788ebc0d8726b8877a8d645685d383d31df7bf0cda339e31cda` |
| Patch | `92b679742ed14c4efc969f4da60be4e6f968a8a76a7bcd553f389fc9e8734c30` |
