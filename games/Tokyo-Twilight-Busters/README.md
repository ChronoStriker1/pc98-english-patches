# Tokyo Twilight Busters

Japanese title: Tokyo Twilight Busters - Kindan no Ikenie Teito Jigoku-hen. Wolf Team / Telenet Japan, 1995 (PC-9801 / PC-9821).

![Prologue dialogue in English](Dialogue.png)

![Character status and biography screen in English](Status.png)

![Real-time exploration in Solitary Cell](Exploration.png)

![Title screen in English](Title.png)

## What is translated

- All 78 scenario scripts (`15,129` dialogue, narration, and newspaper entries), all `4,710` real-time room examination messages, all `3,198` room/hotspot labels, Tokyo district descriptions, items, skills, character profiles and biographies, scrolling prologues/interludes, all 7 ending epilogues (converted to an upward horizontal English scroller), and the staff roll.
- Native half-width 8x16 ASCII rendering with lookahead word-boundary wrapping, plus expanded room-message buffers and paragraph-aligned seeking in `RTM.BIN` for scripts past 64 KiB.
- 68 UI and cinema graphics: title subtitle ribbon (`-- Forbidden Sacrifice: Hell in the Capital --`), opening staff and character intro cards, all 13 chapter title cards, watch weather badges, map pin, `ITEM STORAGE`, Game Over poem, and closing producer card.

## Good to know

- **Memory & sound:** Boot with 13 MB extended memory and a PC-9801-86 sound board (uses 4 EMS pages for PCM effects). At the startup prompt, choose `Do not use MIDI` for PC-9801-86 FM + PCM audio.
- **Controls (mouse-driven):** Left Click moves in exploration rooms; Right Click an object for actions (`Look`, `Search`, `Break`, etc.); Right Click a character portrait for Status/Backpack; Left Click the top location banner for the System Menu (`SAVE Game`, `LOAD Game`, `Quit Game`, settings). Hold Left Click to fast-forward scrolling narration.
- **Virgin disk:** The patched image ships with all four save slots empty.

## Testing

Chapters 1–10 beyond the Prologue, the Tokyo overworld map, live combat, endings, and MIDI module output were not tested in live play. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: startup MIDI prompt, disclaimer, opening staff and character intro cards, title screen, Startup Menu, Prologue scrolling narration, dialogue wrapping, `-- Prologue --` card, `Solitary Cell` exploration and object examination, Yuki Kusanagi Status & Biography, System Menu, Save Slot I, Quit to `A:\TBS>`, cold-reboot `LOAD Game` Slot I restoring exact room state, and FM/PCM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): booted through the opening into the Prologue, saved to Slot I, returned cleanly to the launcher, rebooted across a full reset, and reloaded Slot I back to the saved scene.

## Apply the patch

1. Start with an untouched copy of `Tokyo Twilight Busters.hdi` from `Tokyo Twilight Busters [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Tokyo Twilight Busters (English).bps`](Tokyo%20Twilight%20Busters%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `fc852c938d47518476ab6c8557d5709ab70e0cad07668c4cdd7957b42fd592e4` |
| English v1 | `255acbd38b256c87cd16abce5b76cfc93357465bdda6ca7723b7b42fade2392b` |
| Patch | `f00fb5cfa6fabb70bcc19f936ea5837ce0c69729f6d45bcbf0621f075e2fb93c` |
