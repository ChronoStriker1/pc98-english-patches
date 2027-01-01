# Tokyo Twilight Busters

Japanese title: Tokyo Twilight Busters - Kindan no Ikenie Teito Jigoku-hen. Wolf Team / Telenet Japan, 1995 (PC-9801 / PC-9821).

![Prologue dialogue in English](Dialogue.png)

![Character status and biography screen in English](Status.png)

![Real-time exploration in Solitary Cell](Exploration.png)

![Opening scenario credits in English](Credits.png)

## What is translated

- All 78 scenario scripts (`15,129` dialogue, narration, and newspaper entries), all `4,710` real-time room examination messages, all `3,198` room/hotspot labels, Tokyo district descriptions, items, skills, character profiles and biographies, scrolling prologues/interludes, all 7 ending epilogues (converted to an upward horizontal English scroller), and the staff roll.
- Native half-width 8x16 ASCII rendering with lookahead word-boundary wrapping, plus expanded room-message buffers and paragraph-aligned seeking in `RTM.BIN` for scripts past 64 KiB.
- 92 UI and cinema graphics: title subtitle ribbon (`-- Forbidden Sacrifice: Hell in the Capital --`), opening staff and character intro cards, all 13 chapter title cards, watch weather badges, map pin, `ITEM STORAGE`, Game Over poem, and closing producer card.

## Opening credits in v3

Let the opening play without clicking. The Planning, Scenario, Code and Art cards now show all six staff names in English. The red tiles carry initials. Follow the ivory name blocks in the order they appear, including right to left around the lower-right corner. The lettering keeps the original height and follows the original path around each illustration.

## Good to know

- **Memory & sound:** Boot with 13 MB extended memory and a PC-9801-86 sound board (uses 4 EMS pages for PCM effects). At the startup prompt, choose `Do not use MIDI` for PC-9801-86 FM + PCM audio.
- **Controls (mouse-driven):** Left Click moves in exploration rooms; Right Click an object for actions (`Look`, `Search`, `Break`, etc.); Right Click a character portrait for Status/Backpack; Left Click the top location banner for the System Menu (`SAVE Game`, `LOAD Game`, `Quit Game`, settings). Hold Left Click to fast-forward scrolling narration.
- **Virgin disk:** The patched image ships with all four save slots empty.

## Testing

Chapters 1–10 beyond the Prologue, the Tokyo overworld map, live combat, endings, and MIDI module output were not tested in live play. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- In v3, all four cards were checked in NP2kai and on a PC-9821Cu10. The emulator also passed the transition to the character introduction. Only the opening graphics changed from v1.
- Checked in NP2kai with v1: startup MIDI prompt, disclaimer, opening staff and character intro cards, title screen, Startup Menu, Prologue scrolling narration, dialogue wrapping, `-- Prologue --` card, `Solitary Cell` exploration and object examination, Yuki Kusanagi Status & Biography, System Menu, Save Slot I, Quit to `A:\TBS>`, cold-reboot `LOAD Game` Slot I restoring exact room state, and FM/PCM audio parity.
- Checked on a PC-9821Cu10 with v1: booted through the opening into the Prologue, saved to Slot I, returned cleanly to the launcher, rebooted across a full reset, and reloaded Slot I back to the saved scene.

## Apply the patch

Keep your played disk for its saves. Apply this patch to a fresh copy of the original Japanese disk.

1. Start with an untouched copy of `Tokyo Twilight Busters.hdi` from `Tokyo Twilight Busters [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Tokyo Twilight Busters (English).bps`](Tokyo%20Twilight%20Busters%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `fc852c938d47518476ab6c8557d5709ab70e0cad07668c4cdd7957b42fd592e4` |
| English v3 | `4d1fe093efdea4e9650c82307895afd8587fbead5ce34b42414769593cbece9f` |
| Patch | `08baf338cecd9edf7cd8e617f6e9be19c555c14b8fbc699d4d37630fa3133bcc` |
