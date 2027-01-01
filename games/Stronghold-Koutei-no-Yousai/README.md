# Stronghold – Koutei no Yousai

Ving, 1994 · PC-98 · English v2

![The Training realm and its leaders](Training.png)

![The building list and Market description](Buildings.png)

![Combat instructions in the help menu](Help.png)

## What is translated

The 838 translated entries cover the opening, menus, rules, leader and unit information, buildings, combat messages, story, endings, help pages, townspeople and DOS prompts. The game keeps its original Latin fonts and kana input.

Version 2 translates Housing and Lightning Bolt, separates sentences that ran together on the leader and building screens, and fixes clipped menu choices and help text.

## Good to know

**Extra change.** The original game and v1 can stop at a black screen on machines without the PC-9801-86 sampler. Version 2 adds Windows Sound System support to the effects driver. Leave Sound FX set to PC-9801-86 for either chip. The original 86 playback path remains available.

For a quick start, press Esc during the opening, choose New Game and Training, then click Start Game. The lower-left triangle on the map returns to the options.

Keep your played image safe. To transfer v1 saves, copy `SAVE.*` and `SAVES.TXT` from `STRONG\STRONG.SAV` into the same folder on a writable copy of the patched image.

## Testing

In NP2kai, v2 started with both the PC-9801-86 and PC-9801-118 sound boards. Music and effects played together in Training. A saved game loaded in a new emulator process.

On a PC-9821Cu10, the opening and menus worked. A farm upgrade survived a save, full restart and reload. Quit Game returned to the library. Microphone recordings of the music, village and leader screen matched the emulator at normal speed.

Testing did not cover a full campaign. Battles, other worlds, endings and `STSETUP.COM` were not tested on the Cu10. Rare messages and small animation frames have limited coverage.

## Apply the patch

Extract the HDI from `Stronghold - Koutei no Yousai [HD].zip`. Check the original hash below. Apply [the English v2 IPS](Stronghold%20-%20Koutei%20no%20Yousai%20%28English%29.ips) to a fresh copy and check the resulting hash. The floppy and demo releases are incompatible.

## SHA-256

| File | SHA-256 |
| --- | --- |
| Original HDI | e9890493011a346e48c8514229dc46547d4c87d95bd6ac013a973a6a2234435c |
| English HDI | 21ef781cd629ea3e80c876c6fa377758e504488dc99bec0d6b3615507dfe91e8 |
| IPS | 95ad02e4bf1d07fa6019497ac779c45fc6f1aab97ad38350ea948d282e6f431a |
