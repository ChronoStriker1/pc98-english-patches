# Life & Death

The Software Toolworks / Arrow Micro-Techs / Ving, 1991 (PC-9801).

![Appendectomy operating room with word-wrapped commentary in English](OperatingRoom.png)

![Patient chart and diagnosis orders in English](Chart.png)

![Medical school orientation blackboard in English](MedicalSchool.png)

![Hospital reception hallway in English](Hallway.png)

![Title screen](Title.png)

## What is translated

- `LND\HOSPITAL.LND`: all 294 string-pool entries (reception greetings, Sign-In Sheet, Medical School orientation and malpractice lectures, Hospital Policies, Staff Room roster and biographies, patient symptoms, exam feedback, diagnosis/order clipboard, phone directory, graduation certificate, and exit prompts) plus all 29 Pascal strings (Sign-In/Honor Roll headers, difficulty labels, full 6-line medical disclaimer with `NOTICE` header, and runtime errors), rebuilt into an appended Turbo Pascal segment.
- `LND\SURGERY1.LND` (Appendectomy) and `LND\SURGERY2.LND` (Aortic Aneurysm): all 933 surgical string-pool entries plus runtime error strings rebuilt into appended segments.
- Engine-level English typography and layout fixes across all 3 modules: replaced the Japanese character-level line wrapper with a word-boundary x86 word-wrapper, shifted Patient Chart column 2 checkboxes/hitboxes left by 18 pixels so `Refer to Specialist` clears the `Sign` box, and adjusted the exit disclaimer left margin.
- Original title logo, hallway door signs, and operating room monitor/drawer labels were already English.

## Good to know

- Controls: mouse (`QMOUSE -z`) for clipboards, doors, intercom, patient chart, abdominal palpation, and surgical instruments; keyboard to enter your doctor name, `ESC` to leave rooms/clipboards, and `y`/`n` at the exit door.
- Doctor profiles (`LND\LND_SURG.DAT`) are written to disk when you leave the hospital through the `EXIT` door, confirm `y`, and dismiss the exit disclaimer screen (shipped with no test saves).
- Optional floppy installer utilities (`SYSCOPY.EXE`, `LNDHD.BAT`, `LNDRAM.BAT`), MS-DOS 6.20, and `VEM486.EXE` remain in Japanese.

## Testing

A full appendectomy or aortic aneurysm operation was not played to completion. Testing was done in the NP2kai emulator and on a PC-9821Cu10.

- Checked in NP2kai: title screen, reception hallway, Sign-In Sheet registration, Medical School orientation blackboard, Intercom Hospital Policies, Staff Room roster, Honor Roll, patient room, Patient Chart alignment and signing, abdominal palpation, `EXIT` confirmation, framed `NOTICE` disclaimer, saving `LND_SURG.DAT`, cold-restart sign-in reload, and entering `SURGERY1.LND` operating room.
- Checked on a PC-9821Cu10: started, played, saved, rebooted across a full reset, and reloaded the saved doctor profile. Sound was not confirmed on the Cu10 (volume was down).
- Not tested in live play: completing a full appendectomy or aortic aneurysm surgery (`SURGERY2.LND`), phone directory calls, staff biographies, X-ray/ultrasound results, remedial lectures, `Confirm Deletion`, or populated Honor Roll.

## Apply the patch

1. Start with an untouched copy of `Life & Death.hdi` from `Life & Death [HD].zip`.
2. Check that its SHA-256 matches the original below.
3. Apply [`Life & Death (English).ips`](Life%20%26%20Death%20%28English%29.ips) with [Flips](https://github.com/Alcaro/Flips) or another IPS patcher.
4. Check the result against the English SHA-256.

| File | SHA-256 |
|---|---|
| Original (10,479,616 bytes) | `a61b394c2b05b18a01bfa514d2bdef5405354168e3efd1fd1397a478d72b555a` |
| English | `22243726057a9c7e71fac6f2cc79da1c6c5e314fdab99d5ee8ade9cb5779b8ae` |
| Patch | `a8289ad561c6f83f9a2bf1d4b77e83c2b2f281074d6eed9ecbec5531809398aa` |
