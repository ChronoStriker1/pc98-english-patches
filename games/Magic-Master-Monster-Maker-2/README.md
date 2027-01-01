# Magic Master - Monster Maker 2 (PC-98) · English v2

## What changed in v2

Saved games of v1 work with v2.

- **Healer's card:** "Healing Power" and "Full Recovery" were printed over each other. The card now says "Healing" and "Full".
- **Treasure messages:** "Obtained the treasured sword Excalibur." and "The treasure chest was empty." ran over the edge of their window. They are shorter now. Item names no longer leave a gap before "obtained."
- **Quotation marks:** 39 lines of narration began with a quotation mark that never closed. They have none now. McNeil's letter opens each page with one and closes on its last page.

## What is translated

This machine-assisted translation covers 732 distinct entries at 825 locations, including the three campaigns, combat messages, character and unit names, menus, item descriptions, system prompts and character epilogues. It also translates punctuation-only reactions outside the bank. The patch updates 215 graphics, including portrait names, character selection, title variants and ending artwork.

The game uses the PC-98 character ROM for English. Long speeches continue in the same speaker's window. Epilogues wrap at 32 columns and use a single dark pass on the parchment. Combat class labels use text in place of the original Japanese tiles. The original music, sound driver, boot scripts and nine campaign saves are preserved.

## Good to know

Use a writable copy of the HDI. Click through the title, select New Game and left-click to advance dialogue. On the map, right-click for the System Menu. Choose End Turn to let the enemy act. Choose Save and a slot to save. On the next boot, select the same character and Data number. Replacing a played image will discard its saves. To keep them, copy the files DATA0?.MM2 in MM2\ED, MM2\EN and MM2\ME to the new image.

Quit Game returns to the title without a question, and the program never ends. Switch off or reset the computer there. After loading, the map may center on a different location. Sound effects are part of the music, so BGM Off silences them too. The original game does all of this as well.

The standalone Japanese hard drive installer is outside the installed game path. Original filenames, unused tiles and internal map annotations remain. The [GSDB entry](https://gsdb.f5.si/index.php?id=26518) lists the 1993 PC-98 release without an explicit age rating or adult marker.

## Testing

In NP2kai, the original and v1 reached Edmond’s opening, combat and the System Menu. Both saved to Data 3 and loaded after a cold boot. In v2, the healer’s card and treasure messages fit their windows, and Edmond’s save loaded in a fresh emulator session. The Japanese game also loaded that save.

On a PC-9821Cu10, v2 reached Edmond’s and Media’s openings. The test covered the healer’s card, three enemy turns and an attack by Roland. After a full restart, loading Data 3 restored every unit to its saved position. A microphone picked up the title and map music and the combat effects.

This was not a full playthrough. The Cu10 test did not cover Ende’s campaign, most cards, later battles or the endings.

## Apply the patch

Extract `Magic Master - Monster Maker 2.hdi` from `Magic Master - Monster Maker 2 [HD].zip`. Check the original hash below, then apply [the v2 IPS patch](Magic%20Master%20-%20Monster%20Maker%202%20(English).ips) to a copy. Check the English hash before playing.

## SHA-256

| File | SHA-256 |
| --- | --- |
| Original HDI | e8f2173cca83d7a7c690fa0d6f815b68afbc9bbbfe2a1b8fce4913c0774bddc1 |
| English HDI | 093cecdf1a3d8f6b3e95791e86d5782f0de2acbcd06d45c7295f8fc5fb21395e |
| IPS | f869c1ed2141408515a101b744e2a3fc4f97df08130ae9201d71bdd313e13677 |
