# Microsoft Space Simulator

BAO Ltd. / Microsoft Corporation, 1995 (PC-9801 / PC-9821). Japanese title: *Microsoft Space Simulator: 42-oku Kounen no Fantasy*.

![Earth orbit cockpit view with widened English top menu bar](Cockpit.png)

![Deep-space 3D sky labels in English over Mauna Kea Observatory](SkyLabels.png)

![Star catalog selecting North Star (Polaris) with English notes](StarCatalog.png)

![Rebuilt Space Flight Orbit Speeds reference table](OrbitSpeeds.png)

![Apollo 17 Mission briefing in English](Apollo17Mission.png)

![Microsoft Space Simulator Version 1.0 splash screen](Title.png)

## What is translated

- All `2,925` active banked text entries across `3,567` locations (`659` files) plus `34` unbanked UI/dialog strings across `SPACESIM.EXE` (unpacked from `LZ91`), `CONSTELL.BIN`, `.MSL` mission/demo scripts (`DEMO.MSL`, `LUNARM.MSL`, `SHUTTLEM.MSL`), `.DLG` briefings, `SETUPNEC.OVL`, `GMC.COM`, and celestial object catalogs (`590` object info fields synchronized across files).
- All `19` deep-space 3D sky labels in `SPACESIM\SPRITEMG.BIN` (shown when **Mode → Preferences → Labels** is enabled), with BAO 3D bytecode skip offsets rebuilt cleanly (`Horsehead Nebula`, `Veil Nebula`, `Small Magellanic Cloud`, `Globular Cluster NGC104`, `Omega Centauri Cluster`, `Orion Nebula`, `Crab Nebula`, `Dumbbell Nebula`, `Helix Nebula`, `Spiral Galaxy M33`, `Rosette Nebula`, `Keyhole Nebula`, `Lagoon Nebula`, `North America Nebula`, `Andromeda Galaxy`, `Pleiades`, `Large Magellanic Cloud`, `Whirlpool Galaxy M51`, `Galactic Core`).
- UI and table adjustments in `SPACESIM.EXE`: widened all 5 top menu bar items (`Mode(O)`, `Flight(F)`, `Location(L)`, `Window(W)`, `Help(H)`) and shifted dropdown anchors, rebuilt the Orbit Speeds Planets/Moons table, and preserved original English splash/cockpit artwork.

## Good to know

- **Extra fixes in `AUTOEXEC.BAT` (v2):**
  - Loads NEC's `A:\DOS\MOUSE.COM` (`LH /L:2 MOUSE`) instead of `QMOUSE -z` so the mouse pointer reaches the full `400`-line height of the bottom instrument panel.
  - Starts the game through `SS1` instead of `SPACESIM` directly so `SS1.EXE` loads `SS1NEC.EXE` for live FM music and sound (matching `SPACESIM\AUTOEXEC.ORG`).
- **Requirements:** Needs at least 512 KB of expanded memory (`VEM486.EXE` + `VEMEMM.SYS`).
- Uses BPS format because the hard-disk image is 20 MB (over the 16 MB IPS limit). MS-DOS and its drivers remain in Japanese.

## Testing

Not every mission or celestial body was visited. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai (PC-9801-118 sound): title splash, cockpit, widened top menu bar and all 5 dropdowns, Observatory mode, dual `1st 3D` + `Map`, Help/Orbit Speeds tables, `DEMO.MSL`, `Apollo 17 Mission`, **Mode → Preferences → Labels** showing translated `SPRITEMG.BIN` sky labels, mouse reach to the bottom panel (`y = 392+` toggling `Control(N)`), live `SS1NEC.EXE` FM audio, saving a situation (`chrono.stn`) at `North Star (Polaris)`, quitting to DOS, and cold-reboot reload.
- Checked on a PC-9821Cu10: started through its own MS-DOS and `VEM486`, verified full mouse reach to the bottom edge, saved a situation at the Andromeda Galaxy, rebooted across a full reset, and reloaded it cleanly; `SS1` FM music played `CHOPIN7.MDI` at exact file tempo.
- Not tested on the Cu10: all 19 sky labels individually, or sound effects separately.

## Apply the patch

1. Start with an untouched copy of `Microsoft Space Simulator - 42-oku Kounen no Fantasy.hdi` from `Microsoft Space Simulator - 42-oku Kounen no Fantasy [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Microsoft Space Simulator (English).bps`](Microsoft%20Space%20Simulator%20%28English%29.bps) with [Flips](https://github.com/Alcaro/Flips) or another BPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (20,955,136 bytes) | `05d2524e1afa0cdff99f0e3a45956bb8c77cb9c10ef67c30ae06c9d3c49ae564` |
| English (v2) | `017174375cf04a3731f94a12fb6d7aea7097ae7be43239f19bed69049634fa95` |
| Patch | `9737f11dfb47b04c696f9ffe7891b621c908aeef0ade6f7a738317e04b5ceedf` |
