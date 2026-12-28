# Dawn Patrol: Yoake no Pilot

Rowan Software / Empire Interactive / KSS, 1997 (PC-9821, 256-color PEGC).

![In-flight 3D cockpit with English target banner](Cockpit.png)

![The Fokker Scourge book page and mission briefing in English](Briefing.png)

![Table of Contents in English](Contents.png)

![Select Game Settings page in English](Settings.png)

![Title screen](Title.png)

## What is translated

- **All `880` text entries across `TEXT.BIN`, `BRFMAIN.BIN`, `BRF00.BIN`–`BRF02.BIN`, `MSGTEXT.BIN`, `SETUP.EXE`, and `DP.EXE`:** Complete Table of Contents, Game Settings, historical chapters (*The Dawn of Air Combat*), ace biographies (*The Early Aces*), aircraft cards (*Aircraft of the Era*), *Lives of the Airmen*, dynamic mission briefings (`LSTPARAM.BIN`), debriefings, all `77` in-flight cockpit banner messages (with recalculated 2-byte X/Y column positions for 3-character numeric bearings and distances), hardware `SETUP.EXE`, and DOS startup/exit messages.
- **Engine-level English word-wrapper (`DP.EXE`):** Repurposed the unused Shift-JIS lead-byte and kinsoku line-break checks in both the 16 px book/mission renderer (`seg 0x3935`) and matching hotspot hit-test layout engine (`seg 0x5e74`) so English paragraphs break cleanly at spaces and red clickable links stay aligned.
- All `.LBM` title art, book frames, maps, aircraft cards, and cockpit instruments were already in English.

## Good to know

- **Controls:** Press `ESC` to skip the title screen into `Page 1: Contents`. Use `Left`/`Right` arrows to turn pages, `Tab` to cycle red links, and `Space`/`Enter` (or mouse click) to select. From a mission briefing, press `a` (Allied) or `c` (Central Powers) to fly; in the cockpit, Arrow keys steer/bank, `Space` fires, `P` pauses, and `F10` opens the flight menu (`End Mission`).
- **Saving & quitting:** Choose `Yes` at `"Do you want to record the mission results?"` to save to `A:\DAWN\SAVEGAME\NEWPLAY.SAV` (`11,076` bytes). Select `Close the Book -> Yes` on Page 1 to exit cleanly to DOS.
- **Memory & real-hardware notes:** Requires a PC-9821 with 256-color PEGC support and 13 MB extended memory (`VEM486.EXE` + `VEMEMM.SYS` EMS).
  - **CanBe / non-86 real hardware:** The disk ships configured for an NEC PC-9801-86 sound board (`DAWN\PATROL.CFG` offset `0x02` = `02 05`). On a CanBe PC-9821 (such as a PC-9821Cu10), it stops with `"Error Sound function cannot be used."` unless changed to CanBe sound via `SETUP` (or `02 06` at offset `0x02` of `PATROL.CFG`).
  - **Real mouse pointer bounds:** On a physical PC-98 mouse (including under MS-DOS), the original `DP.EXE` stops the cursor short of the right and bottom edges. Patching `DP.EXE` at file offsets `0x4AD97` and `0x4ADF4` (`75 14` → `75 00`) and `0x4ADA5` and `0x4AE02` (`76 0A` → `EB 0A`) removes the clamp (not applied in this patch, which keeps the original executable's mouse logic).

## Testing

Later campaign missions, Flight Replay, remaining pilots/aces, and engine sound on real hardware were not played through. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title, Contents, Select Game Settings, *The Dawn of Air Combat*, *The Early Aces*, *Aircraft of the Era*, *Lives of the Airmen* (`David Jones`), live 3D cockpit flight (`Space` gun rounds, `P` pause, `F10 -> End Mission`), debriefing & save (`NEWPLAY.SAV`), cold-reboot reload (`Active` status + exact debriefing), `SETUP.EXE`, clean `Close the Book` exit, and PC-9801-86 FM/PCM audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI, with in-memory CanBe/mouse launcher workarounds): career mission flown with gun sounds and matching title music, result saved, full reset, pilot restored as `Active`, and `Close the Book` exit.

## Apply the patch

1. Start with an untouched copy of `Dawn Patrol - Yoake no Pilot.hdi` from `Dawn Patrol - Yoake no Pilot [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Dawn Patrol - Yoake no Pilot (English).bps`](Dawn%20Patrol%20-%20Yoake%20no%20Pilot%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (21,415,936 bytes) | `209fc07e61238de0a8347e9b5be0876808565432d726b96f360554ae87a1efd6` |
| English | `e72a7d1688a375593fea2041469dc3482932c9d213e11189506617f995a2d680` |
| Patch | `9681eff48bac14f984993a978028ac1208b0ed5f5d3750b880af0fef26a34b0a` |
