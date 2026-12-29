# F-14 Fleet Defender

MicroProse, 1995 (PC-9821, 256-color PEGC).

![Mission 1 briefing in English](Briefing.png)

![Mission 1 status preview in English](Status.png)

![3D carrier cockpit with English RIO callout](Cockpit.png)

![Mission Summary debriefing in English](Debriefing.png)

![Squadron roster restored after cold reboot with 1 sortie recorded](Reloaded.png)

![Title screen](Title.png)

## What is translated

- **All `693` audited strings plus `11` unextracted strings across `MPS\F14\F.EXE`, `MPS\F14\F14.EXE`, `MPS\F14\SETUP.EXE`, `MPS\F14\CAMS.F14`, `MPS\F14\CAMS.EAS`, and all `12` campaign/training files (`C1.CMP`–`C12.CMP`):** Campaign summaries, mission status previews, multi-page mission briefings (preserving `$a`/`$c` yellow victory-condition highlights and 48-column wrapping), debriefing events, mission summaries, awards/promotions, radio and HUD callouts, and the `SETUP.EXE` sound utility.
- **Campaign shell engine fixes (`MPS\F14\F.EXE`):** Relocated longer English strings into a 3,072-byte startup string pool (`DGROUP:0xf400..0xffff`, `98` pointer updates); patched the 2-sentence Mission Status preview scanner (`0x12B69`) from Japanese periods (`。`) to ASCII sentence endings so English previews fit cleanly; fixed inline medal+promotion joins and 7-byte `"carrier"`/`"airbase"` swaps; tightened Mission Summary lines so objectives stay single-line.
- **3D simulator callout cleanup (`MPS\F14\F14.EXE`):** Cleaned all `102` bilingual `English (Japanese)` radio/HUD callouts and `13` Japanese suffixes back to English and relocated all `17` pure-Japanese strings in-place. All title art, cockpit instruments, patches, and buttons were already natively English and are preserved untouched.

## Good to know

- **Controls:** Menu hotkeys (highlighted red letters) or mouse clicks navigate every screen. In flight: flight stick or keyboard, `F` for flare, `C` for chaff, `B` for speed brake, and `Esc` for In-Flight Options (`R` Resume, `A` Abort, `X` Exit to DOS).
- **Abort vs. Exit to DOS:** Choose **Abort** in flight to view the mission debriefing and advance the campaign to the next mission. Choosing **Exit to DOS** skips the debriefing.
- **Sound:** Digitized speech and PCM effects require the PCM portion of a PC-9801-86 sound board. Machines without 86-board PCM (such as the PC-9821Cu10) play FM music and FM effects cleanly.
- **NP2kai PEGC overlay quirk:** Returning directly from `F14.EXE` into `F.EXE` after a flight can show PEGC overlay artifacts in NP2kai (this is an NP2kai emulator bug that also happens on the untouched Japanese HDI under MS-DOS). Real PC-9821Cu10 hardware displays the debriefing screen cleanly without artifacts.
- **Memory & patch format:** Requires 256-color PEGC support and EMS (`VEM486.EXE` + `VEMEMM.SYS`). Distributed as a BPS patch because the 20 MB HDI allocates expanded campaign briefing clusters past the 16 MB IPS offset limit.

## Testing

Four of the twelve campaigns were not started on the PC-9821Cu10, and no full campaign was played through to completion; physical joystick/mouse/keyboard and MPU-PC98II MIDI modes were also not tested. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title menu, Hall of Fame, Squadron pilot creation (`Chrono`), Campaign Summary, Difficulty, Mission 1 Status & Briefing, Arming, 3D carrier cockpit (flare & speed brake), In-Flight Options, `SETUP.EXE`, cold-reboot Mission Debriefing & Mission Summary, Mission 2 Status, persisted Squadron reload (`SORTIES: 1`, `Active`), airborne Scramble 3D combat, and bit-exact `PC-9801-86` opening audio parity.
- Checked on a PC-9821Cu10 (using the exact files of the released HDI): opening with music, title, campaign screen, pilot rename, briefing, carrier cockpit in correct colors, flare and speed brake with sound, Abort -> clean debriefing -> campaign advanced to Mission 2, Scramble dogfight, completed carrier landing in the Oceana *Carrier Landing* training mission (takeoff, circuit, 3-wire arrestment, 4.0 landing rating, debriefing, map, and squadron roster showing 1 sortie), both exit paths (`Exit to DOS`, `Quit`), and campaign persistence after a full reset.

## Apply the patch

1. Start with an untouched copy of `F-14 Fleet Defender.hdi` from `F-14 Fleet Defender [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`F-14 Fleet Defender (English).bps`](F-14%20Fleet%20Defender%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `460af05c6114dc019184ca1a3dc89a23f87c01adbf0763eefd573c2628bfda5e` |
| English | `8d6d8999bc3f806f6a812d7b2b4df7e8a86dc55f46cdf3a1101e04e247e9d00d` |
| Patch | `5b7085e718d2d882e9a2da72f2d87143fd18d2afeeb58e4aefb54ade7560f785` |
