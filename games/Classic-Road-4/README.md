# Classic Road 4

Progress Corp. / Victor Entertainment, 1996 (PC-9801 / PC-9821).

![Televised race with side-by-side English commentary](Broadcast.png)

![Televised race commentary ticker in English](Commentary.png)

![Race meet entries table in English](Entries.png)

![Owner office and stable roster in English](Stable.png)

![Localized title screen](Title.png)

## What is translated

- **Text & proportional font (`ROAD.COM`, `ENGLISH.FNT`, `CR4H.EXE`, `CR4R.EXE`, `CR4F.EXE`, `ANC.DAT`):** `8,574` translated rows across owner/stable management, race entries, betting slips, live race commentary, news, calendars, trainers, farms, and taverns, rendered with a custom proportional English font loaded into XMS by `ROAD.COM`.
- **Race commentary fixes (v2):** Single-byte `0x00` termination in `CR4R.EXE` and `CR4F.EXE` so odd-length horse names terminate cleanly in side-by-side (`2 abreast!`, `3 abreast!`) commentary calls; commentary line-break marker switched from `rr` to `0x1F 0x1F` so names containing `r` are never split; punctuation (`:`, `;`, `&`, `[`, `]`) routed through `ENGLISH.FNT`.
- **Graphics:** Localized title screen, race banners, course maps, betting boards, and illustrated race-form guide.

## Good to know

- **Controls:** Press Return to advance the opening and title, then use the **mouse** for region selection and all owner/race menus (`PGMS.COM` / `QMOUSE`). Left Click selects; Right Click backs out of office and betting views. On the name screen, choose `Latin` to enter an English owner name (Japanese palettes remain available).
- **Track & slip codes:** Read vertical track codes top-to-bottom (`NAK` Nakayama, `TOK` Tokyo, `FUK` Fukushima, `NII` Niigata, `SAP` Sapporo, `KYO` Kyoto, `HAN` Hanshin, `CHU` Chukyo, `KOK` Kokura, `HAK` Hakodate). `Pair` = quinella; `10k` = 10,000 yen; `T`/`D` = turf/dirt.
- **Saves & free space:** Choose `System -> Save` from the weekend menu, then `System -> Suspend` to exit cleanly to DOS. A full save (`CR4/SAVE1.DAT`) takes `940,692` bytes out of `1,384,448` bytes free on the disk image, leaving space for **one** full career save (`442,368` bytes remaining) — keep separate disk copies if you want multiple careers.
- **Memory & sound:** Boots MS-DOS 6.20 with `VEM486.EXE /U`, `QMOUSE -z`, `PGMS.COM`, and `FPC26.COM` for PC-9801-86 / 26K FM audio (13 MB extended memory recommended).

## Testing

Trainer and tipster careers, additional players, horse purchase, breeding, training, overseas races, later seasons, and endings were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: opening, title, region/owner setup (`CHRONO`), stable office, race entries, regular and wheel/box betting slips, televised races (`3 abreast!` and `Wide:` commentary with odd-length and `r`-ending names cleanly terminated), results, saving, `Suspend`, cold-reboot `Continue`, calendar/trainers/farm/tavern, and FM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released v2 HDI): televised race through its result table (verified on the real screen via camera with clean horse names in commentary), save/reload compatibility, and audio.

## Apply the patch

1. Start with an untouched copy of `Classic Road 4.hdi` from `Classic Road 4 [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Classic Road 4 (English).bps`](Classic%20Road%204%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `3e338bd58f11713e987c5e0682d00b1bbd769c6b830f54789141b6b761205fef` |
| English v2 | `b59eaa1db30a601bf461fa99fa3527cfe703e028a6a585600d4de620dbf6b526` |
| Patch | `425d0e51bf029adfb7a7ebe7b01a176c0f9bd9babc4a966eae1d213c809c0dd4` |
