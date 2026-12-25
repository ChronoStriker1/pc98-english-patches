# 16-color Pata Pata Anime Tsukuuru

LOGiN SOFT / Pegasus Japan, 1994 (PC-9801).

![Main menu and Playback Setup dialog in English](Setup.png)

![Sample animation playback with redrawn English sign](Playback.png)

![Animation editor screen in English](Editor.png)

![Color picker dialog in English](Color.png)

![Redrawn main menu screen](Title.png)

## What is translated

- Main menu (`ANIME16\AMENU16.EXE`, `AMENU16.GRA`, `AMENU16.ALL`): redrawn title logo (`16-Color Pata Pata Anime Tsukuuru`), toolbar buttons, table headers, 7 dialog buttons, all menu dialogs and widened `- Playback Setup -` window, playback-method labels, and Borland C runtime errors.
- Animation editor (`ANIME16\ATOOL16.EXE`, `ATOOL16.ALL`): all editor windows (`Edit Screen`, `16-color mode`, `2-color mode`, `- Color -`, `- Recolor -`, `- Animation Setup -`, `- BGM Setup -`, `- Parts -`, `- Side A -`, `- Text Input -`, `- Load -`, `- Save -`, `- Warning -`, `- Exit -`), button labels, `- Side A -` ASCII letter switching, and `- Recolor -` swatch alignment.
- Player, shell, music driver, and samples (`ALOAD16.EXE`, `ASHELL.EXE`, `MUSIC.COM`, `SOUND.DAT`, `AGM01.MML`–`AGM19.MML`, plus redrawn in-animation English captions across `JOSI1.A16`, `JOSI2.A16`, `ARI.A16`, and `TAMA.A16`).

## Good to know

- Controls: mouse-driven interface (`QMOUSE -z`); type filenames in Save/Load dialogs and press `ESC` during `ALOAD16` playback to return to the menu.
- Saves animations as `ANIME16\*.A16` (shipped with no user-created `.A16` or `.TMP` files).
- MS-DOS 6.20, `HIMEM.SYS`, `EMM386.EXE`, and `QMOUSE` remain in Japanese.

## Testing

Not every editor tool was exercised in live play. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: main menu, `- Edit/Setup -`, `- Playback Setup -`, fade-out confirmation, `JOSI2.A16` playback, `ATOOL16` mode select, `Edit Screen`, `- Color -`, `- Recolor -`, `- Animation Setup -`, `- BGM Setup -`, drawing and saving a custom `.A16` animation, and cold-restart playback and reload in the editor.
- Checked on a PC-9821Cu10: started, drew and saved an animation, rebooted across a full reset, loaded the saved animation, and played it back. Sound was not confirmed on the Cu10 (volume was down).
- Not tested in live play: `2-color mode`, `- Parts -` / `- Side A -` / `- Side B -`, Loupe zoom, Palette Blink, `- Text Input -`, `ASHELL.EXE`/`MUSIC.COM` error prompts, and live playback of `JOSI1.A16`, `ARI.A16`, and `TAMA.A16` (decoded frames verified directly from the built image).

## Apply the patch

1. Start with an untouched copy of `LOGiN Disk & Book Series - 16-color Pata Pata Anime Tsukuuru.hdi` from `LOGiN Disk & Book Series - 16-color Pata Pata Anime Tsukuuru [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`16-color Pata Pata Anime Tsukuuru (English).ips`](16-color%20Pata%20Pata%20Anime%20Tsukuuru%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `fad13d35fe70d205d428be1f7c3ce103766aa7de04c6d4164c2f9ffb8da9c100` |
| English | `d80766acbb7997012bf5459485153aefc44ce25a4e3f6d949a94d80b8c8606ad` |
| Patch | `5db13f045dfed807bc62f3bf1e990fd4f3fd684759e8b0e70d8c5f6531a5810a` |
