# Ultima VIII: Pagan

Electronic Arts Victor / Origin Systems, 1995 (PC-9801 / PC-9821).

![Conversation with Devon on Tenebrae dock in restored proportional medieval font](Dialogue.png)

![Avatar paperdoll and status window in English](Status.png)

![Opening Guardian cutscene with English subtitles](Intro.png)

![PAGAN Ultima VIII diary and main menu book in English](Menu.png)

![Title screen](Title.png)

## What is translated

- `ULTIMA8/USECODE/JUSECODE.FLX`: All 516 Usecode class objects (`10,528` string slots) rebuilt with full Usecode bytecode parsing and jump/call offset relocation, keeping every object within the 64 KiB Usecode limit.
- `ULTIMA8/STATIC/EINTRO.SKF`: All 5 opening Guardian cutscene subtitles translated and balanced for centered display.
- `ULTIMA8/U8.EXE`: All DGROUP menus, copy-protection prompts and 28 spell/school names, diary prompts, options, and error dialogs; restored Origin's native proportional medieval bitmap fonts (`U8FONTS.FLX`), restored word-boundary line wrapping in NPC dialogue/barks/books, and patched intro subtitle line breaking for English sentences.
- `ULTIMA8/INSTALL.EXE`, `ULTIMA8/U8QA98.EXE`, and `ULTIMA8/U8QA.PAR`: Complete DOS installer and built-in 42-topic Q&A hint viewer (`U8QA98`).
- Original graphics (`U8GUMPS.FLX`) and medieval bitmap fonts (`U8FONTS.FLX`) already shipped in English.

## Good to know

- **Hardware / Emulator:** Boot with **13 MB extended memory** and the stock `CONFIG.SYS` (no `HIMEM.SYS` or `VEM486`; Borland 16-bit DPMI manages extended memory via `INT 15h` directly). Use a **PC-9801-86** sound board in NP2kai (under NP2kai's 118-board emulation with the CanBe `PCMCB.DLL` driver, digital sound can stutter; real PC-9821 hardware plays it cleanly).
- **Controls:** Mouse + keyboard (`ESC` opens the diary/options book, double-click the Avatar for paperdoll/status, `s` toggles HP/MP bar, `b` opens backpack, `1`–`6` select book menu items).
- **Copy protection:** On startup, the game asks for the mantra initials of a spell from the manual (case-insensitive):
  - **Necromancy:** Mask of Death `QC`, Call Quake `KVYP`, Death Speak `KWC`, Rock Flesh `RSY`, Summon Dead `KCX`, Create Golem `IOYX`, Resurrection `VAC`, Grant Peace `IVC`.
  - **Theurgy:** Healing Touch `IM`, Aerial Servant `KOX`, Reveal `OL`, Restoration `VIM`, Fade from Sight `QAL`, Air Walk `VHP`, Hear Truth `AQL`, Intervention `ISAJ`.
  - **Sorcery:** Extinguish `AF`, Ignite `IF`, Flash `FP`, Flame Bolt `IOF`, Endure Heat `SF`, Fire Shield `IFAP`, Armor of Flames `VSF`, Create Fire `IFY`, Explosion `VOF`, Summon Daemon `KFCX`, Banish Daemon `AFCX`, Conflagration `KVFCX`.

## Testing

Playthrough beyond Tenebrae dock (dungeons, spellcasting, combat, endgame) and `INSTALL.EXE` disk partitioning were not tested. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: boot, copy-protection prompt, full opening cutscene with English subtitles, character naming, Tenebrae dock and Devon dialogue, Avatar paperdoll/status, Main Menu/Options/Credits, Write Diary save, cold-reboot Read Diary reload, clean exit to `A:\ULTIMA8>`, `U8QA98` hint viewer, and FM/PCM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): opening with live music and English speech, diary entry saved, full reset, and reload of the saved game.

## Apply the patch

1. Start with an untouched copy of `Ultima VIII - Pagan.hdi` from `Ultima VIII - Pagan [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Ultima VIII - Pagan (English).bps`](Ultima%20VIII%20-%20Pagan%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (62,951,424 bytes) | `c67e565fcb14876ed613456cddfe70f2c49807628444899059a91feb1d6ca9c9` |
| English | `f9243d19652a36259062cfe9805780677db792bd9deef5aaee7df4e0fdac5c00` |
| Patch | `79b82e2261030ef1a431f90a39149bba432c9379f6cc8290584e194910a55fea` |
