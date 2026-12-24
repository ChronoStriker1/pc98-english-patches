# Alaskan Malamute G.C.

PC-9801 / PC-9821.

![First tee on the Beginner Course in English](Gameplay.png)

![Club selection list and descriptions in English](Clubs.png)

![Completed 18-hole scorecard in English](Scorecard.png)

![Repaired Professional Course Hole 3 in English](Course.png)

![Title screen with redrawn English lettering](Title.png)

## What is translated

- Opening narration, poem and title lettering (drawn with the Liberation fonts under SIL Open Font License 1.1).
- All menus, windows, questions, messages, settings and notices.
- Descriptions for all 30 golf clubs.
- Scorecard, records, training results and post-training remarks.
- `Continue`, saved-game and replay lists (widened to show full words instead of one-letter codes).
- Ending screen caption, plus disk, memory and start-up error messages.

Original English typos (`GLIP`, `FOOK`, `BOGIE`) are corrected to `GRIP`, `HOOK`, and `BOGEY`.

## Other changes

The original hard-disk image has damaged data on the Professional course: Hole 3 crashes with `integer divide by 0` and Hole 4 renders as an empty field. This patch repairs `HOLE03.SLD` and `HOLE04.SLD` using clean data from the floppy release (`Data disk [Alt 1]`); all other hole files are untouched.

## Good to know

- Played entirely with the mouse (left-click selects, right-click goes back; `Space` or click skips the opening).
- `End Play` in `System Settings` saves a round in progress, and `Continue` resumes it (continuing removes the entry from the saved-round list, matching the original).
- `Replay Data Select` counts years from 1900 (showing 2026 as `126`), matching the original.
- Closing the `Continue` list can briefly leave short dashes on the green background until the next large window opens (more visible in English due to the wider window).
- Four default members remain with original data (`Player 1`–`Player 4`); no test saves remain on the patched disk.
- MS-DOS and its drivers remain in Japanese.

## Testing

Testing was done in the NP2kai emulator and on a PC-9821Cu10. Sound was not confirmed on physical hardware (room noise prevented microphone verification).

- Checked in NP2kai: full opening, all menus, member registration (`Chrono`), club list, settings, a complete 18-hole Beginner round played by mouse to the ending without memory edits, Hole 1 of Match Play and Tournament, both training modes, replays, and cold-restart reload verifying the member, settings, saved round, replay and both record lists persisted. Repaired Professional Holes 3, 4 and 18 were verified via hole-number edits; all 256 texts were read back from the finished disk.
- Checked on a PC-9821Cu10: direct boot without MS-DOS, opening, menus, member registration, playing Hole 1 in 4 strokes through the scorecard to Hole 2's tee, saving a round in Slot 1 and reloading it with member and settings intact after a full reset, and clean exit.
- Not tested: playing through the Professional course on either platform, sound on physical hardware, or rare disk/memory errors and unused settings help strings on screen (readback-checked only).

## Apply the patch

1. Start with an untouched copy of `Alaskan Malamute G.C..hdi` from `Alaskan Malamute G.C. [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Alaskan Malamute G.C. (English).ips`](Alaskan%20Malamute%20G.C.%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `2d9b20ea7074a6e18d0e49a75660a08d4cfc5031b43a9ec08ac05321b93533fe` |
| English | `0480140db9120d91a9b4a250998c91b127328c07ccf924561d00f041b694cde0` |
| Patch | `327c776e8ef0bba15f33ce03fc9f4214de725fa0a17d11930167feb495991ffd` |
