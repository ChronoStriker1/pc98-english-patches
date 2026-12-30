# Castles II: Siege & Conquest

Quicksilver Software / Interplay Productions / Victor Entertainment, Inc., 1993 (PC-9801 / PC-9821 — *Castles II: Bretagne Touitsu Senki*).

![Territory map HUD with English Admin, Military, Politics, and house relation panels](Map.png)

![Admin Stockpile and Black Market panel in English](Stockpile.png)

![Neutral territory dialog with clear spacing before the Attack button](Territory.png)

![Council Report dialog with localized lord rankings](Council.png)

![Castle Builder with localized DESIGN ON/OFF and bottom toolbar](CastleBuilder.png)

![Title screen with localized War for Brittany subtitle](Title.png)

## What is translated

- **Main executable, English word-wrapping engine, and UI geometry (`CASTLES2/C2MAIN.EXE`):**
  - Unpacks Microsoft EXEPACK, relocates `DGROUP` to open an overflow string pool above the near heap (`DS:FA00h`), and localizes all UI, battle, task, status, difficulty, save/load, and error strings (including `" Done"`, `" Halted"`, `"Neutral"`, and `"Disk error!"`).
  - Installs a live word-boundary wrapping hook (72-character line width, mapping `{`/`}` quote markers to ASCII `"` and preserving spaces at exact 72-character joins) and adjusts dialog rectangles and task bar alignment so every button, task label, and status field fits cleanly inside its frame.
- **Complete narrative, advisor, diplomacy, and event script bank (`CASTLES2/DATA/LIB.CLU`):**
  - Translates all `3,187` event, advisor, council, envoy, siege, rebellion, trade, and papal script strings across all `196` `LIB.CLU` pages with updated page header lengths, remapped string pointers, updated EOF sentinels, seamless continuation wrapping, unified *Brittany* realm naming, and multi-choice questions sized to fit cleanly inside the 8-line dialog window.
- **Launcher, intro/ending binaries, documentation, and sprite graphics (`CASTLES2.COM`, `INTRO.EXE`, `ENDING.EXE`, `README.DOC`, `TITLE.DAT`, `OPEN.DAT`, `END.DAT`, `LOST.DAT`, `ICONS.LZ`):**
  - Translates DOS/runtime messages, `README.DOC`, title subtitle (`~ War for Brittany ~`), Main Menu buttons (`New Game` / `Continue`), all `9` opening cutscene slides, all `13` victory ending slides, the defeat slide, and HUD/castle-builder sprites using the game's own `16x24` serif font.

## Good to know

- **Hard-disk floppy reminder:** A 1-byte fix (`0x1400b`) suppresses the redundant Day-2 floppy insert reminder when playing from hard disk.
- **Controls:** Full mouse-driven interface (`Admin`, `Military`, `Politics`, `OPTION`, `PAUSE`, territory shields, task dialogs, and Castle Builder). Click **OPTION -> File** to save/load across Slots 1–6, and **OPTION -> Exit -> OK** to unload `F.COM` and exit cleanly to MS-DOS.
- **Sound driver exit message:** The bundled resident PC-98 sound driver (`F.COM`) is preserved untouched and prints its brief Japanese unload line upon exiting to MS-DOS.

## Testing

The siege weapon window did not open with the saves at hand (checked by field width only), and the Pope's gift, failed attack message, and five minor script edits passed structure checks without being triggered live on screen. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: boot, title, opening, campaign setup, Admin/Military/Politics/Options/Castle Builder windows, Neutral territory display, all shortened multi-choice questions, won manual battle, cancelled task (`Attack Halted`), cold-reboot save reload (direct boot and under MS-DOS), all three endings, `PC-9801-86` FM/OPNA audio parity against the original image, and full `LIB.CLU` structure + 9,848-wrap simulation.
- Checked on a PC-9821Cu10 (using the exact released v3 HDI): title music tempo, loading a save, arrival question, manual battle fought and won with full battle status and victory messages, completed castle notification (`"Your Majesty, the castle in Rouen is complete."`), `"Attack Done"`, `"Attack Halted"`, corrected task and button labels, new save loaded after a full restart, and `OPTION -> Exit`.

## Apply the patch

1. Start with an untouched copy of `Castles II - Bretagne Touitsu Senki.hdi` from `Castles II - Bretagne Touitsu Senki [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Castles II - Bretagne Touitsu Senki (English).ips`](Castles%20II%20-%20Bretagne%20Touitsu%20Senki%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `7d6b8ccdb1038f8d4e5116fa7e68a097cef939c78bdf54b6fc53a3af57f49c03` |
| English | `133b8518f38cf534123ab77d533e257346778d16170653f305a4a2f1cb4d458b` |
| Patch | `6cc7c99471f4a4645ef0a2e477f12e55fd8e0e34be027d39e221dc7ff3369700` |
