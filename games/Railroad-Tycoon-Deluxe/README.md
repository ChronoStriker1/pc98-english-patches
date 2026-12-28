# Sid Meier's Railroad Tycoon Deluxe

MicroProse / MPS Labs, 1994 (PC-9801 / PC-9821).

![Balance Sheet financial report in English](BalanceSheet.png)

![Station screen with localized DEPOT building sign in English](Depot.png)

![Train Orders and consist screen in English](TrainOrders.png)

![Locomotive identification check in English](LocomotiveQuiz.png)

![Title screen and start menu in English](Title.png)

## What is translated

- **Main game (`RTD/RRT.EXE`):** All `614` audited menu, dialog, financial report (Balance Sheet, Income Statement, Train Income Report, Stock Analysis, Accomplishments, Efficiency Report, History, Retirement Bonus), Broker, Train Orders, station/facility, and RailNews Weekly strings plus `26` fullwidth punctuation/digit strings; restored white top-menu hotkeys and bold panel buttons; shifted Balance Sheet numeric columns `+45` px and Reality Level percentage X-coordinates; updated Save/Load drive-letter editing to 1-byte ASCII (`Drive A:`).
- **Regional terrain tables (`RTD/*.DTE`):** All `6` regional terrain files (`AFRICA`, `EUROPE`, `EUSA`, `NAMER`, `SAMER`, `WUSA`).
- **Station & facility building artwork (`RTD/*STATION.SPC`):** All `14` Japanese building signs across North America, Europe, Africa, and South America localized in-place into matching pixel art (`DEPOT`, `TERMINAL`, `POST OFFICE`, `COLD STORAGE`, `GOODS STORAGE`, `STORAGE`).
- **Utilities & scripts:** `SETUP.EXE`, `README.EXE` (both screens), `RINSTALL.EXE`, `INSTALL.BAT`, and `BATCH.COM`.

## Locomotive identification (copy protection)

The original MicroProse locomotive identification check is kept intact. On new game or load, identify the shown locomotive from this table (answering wrong limits your railroad to 2 trains):

| # | Locomotive | Type | Distinguishing Visual Features |
|---:|---|---|---|
| 1 | **Norris** | 4-2-0 Steam | Small early red/yellow boiler, tall black chimney, open back, short black 4-wheel tender |
| 2 | **American** | 4-4-0 Steam | Classic Wild West red & gold, big flared balloon smokestack, red cab & cowcatcher, 2 large red drivers |
| 3 | **Mogul** | 2-6-0 Steam | All-black/gray steam engine with **`25`** painted on tender, 3 medium gray drivers |
| 4 | **Ten-Wheeler** | 4-6-0 Steam | Bright green boiler/cab/tender, 3 large **red** drivers, small red cowcatcher |
| 5 | **Consolidation** | 2-8-0 Steam | Bright green boiler/tender with red chassis stripe, **4** gray/black drivers, yellow domes |
| 6 | **Pacific** | 4-6-2 Steam | Long heavy black/gray steam, tall square gray tender, **3** large drivers + trailing wheel, 2 blue cab windows |
| 7 | **Mikado** | 2-8-2 Steam | Long heavy black/gray steam, **4** drivers + trailing wheel, sloped/rounded black tender |
| 8 | **F3A-Series** | Diesel | Streamlined **blue & silver/yellow** rounded bulldog-nose diesel, no tender |
| 9 | **EMD GP Diesel** | Diesel | **Red** boxy hood-unit diesel with red/white diagonal hazard stripes on nose, no tender |
| 10 | **Planet** | 2-2-0 Steam | Tiny all-gray/silver early British engine, tall thin chimney, open cab, 1 large gray driver |
| 11 | **Patentee** | 2-2-2 Steam | Small **green & red** early British engine, open cab, tall thin chimney, 1 large red driver, short green/red tender |
| 12 | **Iron Duke** | 4-2-2 Steam | Bright **green & yellow** British engine, **1 giant red driving wheel**, yellow wheel arch, open cab, 6-wheel tender |
| 13 | **DX Goods** | 0-6-0 Steam | Medium **all-black/gray** British engine, open cab (no roof), 3 medium gray wheels, gray 6-wheel tender |
| 14 | **Stirling** | 4-2-2 Steam | Bright **green** British engine, **1 giant green/red driving wheel**, enclosed green cab with round window |
| 15 | **Webb Compound** | 2-2-2-0 Steam | Sleek **black & red** British engine with silver boiler stripe, 2 large black/red drivers |
| 16 | **Crocodile** | Electric | Distinct **red** articulated Swiss electric with low sloped noses at both ends, central cab, pantographs |
| 17 | **Class E18** | Electric | Streamlined **dark blue/black & white** German electric, 4 large spoked drivers, twin pantographs |
| 18 | **RE Class 6/6** | Electric | Long **bright green** boxy Swiss electric with 3 white side windows and 3 bogies (6 axles) |

## Good to know

- **Controls:** Full mouse support plus keyboard shortcuts: `G`/`D`/`R`/`B`/`A` menus, `F1`–`F4` map views, `F5`–`F10` reports/build/broker/elevation, `Tab` cycle trains, **`GRPH` (`Alt`) + Numpad `1`–`9`** to lay track in 8 directions on the Detail Map, and **`GRPH` + `Q`** to quit cleanly to DOS.
- **Saving:** `Game -> Save game` (defaults to `Drive A:`, 4 slots writing `RTD\RR0.SVE`..`RR3.SVE` and `RR0.SMP`..`RR3.SMP`).
- **Sound & hardware tempo:** Pre-configured for Yamaha FM (`YSOUND.RR`, PC-9801-86 / 26K; run `SETUP` for Beep or Roland). On a 70 Hz PC-9821 monitor (such as a PC-9821Cu10), the game's refresh-paced opening music runs ~24% faster than in 56 Hz emulation (same as the original Japanese game).
- **Known minor text flaw:** On the Route Map (`Station stop 2 - change`), the `"Remove Station"` button is 1 character wider than its box, causing its final `"n"` to appear at the left edge of the screen.

## Testing

The other 5 regional maps, multi-decade campaigns, stock takeovers/broker trading, rival AI wars, `RINSTALL.EXE`, and Roland MIDI were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: intro, title, Eastern USA setup, Reality Levels, RailNews Weekly, locomotive identification check, railroad rename (`Chrono RR`), track laying, Depot construction (localized `DEPOT` sign), buying/dispatching a train (`2-4-0 John Bull`), Balance Sheet, Income Statement, Train Income Report, save to `Drive A:` Slot 1, `GRPH`+`Q` exit, cold-reboot reload, `README.EXE`/`SETUP.EXE`, and bit-exact PC-9801-86 FM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): new game, locomotive check, track laying, two stations, passenger train running over the line, save, `GRPH`+`Q` exit, and reload after a full reset.

## Apply the patch

1. Start with an untouched copy of `Railroad Tycoon Deluxe.hdi` from `Railroad Tycoon Deluxe [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Railroad Tycoon Deluxe (English).ips`](Railroad%20Tycoon%20Deluxe%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `ad2bfa4068f8d83c462accede7ff2ca999b865eda43cf5e39bd5db8adde75f23` |
| English | `34c662ce3fff92e6ea81bfd19febad05ec468215bfe2e1b6e59caa794d5808f2` |
| Patch | `e321bc2da72875feb61f1271ba483d27ff451b9ed9a7f10e6abad13e5f6c2140` |
