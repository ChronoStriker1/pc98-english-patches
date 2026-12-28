# Quiz Chiryaku no Hasha: Sangokushi Kitan

Capcom, 1992 (PC-9801 / PC-9821).

![Two-player Three Kingdoms trivia battle in English](Quiz.png)

![Guan Yu marching out to battle in English](GuanYu.png)

![Single-player trivia battle with Guan Yu in English](Battle.png)

![Two-player QUOTA CLEAR! banner in English](QuotaClear.png)

![Two-player ACCURACY result panels in English](Accuracy.png)

![Localized title screen](Title.png)

## What is translated

- **All `13,374` unique game strings:** Complete trivia database (`MONDAI.BIN`, `26` genres / `3,036` questions with 4 choices each; intentional kanji-reading/kanji-writing trivia preserves distinguishing kanji where required), all `188` warlords and `36` provinces (`224/224` pure ASCII English, including `Guan Yu` in v3), campaign/event/ploy scripts (`SANGOKU.EXE`, `SELECT.BIN`, `GENRE.BIN`, `TARGET.BIN`, `QUIZ.BIN`), opening/ending narrations (`OPENING.BIN`, `ENDING.BIN`), attract-mode warlord bios (`K_DEMO.BIN`), ESC pause menu, and DOS messages (`SSGAME.COM`, `CSHELL.COM`).
- **Custom re-entrant proportional English text engine (`sangoku_en.asm`):** 18px proportional English font + 13px compact 2-line mode for long choices, expanded `512`-byte quiz buffer, hybrid `FONT24.FNT` passthrough for inline symbols/kanji trivia, and full per-coroutine stack preservation across cooperative yields so 1P and 2P simultaneous typing and rapid answers work without collision.
- **Localized graphics:** Title screen (`QUIZ / MASTER OF WITS / THREE KINGDOMS`), attract-mode mini logo, quiz headers/badges (`GOAL PTS`, `RIGHT`, `WRONG`, `CORRECT!`, `Just a moment!`, `QUIZ 1`–`9`, `ONLY 5 LEFT`, `QUOTA`, `QUOTA CLEAR!`, `ACCURACY`, `2-OPT`, `3-OPT`), and map icons (`INT`, `WAR`, `AL`).

## Good to know

- **Controls (keyboard only — no mouse support):**
  - **1P:** `Space` (or `F5`) to start/confirm; `1`–`4` (also `Z`/`X`/`C`/`V` or `F1`–`F4`) for choices and map selection.
  - **2P:** `Enter` to join; `F6`–`F9` (or Numpad `1`–`4` / `5`–`9`) for choices.
  - **Pause / Quit:** `Esc` opens `Continue Game` / `Quit Game` (`Space` toggles, `Enter` confirms, `Esc` resumes). `Quit Game` cleanly unloads `MUSDRV.COM` and returns to `A:\QCHIRYAK>`.
- **No disk saves:** Pure read-only arcade conversion — performs zero disk writes (`RANKING.BIN` is read-only; scores stay in RAM for the session).
- **Memory & sound:** Boots MS-DOS with `VEM486.EXE /U`, then `SSGAME.COM` loads `MUSDRV.COM` for PC-9801-86 / YM2608 FM audio (13 MB extended memory recommended).

## Testing

Full unification endings, rare mid-campaign random events/ploys, and high-score name entry were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, attract `RANKING`, warlord select (Liu Bei & Lu Bu), AD 200 Spring map, 1P Battle 1 (`QUOTA CLEAR!`, `ACCURACY`), Turn 2 Guan Yu march-out and battle card, 2P mid-typing join on Three Kingdoms trivia (`4. Guan Yu`) with rapid-answer stress testing, side-by-side 1P/2P `ACCURACY` panels, territory conquest, `Esc` pause/resume/`Quit Game`, read-only disk behavior, and FM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released v3 HDI): 2-player play, first battle through `QUOTA CLEAR!` and `ACCURACY` panels, followed by `"This time, Guan Yu will march out!"` and `"Guan Yu"` on his nameplate.

## Apply the patch

1. Start with an untouched copy of `Quiz Chiryaku no Hasha - Sangokushi Kitan.hdi` from `Quiz Chiryaku no Hasha - Sangokushi Kitan [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Quiz Chiryaku no Hasha - Sangokushi Kitan (English).ips`](Quiz%20Chiryaku%20no%20Hasha%20-%20Sangokushi%20Kitan%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `f7a2abe687a1a10831d0b5bd450b58d1f396fbb5fa56cb3c74d3996963c4f867` |
| English v3 | `c371f3dfe690c136d4eace196f373d01fb95f98eb3c26d4eb4fb5f2f4abdc18d` |
| Patch | `b09f124eadb01409ff6c413b99fcf57d05db8498159ce00a9eb99fae4f153a81` |
