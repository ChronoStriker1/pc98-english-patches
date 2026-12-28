# Last Guardian 2: Seal of the Underworld

Japanese title: Last Guardian 2 - Meikai no Fuuin. studio INFERNO / ANJIN, 1995 (PC-9801 / PC-9821).

![Battle speech bubble in English](Battle.png)

![Story dialogue in English](Dialogue.png)

![World map camp screen in English](Camp.png)

![Character status screen in English](Status.png)

![Title screen in English](Title.png)

## What is translated

- All story events, camp talks, random battle conversations (`RNDEVE.MES`, with the 154-entry start-offset table in `LG2BAT.BIN` dynamically remapped), character profiles, unit names, items, and all 22 battle spells.
- Sound Select, Title menu, Camp menus, Settings, Save/Load slots, Stage title and victory banners, Battle HUD, Status screen, and Spell List.
- All 5 world-map wooden country plaques (`Tsaimen`, `Finam`, `Kundala`, `Atessa`, `Elzi`), title subtitle (`Seal of the Underworld`), status compass dials (`Day`/`Eve`/`Night`/`Morn`, `Fire`/`Earth`/`Water`/`Bolt`), and stage banners.

## Good to know

- **Controls:** Mouse-driven (Left Click confirms/selects/advances, Right Click cancels/skips splash). Press `ESC` during story scenes for the skip prompt. Arrow keys move the cursor when `Keyboard: On` is set in Settings.
- **Sound:** Boot opens `Sound Select` for BGM (`PC-9801-26K`, `PC-9801-86`, `MIDI GS Standard`, or `Do not use`) and PCM (`PC-9801-86`, `PC-9801-26K PSG`, `BEEP`, or `Do not use`). Uses `NAX.COM` internally and unloads it on `Exit`.
- **Virgin disk:** The patched image ships with all 10 save slots empty.

## Testing

Later stages (Stages 2–23), endings, unlockable Music Room / Stage Select / Gallery, and MIDI GS mode were not tested. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: Sound Select, title, Event 1 dialogue and `ESC` skip prompt, Camp world map, character profiles, Settings, Camp Save Slot 1 and Battle Save Slot 2, Stage 1 title/victory banners, live Stage 1 battle with random between-turn talk bubbles, Status and Spell List, cold-reboot `Continue -> Load` restoring exact Camp state, clean `Exit` to `A:\LG2>`, and FM/PCM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): Sound Select, title, new game, scene skip, and Camp with mouse and live music; saved in Camp, rebooted across a full reset, and reloaded back to Camp; played three turns of the first battle with verified battle speech bubbles; exited cleanly back to the launcher.

## Apply the patch

1. Start with an untouched copy of `Last Guardian 2.hdi` from `Last Guardian 2 [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Last Guardian 2 (English).bps`](Last%20Guardian%202%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `65915f8bf6d8d1d580a8e700da43c9216a2bface74bdb18f75e6cd287e8e7e27` |
| English v2 | `8f9fe739c70b63c793ca02cf0f93354d8a4a9b4479e7cbdea015d006e57c8c86` |
| Patch | `9212341cdd603569239980cc123dc67da8008bc4be8e336f4584551b23977c18` |
