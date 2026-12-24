# Kremlin Twilight: Espionage Hen

Witty Wolf, 1994.

![Operation briefing in English](Briefing.png)

![Redrawn newspaper page in English](Newspaper.png)

![Game result panel in English](Result.png)

![Title screen](Title.png)

A backgammon-style board game with spies on the Kremlin wall, wrapped in a short spy story. "Hen" means "chapter". The story shows a bleeding, dying woman and contains insults, as in the original.

## What is translated

- All dialogue: the woman, the doorman, the boss and the escort officer.
- Both briefing pages, the Spy Club and Lucky Spy letters, and all nine help pages.
- The board messages, the result panel, its buttons and the exit screen.
- Seven pictures with drawn Japanese were redrawn: both newspaper pages, the letter and four opening captions.
- The messages of the loader (`WW.EXE`), the installer (`WWSETUP.EXE`) and the music driver (`FMP3.COM`).

Dialogue is centered in its box and documents are rewrapped for English; nothing was shortened to fit. The Russian words in the art and the doorman's odd Russian greetings are part of the original.

## Good to know

- A mouse is required. The disk loads `HIMEM.SYS` and uses up to 3,008 KB of XMS memory.
- At the start, type a name (letters show as capitals) and press `Return`. New players see the opening story first; returning players go straight in. To leave the letter, click `O.K.` in its P.S.
- Press `Esc` during a match for the top icon bar (exit, music, sound, bullet icon and help `?`).
- The game saves each player's name, score and visit count automatically; matches in progress cannot be saved.
- The exit screen asks you to remove the floppy disk, as in the original. On this hard-disk image, press any key to restart.
- The story points to a sequel, *Kremlin Twilight: Grechka Hen*, with a password translated here as `the dead man's` (not tested in that game).
- MS-DOS, its drivers and extra DOS tools on the original disk remain in Japanese.

## Testing

No match was won by normal play. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: full new-player flow from title through story, briefings, board, menu, all nine help pages, auto-played complete matches (lost), result panel, exit screen, and cold-restart player reload (visit count incrementing from 1 to 2). Win messages and the Spy Club / Lucky Spy letters were verified via memory edits. All 30 game texts, 42 tool/driver messages, 155 dialogue lines, 4 documents and 9 help pages were read back from the patched image.
- Checked on a PC-9821Cu10: saved, cold-reset and reloaded cleanly.
- Not tested: MIDI music, installation from floppy disks, or winning a full match by normal play.

## Apply the patch

1. Start with an untouched copy of `Kremlin Twilight - Espionage Hen.hdi` from `Kremlin Twilight - Espionage Hen [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Kremlin Twilight - Espionage Hen (English).ips`](Kremlin%20Twilight%20-%20Espionage%20Hen%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `b5345acbc34b6fb77779214ee20cf812588ba4730b6b44df6b3b99dbff8fd19c` |
| English | `655c6eae7927e523f9675eca5912b93eb373f771d392e6df244c51ac51d7303f` |
| Patch | `5145730c72fd06e9c6d3364595506d209998b1ffd5b94fb78786c9f6eb3e28db` |
