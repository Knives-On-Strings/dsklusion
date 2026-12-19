## v0.8.14 — 2026-12-19 — Projects keep your edits, .hfe disks and keyboard lines

### Browser

- **New:** DSKlusion saves `.hfe` disks in place, ready for a Gotek or HxC; a damaged `.hfe` still saves as a copy.
- **New:** Settings → Disks → New disk format chooses `.img` or `.hfe` for new disks and copies.
- **New:** A copy of a damaged disk says so: its name ends "(copy, damaged source)", and the save message gives the number of damaged sectors.
- **Improved:** The disk browser opens at the disk in the drive, or the last disk you used, with its folder open.
- **Improved:** Large libraries rescan faster: hundreds of copies of one disk rescan in under a second instead of over two, and each new disk is read once instead of twice.
- **Fixed:** The disk scan's progress bar counts through the User Library instead of waiting at the start.
- **Fixed:** The scan's progress counter counts disks it already knows, so it moves on a library you have scanned before.

### Sampling

- **New:** The import window has a Level (-24 to +36 dB) and a Fit button. Fit runs when you choose a file and sets the level so the loudest peak sits just under full scale.
- **New:** The import window draws the waveform before you load, with the peak level, a Clipping warning, and a note when the end of the file won't fit.
- **New:** Listen plays an import through the plug-in before you load it, as the Mirage would record it or as the original file.
- **Fixed:** An edit made just after sampling ends is kept.

### LLE / HLE

- **Fixed:** In HLEv2, a Triton Sound Process disk loads nothing and can't be saved over; the engine band says "SP disk". Boot Sound Process in LLE to use it.

### UI

- **New:** The keyboard shows a red line at the split and blue lines where each wavesample's keys begin. Settings → Keyboard lines chooses None, Split, or Split + wavesample ranges.
- **New:** The Params tab lists and edits the velocity settings, the wavesample settings (P60-P72), the sampling settings (P73-P77), P91 and P92, in HLEv2 and under OS 3.2, except the few that OS 3.2's panel rebuilds more than the number for; those are shown but cannot be edited.
- **New:** Under MASOS 2.0 the Params tab shows both halves and edits each setting that was checked against the panel's own edit on a running MASOS; the others are shown only.
- **New:** The Params tab shows Sound Process's key splits and wave settings.
- **New:** Scroll or drag over the display, or over ON and OFF, to step a value in HLEv2 and under OS 3.2.
- **Improved:** Undo in the Params tab puts back the exact stored value, and only where you changed it.
- **Improved:** Settings, the installers and the licence describe HLEv2 as built from scratch.
- **Fixed:** Under OS 3.2 the Params tab edits only the settings checked against the panel's own edit on a running OS 3.2. P23, P26, P27, P31, P51, P54 and P89 are now shown only.

### Hosts & formats

- **New:** VOLUME is a host parameter: your project saves it and your host can automate it. A project saved by an earlier version opens at 75 %.
- **New:** A project keeps every unsaved sound edit of both engines, and opens in the engine you saved it in.
- **New:** A project whose disk is missing opens with its edits kept; a moved disk is recognised by its contents.
- **Improved:** When a project's disk is missing, or changes can't be saved, a notice says so and what brings the rest back.
- **Fixed:** P82-P84 and, in LLE, P21-P25 and P78-P80 are saved in a project.
- **Fixed:** Opening the window no longer switches the engine.
- **Fixed:** The host is told when a recording, an import or a disk change alters the project.
- **Fixed:** Opening a project no longer moves a macro's setting over an edit you made by hand.
- **Fixed:** In LLE, a project opened while the machine records, or put off until a disk arrives, no longer drops its edits.

### Maintenance

- Neither DSKlusion nor Mample adds a fixed delay to a note, so both report no latency to the host.

## v0.8.13 — 2026-12-10 — HLEv2 records and saves sequences

### Sampling

- **Improved:** The sampling input filter's resonance follows the curve measured on a real Mirage, as playback has since 0.8.12.
- **Fixed:** In HLEv2, sampling from the MIC input no longer drives the input filter far too hard.

### LLE / HLE

- **New:** HLEv2 records sequences: REC, REC, then play; the first note starts the recording and CANCEL or PLAY ends it. Everything DSKlusion receives is recorded, on every channel.
  - **New:** REC then PLAY records over the loaded sequence while it plays.
  - **New:** SAVE (SEQ), a slot 1-8 and ENTER save the sequence to the disk, with the same confirmation and backup as a sound save. With nothing to save the display shows nF.
- **Fixed:** In HLEv2, programs whose Mix Mode (P28) is on play both layers, as on a Mirage; some factory programs, such as Kboards1's Lower 2 programs 2-4, played only one.
- **Fixed:** In HLEv2, Sequencer Loop (P88) starts on, as OS 3.2 does.

### UI

- **Improved:** REC and SAVE on the panel are active in HLEv2 and no longer say recording runs in LLE.
- **Improved:** In LLE, the DISK light blinks while the drive reads or writes; it stays lit when your system asks for reduced motion.

## v0.8.12 — 2026-12-10 — Filter resonance measured on a real Mirage

### Sound engine

- **Improved:** Filter resonance (P37) now follows a curve measured on a real Mirage: low and middle settings are noticeably more resonant, and settings 34 to 40 no longer sound the same.

### Maintenance

- Built on JUCE 9.0.7.

## v0.8.11 — 2026-12-08 — The DISK light is back in LLE; no white lines in the Windows standalones

### UI

- **Improved:** The tour no longer has a card for the on-screen keyboard.
- **Fixed:** In LLE the engine band shows the DISK light and the boot status again.
  - **Improved:** Import .mid and Export .mid, which had pushed them out of view, are now in one SEQ drop-down.
  - **Improved:** The FW tick is gone to make room; the status says No ROM when there is no boot ROM.

### Hosts & formats

- **Fixed:** The Windows standalone apps no longer show thin white lines along the window at 125 % and other display scales.

## v0.8.10 — 2026-12-08 — The licence asked once; the tour shows programs, the sequencer and the tabs

### UI

- **New:** The first-run tour shows how to choose a Program, what the SEQ keys do, and the four tabs beside the panel. It runs once more after updating.
- **Fixed:** The tour's disk-library card points to the disk name in the header, not the disk button that was removed.
- **Fixed:** A tour or tutorial card shown above what it points at no longer covers it; Mample's "Play it" card covered the top of the keyboard.

### Hosts & formats

- **Fixed:** The Windows installers ask you to accept the licence once when installing for all users, not again after the administrator prompt.

## v0.8.9 — 2026-12-02 — Mample plays all four programs; DSKlusion's fonts built in

### UI

- **Improved:** DSKlusion's text is set in Inter and its logo and readouts in IBM Plex Mono, both built in, so it looks the same on every computer.

## v0.8.8 — 2026-11-29 — HLEv2 Copy Program; looped samples play their whole loop

### Sound engine

- **Fixed:** A looped sample with a silent byte inside its loop plays its whole loop, as on the Mirage; BEATS1 sound 3 no longer buzzes on its middle keys.

### LLE / HLE

- **New:** In HLEv2, Copy Program (P15 / P16) copies a program into another program of either half, as on OS 3.2.
- **Fixed:** HLEv2's LOAD prompt follows OS 3.2: a bad digit or ENTER with no digit keeps the prompt, PARAM leaves it, the sound number shows while the disk loads, and the selected wavesample stays put.
- **Fixed:** In HLEv2, 0/PROG selects on the half the prompt shows, and a later digit at the SAVE prompt no longer changes the slot.
- **Fixed:** The save confirmation asks before saves typed after a copy or after a LOAD with no sound number, and names the save the Mirage will actually make.

## v0.8.7 — 2026-11-26 — Unconfirmed saves ask before writing; HLEv2 Program Link

### LLE / HLE

- **New:** If the Mirage writes a disk without a confirmed Yes, DSKlusion asks before the save reaches the disk file; Don't write leaves the file untouched.
- **Fixed:** In HLEv2, Program Link (P25) works as on the Mirage: selecting a program on the panel moves both halves and sends one both-halves program change; a received program change stays on its half.
- **Fixed:** In HLEv2, a saved project brings back P21 to P25 and P78 to P80 when its disk loads.
- **Fixed:** In LLE, the save confirmation follows the Mirage: closing the editor, reloading the page or switching engines keeps it, and a reset clears it.
- **Fixed:** In LLE, keys the Mirage presses itself (loading a disk, sampling) and keys pressed before the OS is running no longer let a save through unasked.

## v0.8.6 — 2026-11-25 — HLEv2's front panel edits like OS 3.2; every save asks first

### Sound engine

- **Fixed:** Osc 2 Detune (P33) goes down to 0 as on the Mirage; a disk's 0 or 1 is no longer raised to 2.

### LLE / HLE

- **Improved:** In HLEv2, ON/UP and OFF/DOWN change the shown parameter at once, as on the real Mirage, and repeat when held; digits pick a parameter (the digit and L or U flash), and VALUE then two digits still types a value.
- **Improved:** In HLEv2, a number that is not a parameter flashes and keeps the previous selection.
- **Fixed:** In HLEv2, CANCEL returns to the parameter display instead of the last program shown.
- **Fixed:** In HLEv2, P97 to P99 can no longer be changed from the panel.
- **Fixed:** A save typed without PARAM (1, 1, slot, ENTER) now asks for confirmation before writing, in both engines; in LLE, ENTER also asks again after you answer No, eject the disk or press a SAMPLE key.

## v0.8.5 — 2026-11-25 — .mid import and export, drag-to-edit parameters, held keys repeat

### LLE / HLE

- **New:** Import .mid… loads one track of a MIDI file into the Mirage's sequencer (short memory, or the SXQ-1's long memory), and Export .mid… saves the sequence as a MIDI file.
- **New:** In HLEv2, holding ON/UP or OFF/DOWN repeats, at the real OS 3.2's timing.
- **Fixed:** A program pressed on the front panel while a sample edit was being applied is no longer lost.

### UI

- **New:** Params tab values change by dragging up or down, or with the mouse wheel once the pointer rests on a number; a bubble shows the value as it changes.
- **Improved:** Settings and About use the same popup look as the rest of the app: tabs in a strip under the title, pill buttons.
- **Improved:** The Params tab only offers editing where the running OS takes the change (none under Sound Process, some under MASOS).
- **Fixed:** Escape inside Settings or About only closes it; it no longer also presses CANCEL on the panel.

### Hosts & formats

- **New:** An imported sequence is saved with your project.

## v0.8.4 — 2026-11-23 — Program changes in HLEv2, step-by-step tutorials, a new look for popups

### Sampling

- **Improved:** The sample chooser is two plain buttons, File import and Live input.

### LLE / HLE

- **New:** HLEv2 selects programs from the panel: press 0/PROG, then 1 to 4. As on the Mirage, the sounding voices stop.
- **New:** HLEv2 acts on MIDI program changes as the Mirage does: 0 to 11 load a Sound and program into both halves, 16 to 27 and 32 to 43 into the Lower or Upper half, and 12 to 15, 28 to 31 and 44 to 47 select programs. A program change for the Sound a half already holds keeps your edits.
- **Improved:** In LLE, the host's parameters follow a program you select on the panel or by MIDI.

### UI

- **New:** Five step-by-step tutorials in About → Tutorials: setting up, loading sounds, changing parameters, saving, and sampling. Every step can be cancelled.
- **Improved:** Popups share one look with friendlier buttons, and Settings, About and the intro tour use one set of fonts and sizes.

### Hosts & formats

- **New:** The host's Program parameter selects programs in HLEv2, and a program selected on the panel is sent as a program change on MIDI out.
- **New:** A saved project remembers each half's Sound and program in HLEv2, and restores them when the same, unchanged disk is mounted.

### Maintenance

- Built on JUCE 9.0.6.

## v0.8.3 — 2026-11-21 — The Mirage follows your host's tempo; notes land on time

### Sound engine

- **Improved:** Filter resonance (P37) is scaled closer to a real Mirage's: a tester heard our 40 as a Mirage's 20 to 22. Provisional until it is measured on hardware.

### LLE / HLE

- **New:** HLEv2's sequencer follows the host's MIDI clock, Start, Continue and Stop when parameter 85 is On, as OS 3.2 does.
- **Fixed:** HLEv2's panel shows the on/off parameters as **on** and **oF**, and steps them as OS 3.2 does.

### UI

- **New:** The manual lists the real Mirage's faults that DSKlusion keeps on purpose, so you can tell them from DSKlusion bugs.
- **Fixed:** The WIDTH readout is no longer hidden behind the Engine band.

### Hosts & formats

- **New:** DSKlusion sends your host's tempo and transport to the Mirage as MIDI clock, with a "Sync the Mirage to the host" switch and an automatable "Ticks per beat" knob in Settings → MIDI / Audio; set parameter 85 (External Clock) to On to follow it.
- **Fixed:** Notes from the host play at their own place in the buffer in both engines, not at its start, so fast parts such as 16th hi-hats stay in time.

## v0.8.2 — 2026-11-20 — DSKlusion sends MIDI out

### LLE / HLE

- **New:** HLEv2's MIDI out matches OS 3.2's for the sequencer and MIDI Thru. HLEv2 sends no program changes, as it has no Program Select.

### Hosts & formats

- **New:** DSKlusion sends MIDI out in both engines: the sequencer's notes and clock, panel program changes (LLE) and, with MIDI Thru (P83) on, everything it receives, including the on-screen keys and wheels. VST3 hosts get the notes but not the clock; the CLAP build and the standalone send the clock too.
  - **New:** Settings → MIDI / Audio → MIDI output turns it off, and the standalone's MIDI OUTPUT DEVICE picks the port.

## v0.8.1 — 2026-11-18 — HLEv2 plays your disks' sequences

### LLE / HLE

- **New:** HLEv2 plays the sequences on your disks: LOAD SEQ and a slot 1-8, then PLAY. PLAY selects the sequencer's clock rate (P87), and ON and OFF change the tempo while it plays. REC and SAVE say recording and saving run in LLE with OS 3.2.
  - **New:** A loaded sequence stays when you mount another disk or load a sound, as on a Mirage; opening a disk, RESET or switching engine clears it. LOAD SEQ with no disk shows nd.

## v0.8.0 — 2026-11-17 — Expansion cartridges: the sequencer expander, the ISF-1 and your own ROMs

### LLE / HLE

- **New:** Settings → Disks → **Cartridge** fits one cartridge in the Mirage's expansion port: the Sequencer Expander (SXQ-1), the ISF-1 input filter, or a Custom ROM of your own, such as the Monitor ROM. Automatic, the default, picks by the disk's OS; LLE only.
  - **Improved:** Long sequences need the SXQ-1, as on a Mirage: without it a disk holds short sequences only, and loading a long one shows nc.
  - **Improved:** RESET re-reads a Custom ROM file, so a rebuilt image takes effect at the next RESET.
- **Improved:** The ISF-1 setting moved from Settings → Sound → Sampling into Cartridge.
- **Improved:** The Boot ROM setting recognises an expansion ROM and says to set it under Cartridge.
- **Fixed:** Every LLE cold boot starts from the same timing, so a restarted Mirage plays exactly as it did the first time.

### Hosts & formats

- **Fixed:** Each plug-in names its one VST3 preset "Default", so it passes the VST3 validator in pluginval.

## v0.7.14 — 2026-11-16 — The OS 3.2 sequencer, and wheels at rest

### Browser

- **Improved:** The disk browser's label shows how many sequences a disk holds.

### LLE / HLE

- **New:** The Mirage's sequencer works in LLE with OS 3.2: REC, PLAY, LOAD and SAVE SEQ are live, and a recorded sequence plays back in time, loops and stops on CANCEL. No MIDI out or host sync yet; HLEv2 has no sequencer.
- **New:** Settings → Advanced → **Disable speed optimizations** runs the Mirage at its real speed throughout, including the boot, so diagnostic disks run as on the hardware.
- **Fixed:** The pitch and mod wheels rest when untouched, so the OS no longer sends or records bend and mod-wheel movements you didn't make; recorded sequences play back at pitch.
- **Fixed:** A pitch wheel at full up sends full bend, and MASOS's Add Data clips at its limits as on the hardware.

## v0.7.13 — 2026-11-15 — The DSKlusion manual

### Sampling

- **Fixed:** During live sampling the capture panel no longer dims the Mirage's display, so the input level reads clearly.

### LLE / HLE

- **Fixed:** The boot ROM hint now fits the engine band as "Needs 2.1 ROM"; hover it for the full sentence.

### UI

- **New:** DSKlusion has a user manual: the About dialog's **Manual** button opens it, and the macOS installer includes it.

## v0.7.12 — 2026-11-15 — Spare copies keep their names; the sampling level on the display

### Browser

- **Improved:** A spare copy saved to your User Library keeps the disk's sound names, and its disk name is marked (copy).

### Sampling

- **Improved:** During live sampling the input level shows on the Mirage's own display in both engines, and the capture panel's separate meter is gone.

## v0.7.11 — 2026-11-14 — A refused project disk no longer leaves Booting Firmware up

### LLE / HLE

- **Fixed:** Reopening a project whose disk can't be loaded no longer leaves "Booting Firmware" on screen; the engine band says the load failed.

## v0.7.10 — 2026-11-14 — One-shots play to their end; sections show what plays

### Browser

- **Fixed:** Opening or mounting a disk that is refused no longer cancels a disk change already on its way in.
- **Fixed:** Saving a disk to a copy that replaces it in the drive keeps the disk's labels, in the User Library too.

### Sound engine

- **Fixed:** One-shot wavesamples (loop off) now play to their real end, as on the Mirage; they were cut short at the end page, and some lost most of their sound.
- **Fixed:** A wavesample whose start and end page are the same now gets its keys, as on the Mirage.

### LLE / HLE

- **New:** Under MASOS 2.0 the waveform shows its wavesample sections.
- **Improved:** A disk that needs the older 2.1 boot ROM now says so in the engine band instead of only showing 05.

### UI

- **Improved:** The waveform's sections show exactly the pages each wavesample plays, and the Upper half no longer shows sections no key reaches.
- **Fixed:** Where sections overlap, only the one sounding lights, and only while it sounds.

### Hosts & formats

- **Fixed:** Selecting a wavesample now updates the host's view of its parameters, and only your own edits are recorded as automation.
- **Fixed:** Loading a disk or sound in HLEv2, switching engines or pressing RESET now updates the host's view of the parameters; reopening an HLEv2 project keeps its macros and settings.
- **Fixed:** Reopening a project whose disk can no longer be loaded now says why, instead of failing silently.

## v0.7.8 — 2026-11-06 — The side block, macros, sampling and the LLE audio fix

### Browser

- **New:** "New disk…" in the disk browser's menu makes a blank disk in your User Library and puts it in the drive.
- **New:** The drive shows which disk image is in it: hover the disk name for its full path, and the Disk tab ends with its name and path.
- **Improved:** The disk name comes from the catalogue, and each waveform caption names the disk its half's sound came from.
- **Fixed:** On macOS, the disk library's lock file is hidden instead of showing in the Mirage_Disks folder.

### Sampling

- **New:** SAMPLE UPPER and SAMPLE LOWER open a choice between File import and Live input.
- **New:** Live input records from an audio input through the Mirage's own sampling. A capture panel follows the Mirage's display (meter, ENTER, trigger wait, recording), in the LLE under OS 3.2 and MASOS and in HLEv2.
- **New:** A Sample In input, off by default: turn it on in your host to feed live audio to the Mirage.
- **New:** In the standalone, Settings → Sound → Sampling → Live input chooses the input device and channel; the capture panel can also ask each time, and the input is heard only while sampling.
- **New:** Settings → Sound → Sampling → Default sampling mode (Ask every time, File import or Live input) sets what SAMPLE UPPER and SAMPLE LOWER do first.
- **New:** In HLEv2, a recording resets the half as the Mirage does and is saved with SOUND SAVE.
- **New:** Settings → Sound → Sampling can fit the ISF-1 cartridge, and MASOS records through it.
- **Improved:** A file import sets up the half as a fresh recording does, and the dialog says what it replaces: the whole half, or the current wavesample with P77 on.
- **Improved:** An imported file is filtered as the Mirage's own input filter would at the P74 you set; P73 below 30 is refused as not available on the stock Mirage, and the LLE needs its OS booted for an import.
- **Improved:** A change of the host's sample rate during a recording no longer detunes it.
- **Fixed:** In the LLE, pressing SAMPLE with no input no longer erases the half's wavesample setup.
- **Fixed:** In the LLE, OS 3.2 recordings now run at the P73 sample period you set instead of one microsecond short.
- **Fixed:** AIFF and AIFF-C files import, and so do 24-bit, 32-bit and float WAV files.
- **Fixed:** A file import is treated as line level; P75 no longer multiplies it by the microphone gain.
- **Fixed:** The import dialog reads a file's rate and length whatever its chunk order, offers raw PCM only for raw files, and says why a file was refused.
- **Fixed:** In HLEv2, an import or recording into a half saved in the older layout now saves the imported settings.
- **Fixed:** In HLEv2, a held sustain pedal is not left stuck when a recording starts or ends.

### Sound engine

- **New:** A stereo WIDTH knob: 0 is mono, 1 the DSK-1 split. DSKlusion's default output is now stereo.

### LLE / HLE

- **New:** Settings warns when the boot ROM file isn't one we recognise, since a different revision or a damaged copy can make the LLE misbehave.
- **Improved:** In HLEv2, the SAVE display's timings match the average of the LLE's.
- **Improved:** In HLEv2 the engine band and Settings name the OS as HLEv2.
- **Fixed:** In HLEv2, RESET is refused with a message while the drive is busy or a recording is armed, instead of emptying the machine.
- **Fixed:** In HLEv2, LOAD on an empty slot shows nF and loads nothing, and a disk boots only the halves its sound directory lists.
- **Fixed:** A cold boot, disk load or boot-ROM change while audio is playing waits for the audio block instead of risking a crash.
- **Fixed:** A RESET with an unusable boot ROM keeps the disk that was waiting to be restored.
- **Fixed:** In the LLE, notes no longer sound distorted after you've played in HLEv2 and switched.
- **Fixed:** In HLEv2, an all-notes-off message (CC123) releases held voices, as OS 3.2 does.
- **Fixed:** In HLEv2, the release parameters P44, P49, P54 and P59 are read at note-off, as OS 3.2 does.

### UI

- **New:** Settings → Advanced → Save debug dump, in both products, records what the engine was doing: press it while a problem is happening and send us the file privately, since it can hold the sounds of the disk you were playing (DSKlusion's dump holds sample RAM; a Mample dump holds only the last 0.2 s of its output).
- **New:** A tabbed block beside the button panel. Envelopes draws both halves' filter and amp shapes with a dot for each sounding note, Params lists the parameters live, Disk shows the mounted disk's sounds with the loaded halves highlighted, and Macros holds the macro knobs.
- **New:** Eight macro knobs. Right-click one to assign a synthesis parameter; it drives both halves from the next note, takes the mouse wheel, is saved with your project, and can be automated as Macro 1–8.
- **New:** Tiny View, a 530 × 326 window with just the header and the button panel, from a key in the header or Settings → Appearance. It grows while a dialog is open and is saved with your project.
- **Improved:** Settings has six tabs: Sound, Disks, MIDI / Audio, Appearance, Privacy and Advanced.
- **Improved:** The update notice is a red dot on the About button, and About names the update.
- **Improved:** The eject key has left the header; the disk name opens the disk browser, as it already did.
- **Improved:** The waveform screens redraw only when a half has changed, which lowers the editor's CPU use.
- **Improved:** The Params tab replaces the parameter drawer, so the window no longer grows for it.
- **Fixed:** In the LLE under OS 3.2, the on-screen keyboard no longer leaves up to eight keys lit after their notes have ended.
- **Fixed:** Held keys show lit again after the editor is reopened, and the waveform screens no longer stay blank if the editor was hidden when they updated.
- **Fixed:** In the LLE, the on-screen keyboard lights held and pedal-held keys correctly, and the envelope dots release on all-notes-off.
- **Fixed:** Settings shows the log level in force, not always Off.

### Hosts & formats

- **New:** Host automation lists the synthesis and performance controls.
- **Fixed:** A project saved with an out-of-range window scale now reopens at the nearest allowed size.
- **Fixed:** A whole-number parameter set from your host no longer lands one step low.
- **Fixed:** A host preparing audio again at the same or a smaller block size no longer risks a glitch.
- **Fixed:** The standalone's in-app audio settings now show and work, so you can pick the output device, rate and buffer size.
- **Fixed:** In HLEv2, a panel edit updates the host parameter, and host automation of a synthesis parameter takes effect on the next note.

## v0.7.5 — 2026-10-28 — DISK light and default volume

### Sound engine

- **Improved:** DSKlusion starts at 75% volume, matching Mample, so LLE playback no longer runs hot.

### UI

- **New:** In the LLE, a DISK light shows when the Mirage's drive is busy; Eject, Insert, SAVE DISK and Restore wait until it goes out.

## v0.7.4 — 2026-10-27 — HLEv2 panel display fixes

### LLE / HLE

- **Fixed:** In HLEv2, LOAD LOWER and LOAD UPPER now show LL or LU, then the sound number; pressing both, in either order, shows LA and loads both halves.
- **Fixed:** In HLEv2, the display rests on 21 once a sound is loaded and flashes nd with no disk, instead of staying blank.
- **Fixed:** In HLEv2, the "Booting Firmware" overlay no longer appears.

### Hosts & formats

- **Fixed:** The licence page in both installers shows the text in paragraphs, instead of breaking every line at 80 columns.

## v0.7.3 — 2026-10-26 — Mample's KoS look, Hi-viz theme, redrawn browsers

### Browser

- **New:** Both disk browsers get a quieter look: Graphite keys instead of amber, a LIBRARY (n) count, and a Current: line.
- **New:** A ☰ menu in the browsers holds Hide duplicates and label export and import. Hide duplicates is turned on for everyone in this version, even if you had turned it off; switch it off again if you like.
- **New:** Recent shows the last 10 disks you loaded, kept across restarts.
- **New:** The browser shows a redrawn floppy, with EJECT, the disk window and SAVE DISK underneath. The disk star stars every half.
- **New:** The disk in the drive is marked Inserted, in the list and on the floppy.
- **New:** Show: All, Unnamed or Write-protected, and Sort by Name, Date added, Last inserted or Directory.
- **Improved:** Rescan is now an icon, and tags are one flat list you can filter by.
- **Improved:** The User Library now lives inside the Mirage_Disks folder, and both products share its protect and rename records.
- **Improved:** Disk catalogue 2.8: corrected disk names now reach existing installs.
- **Improved:** The User Library moved to Mirage_Disks\User Library, shared with Mample. If you saved disks in v0.7.2, DSKlusion shows where they are and where to move them.
- **Fixed:** DSKlusion restores the last disk: an LLE project reopens with its OS booted and the sound disk back in the drive, and the browser remembers a disk mounted from it.

### Sampling

- **Fixed:** In the sample dialog, Tab skips the Raw PCM fields unless a raw file is chosen.

### Sound engine

- **Improved:** Render quality is remembered.

### UI

- **New:** The header has a stereo VU meter.
- **New:** The waveform screens light each wavesample while it plays. Under MASOS or Sound Process in the LLE, no wavesamples light.
- **Improved:** Settings → Appearance is laid out as a grid in both products.
- **Improved:** The tours are updated and show once more.

### Skins

- **New:** A Hi-viz theme for low vision: Settings → Appearance → Theme.
- **Improved:** Keypad panels are 510 px wide in every skin, and the mk1 keys are narrower.

### Hosts & formats

- **Improved:** Release packages are named with their platform and architecture, such as win-x64 or mac-universal.

## v0.7.2 — 2026-10-23 — DSKlusion's new look, tours and a faster browser

### Browser

- **New:** The disk browser opens at once with the last list it showed, then refreshes in place.
- **New:** A Rescan button in the disk browser re-reads your library on demand.
- **Improved:** Both products keep sound disks in one shared folder, Documents\KnivesOnStrings\Mirage_Disks, by default.

### UI

- **New:** An engine band across the top of the panel shows the engine, and in LLE the firmware and OS, at a glance.
- **New:** A MIDI light and a Params key in the header.
- **New:** A short first-run tour, which Show Tour in Settings → Appearance runs again.
- **New:** Optional usage data, an update check and Report an Issue, as in Mample. You choose in Settings → Privacy, and DSKlusion asks before sending any usage data.

### Skins

- **New:** Panel skins in Settings → Appearance → Panel: KoS, mk1, mk2, mk3 and mk4.
- **New:** A light theme: Settings → Appearance → Theme. The front panel keeps its hardware colours.
- **New:** Green LCD and Green LED displays. Settings → Appearance → Display matches the panel skin by default (amber on KoS and mk1, Green LED on mk2, green LCD on mk3 and mk4), or can be set to Classic Amber, OLED Blue, Green LCD or Green LED for every skin.
- **Improved:** A new look for DSKlusion's default KoS panel: soft raised keys on one panel, mixed-case labels, LOAD stacked above SAMPLE in two tones, and a recessed display with faint unlit segments. The header and the waveform screens share the look.

## v0.7.1 — 2026-10-23 — Mono mode, voice reuse, LLE filter tuning

### Sound engine

- **New:** Mono mode (P29) plays as on the Mirage: one voice per keyboard half, the lowest held key wins, and a lower key changes pitch without restarting the note (legato).
- **Improved:** A key struck again while its note still rings restarts on that same voice, as the Mirage does.
- **Improved:** Mac and Windows now render identically.
- **Improved:** Editing P29 on the panel restarts voice order, as the Mirage does.
- **Fixed:** Resonance (P37) now matches DSKlusion's LLE engine, so resonant sounds are stronger than before.

### LLE / HLE

- **Fixed:** In LLE, the boot filter auto-tune now tunes each filter, so LLE sounds have the same brightness as the default engine. LLE takes about 2 s longer to boot.

## v0.7.0 — 2026-10-22 — The Mirage's real clock, and HLEv2 matched to it

### Sound engine

- **New:** A Note Timing setting: Tight (the default, unchanged) or Authentic, which adds the Mirage's own note-on and note-off delays.
- **Improved:** Timing follows the Mirage's measured clock.
  - **Improved:** Voices are allocated as on the Mirage: a released, still-ringing voice is reused before a held note is cut, and a held one-shot frees its voice when its sample ends.
  - **Improved:** Two-layer sounds start their second layer with the Mirage's own small delay, so velocity responds as on the hardware.
  - **Improved:** Envelope and LFO rates follow the Mirage's measured clock, about 1–2% slower than before.
  - **Fixed:** Envelope decays and releases follow the Mirage's ROM. Long tails were up to about a third too long.

### LLE / HLE

- **Improved:** In LLE, the 6809 runs at 1 MHz as on a real Mirage, while the VIA and MIDI stay at 2 MHz. Boot, disk and other CPU-timed delays now take their real time; pitch is unchanged.
  - **Improved:** Opening a disk and refreshing the waveform wait up to 20 s, to cover real-speed disk loading.
  - **Fixed:** In LLE, MIDI could stop responding for good after one receive overrun.
  - **Fixed:** Two DSKlusion LLE instances no longer share floppy rotation or sample-bank state.

## v0.6.73 — 2026-10-20 — Stereo, a tidier browser, and ASIO

### Browser

- **New:** The disk browser can hide duplicate disks: identical copies show once, with a count.
- **New:** Tags in one set of chips, in both views: pick a family (Keys, Strings, Brass & wind, Synth, Percussion, Voice) to see the tags inside it.
- **New:** Disks and sounds with no tags get automatic tags from their names. They look dimmer, and you can remove any of them.
- **New:** The browser remembers its view, filters and last disk.
- **Improved:** The library is no longer rescanned after a DAW restart; only new or changed disks are read.
- **Fixed:** A disk of your own named like a factory disk no longer shows that factory disk's names and sounds.
- **Fixed:** Your labels stay with a disk when you save over it.
- **Fixed:** Eight factory sound names now close their quotes, as in Low Voices "AH".

### LLE / HLE

- **Fixed:** In LLE, system settings and instrument globals edited in the parameter drawer now stay put.

### Hosts & formats

- **New:** The Windows Standalone apps support ASIO audio drivers.
- **Improved:** On Windows, "Install for me only" installs for the signed-in user and no longer asks for administrator rights.

ASIO is a trademark of Steinberg Media Technologies GmbH, registered in Europe and other countries.

## v0.6.71 — 2026-10-20 — DSKlusion Windows installer

### Hosts & formats

- **New:** A Windows installer for the VST3, CLAP and Standalone, with the licence to accept and the WebView2 Runtime if it is missing. No Ensoniq software is included.

## v0.6.70 — 2026-10-20 — Parameter ranges match the Mirage

### Sound engine

- **Fixed:** Pitch Bend Range (P22) stops at 12, as on the Mirage. A session saved with a higher value reopens at 12.
- **Fixed:** MIDI Function Enable (P84) has the Mirage's four settings, 0–3, and starts at 2.
- **Fixed:** Internal Clock Rate (P87) runs 0–99 and starts at 48, as on the Mirage. High values no longer wrap.

### LLE / HLE

- **New:** P91 and P92 can be set from the host, and in HLEv2 from the front panel; Save Configuration (P14) keeps them.
- **Fixed:** In HLEv2, a setting changed from the parameter drawer, such as the MIDI channel (P82), stays changed on the front panel.
- **Fixed:** In LLE, the parameter drawer shows the Mirage's own Local On/Off (P30), and changing it reaches the instrument.
- **Fixed:** In LLE with MASOS or Sound Process booted, editing or automating a parameter no longer writes into an unrelated setting, such as MASOS's MIDI Omni.

### Hosts & formats

- **Fixed:** A 2-sided HFE disk image loads from the right tracks instead of showing as damaged.

## v0.6.69 — 2026-10-19 — Save your setup in HLEv2

### LLE / HLE

- **New:** In HLEv2, Save Configuration Parameters (PARAM 14) saves your setup to the disk in the drive, as on the Mirage.

## v0.6.68 — 2026-10-19 — The Mirage's own digits; the panel reads back setup values

### LLE / HLE

- **Fixed:** In HLEv2, the front panel shows the real value of Local, the MIDI settings and the sampling setup (P73–P77), and UP/DOWN steps from it instead of from 0.

## v0.6.63 — 2026-10-18 — Wrong-sized disk images are refused

### Hosts & formats

- **Fixed:** A disk image file that is too short or too long to be a whole Mirage disk no longer loads, and the status line says so, giving its size.

## v0.6.58 — 2026-10-17 — Browse by sound, audition before loading, and update checks

### LLE / HLE

- **Improved:** In HLEv2, saving to a write-protected disk now waits as long as the Mirage does before flashing Pd.

### UI

- **Improved:** Every network request Mample makes now carries the same fixed headers, naming only KosNet and its version, never your DAW, operating system or language.

## v0.6.57 — 2026-10-17 — A volume readout, and held loops that follow their loop point

### Browser

- **Improved:** The disk catalog names London 1's six drum kits and titles London 1 and 3.

### Sound engine

- **Fixed:** A wavesample whose loop switch is stored as any value other than 0 or 1 now loops, as on the Mirage, instead of playing once (Factory Disk OS 3.2, Upper sound 2, wavesample 6).

### LLE / HLE

- **Fixed:** In HLEv2, a held note now follows a loop end you move further out while it plays, as on the Mirage.

### UI

- **New:** Hovering, dragging or focusing the VOLUME knob shows its level, for example "75 % −7.5 dB". Double-click returns it to the default, and the arrow keys adjust it once it has focus.

## v0.6.56 — 2026-10-17 — Saving sounds in HLEv2; Mample's default volume is 75%

### Browser

- **Improved:** The disk catalog adds 28 disks (K-Muse L.A., Sound Cells, Minotaur and the self-oscillating filter OS) and names 122 sounds, including K-Muse London 4.

### Sound engine

- **Improved:** The master volume's soft clipping is smooth at both limits, and its added colour is the NE570's own 0.4%, so loud sounds distort far less.

### LLE / HLE

- **New:** In HLEv2, save a sound from the panel as on the Mirage: PARAM 11, 12 or 13, a slot digit, then ENTER. The display flashes and blanks with the Mirage's timing, shows Pd on a write-protected disk and nd with no disk.
- **New:** SAVE DISK and its modified dot work in HLEv2, and a panel save writes the disk file after a backup, as in LLE.
- **Fixed:** In HLEv2, editing a wavesample's start, end, loop or loop switch (P60 to P65) now does what the Mirage does, including the other values it changes, so the sound plays and saves as on the hardware.
- **Fixed:** In HLEv2, a held note keeps sounding while you edit its loop points.

### Hosts & formats

- **Fixed:** After a loop-point edit, the editor and your DAW show every value the edit changed, and undo restores them together.

## v0.6.53 — 2026-10-15 — LED-font readouts

### UI

- **Improved:** The About box credits the DSEG7 Classic typeface.

## v0.6.50 — 2026-10-14 — Favourites, tags and LED readouts

### Browser

- **New:** Star a sound half in the disk browser and show only your ★ Favourites; stars are yours alone, shared between Mample and DSKlusion, and never exported.
- **New:** The catalog now tags 429 sounds by type (keys, strings, brass & wind, synth, percussion, voice), so you can filter the factory and third-party libraries by tag.

## v0.6.48 — 2026-10-14 — Shorter release notes

### Maintenance

- Release notes are shorter and tagged New, Improved or Fixed, so they are quicker to scan.

## v0.6.45 — 2026-10-13 — Validation passes; sample loading fixed

### Sampling

- **Fixed:** The sample-load dialog's Load button stayed disabled on a fresh instance; sampling parameters P73–P77 now start at the Mirage's own boot values.

### Hosts & formats

- **Improved:** Passes clap-validator and pluginval (strictest level) in both products.
- **Fixed:** Pitch Bend's displayed value drifted when a host stored it as text.

## v0.6.43 — 2026-10-13 — Damaged disk images flagged

### Browser

- **Improved:** A damaged disk mounts write-protected, so the Mirage can't save to it.

### Sound engine

- **Fixed:** In HLEv2, a disk with out-of-range system settings, such as a master tune above 99, no longer detunes every voice.

### Hosts & formats

- **Improved:** A damaged disk image still loads, and the status line names what is missing or unreadable.
- **Fixed:** WINDOW SCALE resizes correctly in hosts that scale plug-in windows, such as Ableton Live.

## v0.6.42 — 2026-10-12 — Out-of-range notes; velocity values

### Sound engine

- **Improved:** In HLEv2, notes outside the Mirage's keyboard (36–96) fold by octave onto the key the Mirage plays, with retrigger and sustain per note.
- **Fixed:** Velocity parameters P45/P46/P48/P49 and P55/P56/P58/P59 keep their full value through edits, undo, copy and save.
- **Fixed:** The amp release's velocity shift (P59) works as on the Mirage.

## v0.6.41 — 2026-10-12 — 32 tags per sound half

### Browser

- **Improved:** A sound half can carry up to 32 tags; ADD CATALOG TAGS adds only those that fit.

## v0.6.40 — 2026-10-12 — Sound tags and your labels

### Browser

- **New:** Tag each half of a sound in the disk library's editor: up to 16 tags of 64 characters, with suggestions. **Apply to both halves** copies them across.
- **New:** Tags and program names are kept in your own labels file, `disk_catalog.user.json`, which wins over the catalogue.
- **New:** Search matches tags, and clicking a tag filters the library by it.
- **New:** **EXPORT MY LABELS…** saves your labels to a file you can send us for the shared catalogue: content IDs and labels only, no file names or user names.
- **New:** Where a name differs from the catalogue's, the editor shows "Catalog: <name>"; **USE** restores it.
- **New:** **ADD CATALOG TAGS (n)** adds the catalogue's tags a half lacks; a **+tag** chip adds one.
- **New:** A tagged sound appears under the sound-type chip its tags name; untagged sounds are still sorted by name.
- **Improved:** Names and tags you give a disk show in both products.
- **Improved:** Catalogue updates rename and retag only what you haven't changed yourself.
- **Improved:** The shipped catalogue is version 2.4.
- **Improved:** A disk without a content ID can't take tags or program names, and the editor says so.
- **Improved:** When labels can't be saved, the library says so and puts back what wasn't kept.
- **Improved:** Program names edited in DETAILS are kept in your labels file.

## v0.6.39 — 2026-10-11 — OS MIDI setting shown

### LLE / HLE

- **New:** Settings → MIDI shows the Mirage OS's own omni and channel (P81/P82), read-only, and warns in LLE when the OS would ignore notes.
- **Fixed:** Under MASOS, the on-screen keyboard plays on MASOS's own MIDI channel.

## v0.6.37 — 2026-10-11 — Mix mode and Keyboard Balance

### Sound engine

- **Fixed:** In HLEv2 with mix mode on (P28), each key plays the Mirage's wavesample pair, fixing piano and MELPRO sounds.
- **Fixed:** Keyboard Balance (P24) balances the two halves as on the Mirage.
- **Fixed:** Relative Amplitude (P69) sets levels exactly as on the Mirage.
- **Fixed:** A mix-mode sound's second layer plays at the first layer's P69 level, changing about 20 library sounds.

## v0.6.36 — 2026-10-11 — One master tune and bend range

### Sound engine

- **Fixed:** In HLEv2, master tune, bend range, velocity curve, balance and link (P21–P25) and P78–P80 are one setting for the whole instrument, as on the Mirage.
- **Fixed:** In HLEv2, the pitch wheel's range follows P22.
- **Fixed:** In HLEv2, MIDI controllers 2–7 and channel pressure work where a sound assigns them (P78/P79).

### LLE / HLE

- **Fixed:** In LLE, the pitch wheel rests exactly on centre.

### Hosts & formats

- **Fixed:** The editor sizes correctly under Ableton Live's plug-in auto-scale.

## v0.6.35 — 2026-10-11 — Key-scaled decay; two-layer mix

### Sound engine

- **Fixed:** In HLEv2, decay scales by key (P47/P57), so higher notes decay faster on about 20% of library sounds.
- **Fixed:** In HLEv2, two-layer programs mix as on the Mirage: by mod wheel at P35 = 0, by velocity above 1.
- **Fixed:** In HLEv2, the second layer stays audible at its quietest level instead of going silent.
- **Fixed:** Undo, redo, copy and keypad edits keep P47/P57's exact value.

## v0.6.34 — 2026-10-10 — Per-half LFO

### Sound engine

- **Fixed:** In HLEv2, each half vibratos with its own LFO speed and depth (P31/P32).
- **Fixed:** In HLEv2, the LFO no longer moves the filter, so vibrato sounds may change slightly.
- **Fixed:** In HLEv2, the second layer keeps its vibrato and pitch bend through the release.
- **Fixed:** In HLEv2, LFO edits apply from the next note, as on the Mirage.

## v0.6.33 — 2026-10-10 — SAVE DISK writes the right disk

### Browser

- **Fixed:** SAVE DISK saves the disk that was in the drive when you started, even if you change disks while the dialog is open.
- **Fixed:** The disk-write confirmation describes the disk actually in the drive, and writes only to that disk.
- **Fixed:** Toggling write-protect on two disks in a row no longer loses the first toggle.
- **Fixed:** A write-protect toggle the drive refuses shows an error.

## v0.6.31 — 2026-10-10 — VOLUME knob on older macOS

### Hosts & formats

- **Fixed:** The controls load on older macOS versions.

---

## v0.6.30 — 2026-10-10 — Safe LLE sample loads

- Internal improvements.

### Browser

- **Fixed:** SAVE DISK with no disk in the drive saves nothing.

### Sampling

- **Fixed:** In LLE, loading a sample can no longer leave the sound or waveform half old, half new; the waveform may lag by about a second.
- **Fixed:** In LLE, a LOAD SAMPLE made before audio is running shows "Sample load pending -- start audio and try again" instead of "Error".

### LLE / HLE

- **Fixed:** In LLE, editing a wavesample or program other than the selected one now changes the sound.

## v0.6.29 — 2026-10-10 — macOS minimum per Mac

### Hosts & formats

- **Improved:** The installers and Mample manual state the macOS minimum: 10.15 on Intel Macs, 11 on Apple Silicon.

## v0.6.28 — 2026-10-10 — Held mod wheel survives LOAD

### LLE / HLE

- **Fixed:** In HLEv2, a held mod wheel keeps its effect after a LOAD or a sample load.

## v0.6.27 — 2026-10-09 — HLEv2 edits change the sound

### LLE / HLE

- **Fixed:** In HLEv2, every parameter edit, from the drawer, waveform, undo, copy or panel keys, changes the sound. Not yet: DAW automation, or edits saved with your project.
- **Fixed:** In HLEv2, a loaded sample is the one you hear and see.
- **Fixed:** In HLEv2, LOAD keeps the other half's edits.
- **Fixed:** HLEv2 no longer changes samples stored in LLE's memory.
- **Fixed:** In LLE, a parameter edit no longer clicks or cuts a loop.

### UI

- **New:** In HLEv2, the drawer shows edited parameters in bold.

### Hosts & formats

- **Fixed:** Dropouts in some hosts, in either engine.

## v0.6.25 — 2026-10-09 — Tighter MIDI; clean releases

### Sound engine

- **Fixed:** In HLEv2, re-striking a held or sustained key, or a doubled controller, could leave a note sounding.

## v0.6.24 — 2026-10-09 — Top Key keeps to the keyboard

### Sound engine

- **Fixed:** P72 Top Key ranges 1–61, as on the Mirage, and defaults to 61.

## v0.6.23 — 2026-10-09 — Hex parameters shown in hex

### LLE / HLE

- **Improved:** In HLEv2, the panel shows and takes P60–P64, P66, P68, P97 and P99 as two hex digits, as OS 3.2 does.

## v0.6.22 — 2026-10-08 — Fine tune uses its full range

### Sound engine

- **Fixed:** P68 Fine Tune uses the Mirage's full 0–255 range, shown in hex. Factory sounds keep their pitch.

## v0.6.19 — 2026-10-08 — Mac disk-image installer

### Hosts & formats

- **New:** On macOS, each product ships as a signed, notarized disk image with its installer, read-me, licences and uninstaller.
- **Fixed:** The licence agreement no longer opens with an internal draft note.

## v0.6.18 — 2026-10-07 — Contact addresses

### Hosts & formats

- **Improved:** The licence and Mample manual give our legal@, privacy@, support@ and hello@knivesonstrings.com addresses; bug reports still go to GitHub issues.

## v0.6.17 — 2026-10-07 — macOS 10.15 Catalina

### Hosts & formats

- **Improved:** Both products run on macOS 10.15 Catalina on Intel Macs (Apple Silicon needs macOS 11); keep Safari up to date there.

## v0.6.16 — 2026-10-07 — Internal tooling

### Hosts & formats

- **Improved:** The Mample manual gives hello@knivesonstrings.com for general questions.

## v0.6.15 — 2026-10-06 — One floppy drive for both engines

### Browser

- **Fixed:** The disk browser's hint is the same in both engines.

### LLE / HLE

- **Improved:** HLEv2 and LLE share one floppy drive; in HLEv2, mounting a disk loads nothing unless nothing is loaded yet.
- **Improved:** In HLEv2, LOAD LOWER or LOAD UPPER loads that half only, from the disk in the drive, and shows "nd" with no disk.
- **Improved:** Switching engines and RESET keep the disk in the drive, including anything the Mirage wrote to it.

## v0.6.14 — 2026-10-05 — Mample Windows installer; no ASIO

### Browser

- **Fixed:** Opening a disk just as another load finished could briefly show the Booting Firmware overlay or a stale waveform.

### UI

- **New:** The About box says "Beta Tester Version".

### Hosts & formats

- **Improved:** The Windows standalone apps use WASAPI or DirectSound; ASIO is no longer supported. Plug-ins are unaffected.

## v0.6.13 — 2026-10-04 — Mample network fixes

### Maintenance

- DSKlusion still makes no network connections, and every build is now checked for it.

## v0.6.12 — 2026-10-03 — Mid-load mounts reported correctly

### LLE / HLE

- **Fixed:** In LLE, mounting a disk during a load could report a failure even when the disk went in.

## v0.6.11 — 2026-10-03 — Panel saves reach your files

### Browser

- **New:** In LLE, a save on the Mirage's panel writes the disk back to its file, after backing it up, even with the window closed. HLEv2 follows later.
- **New:** A disk that can't be written back, such as an `.hfe` or `.edm`, asks where to save a copy, which then replaces it in the drive.
- **Improved:** Saves reach the right file across disk changes, and one that reaches no file is reported.
- **Improved:** Restoring a backup of the disk in the drive asks you to eject it first.
- **Improved:** The SAVE DISK dot stays lit until a save reaches the disk's file.
- **Fixed:** Open Disk in LLE loads both halves of a sound, and sooner.
- **Fixed:** The waveform shows the sound you just opened, not the old one.
- **Fixed:** Frequent saves of one disk in a day could lose the backup just taken.

## v0.6.9 — 2026-09-30 — Per-disk backups

### Browser

- **Improved:** Moving or renaming a disk inside your User Library takes its backups with it.
- **Improved:** A restore first backs up what it replaces, so it can be undone.
- **Fixed:** Two disks with the same name shared one backup list and couldn't be restored; each now has its own.
- **Fixed:** Existing backups move to their own disk's list; none is deleted.
- **Fixed:** A damaged backup record no longer loses your backup history; it is kept aside, named `.unreadable-` and the date.

## v0.6.7 — 2026-09-30 — Repeatable LLE boots

### LLE / HLE

- **Fixed:** The LLE engine boots the same way every time.

## v0.6.6 — 2026-09-29 — Damaged catalogue kept

### Browser

- **Fixed:** A disk catalogue that can't be read is never saved over, so your names and protection tabs can be recovered.
- **Fixed:** Merging duplicate catalogue entries for a disk keeps it protected if either was.
- **Fixed:** A rename that can't be saved reverts at once, with a notice.

## v0.6.5 — 2026-09-28 — Renames survive a bad save

### Browser

- **Fixed:** Saving a disk's details writes only the disk's own information to the catalogue.
- **Fixed:** A damaged renames file no longer loses your renames; it is kept aside.

## v0.6.4 — 2026-09-28 — Filters sit where the Mirage puts them

### LLE / HLE

- **Fixed:** In HLEv2, filters sit where OS 3.2 puts them, honouring each wavesample's Relative and Maximum Filter Freq; most sounds are darker. LLE is unchanged.

## v0.6.3 — 2026-09-25 — User Library disks are yours

### Browser

- **Improved:** A disk copied into your User Library is yours: writable until you protect it, labelled *copy of A1*, and named like the original until renamed.
- **Improved:** A library disk keeps its protection, names and lineage when moved within the library; protect older ones once more.
- **Improved:** Disks in the Sound Disks folder keep their protection even when it overlaps your library.
- **Fixed:** The MOUNTED mark follows the disk actually in the drive.

## v0.6.1 — 2026-09-24 — Clean oversampling

### Sound engine

- **Fixed:** Oversampled render quality no longer adds grit: aliasing is at least 50 dB down.
- **Fixed:** Changing Render Quality while playing is now safe.

## v0.5.120 — 2026-09-23 — The filter at every sample rate

### Sound engine

- **Fixed:** The filter sits where the panel puts it at every sample rate. **Projects above 44.1 kHz will sound darker.**
- **Fixed:** Leaving Oversampled quality no longer drops the instrument two octaves.

### Hosts & formats

- **Improved:** The window opens faster after the first time in a session, and closing it leaves no files behind.
- **Fixed:** Reopening a project shows the restored parameter values in the host, notably in CLAP hosts.
- **Fixed:** Plug-in scanners and validators get a fully prepared plug-in.

## v0.5.118 — 2026-09-22 — Notices, corrected

### Hosts & formats

- **Fixed:** The third-party notices state ASIO support correctly.

## v0.5.117 — 2026-09-22 — Naming the keyboard button

### UI

- **Fixed:** Screen readers name the show/hide keyboard button "Show keyboard" or "Hide keyboard".

## v0.5.116 — 2026-09-22 — Renaming, from the keyboard

### Browser

- **Improved:** Disk titles and sound names can be renamed from the keyboard.

## v0.5.114 — 2026-09-22 — Keyboard access to Settings

### UI

- **Improved:** Settings option lists work from the keyboard and with screen readers.

## v0.5.113 — 2026-09-22 — ASIO notice

### UI

- **Fixed:** The About box carries the ASIO trademark notice.

## v0.5.108 — 2026-09-21 — Mample guided tour

### UI

- **Improved:** The "Show Tour (Coming Soon)" placeholder is gone.

---

## v0.5.92 — 2026-09-16 — Two windows at once

### Hosts & formats

- **Fixed:** On Windows, a second open window no longer blanks or crops the first.

---

## v0.5.91 — 2026-09-16 — Built on JUCE 9.0.2

### Maintenance

- Built on JUCE 9.0.2.

---

## v0.5.90 — 2026-09-16 — A User Library for your own disks

### Browser

- **New:** A User Library folder for your own disks, by default Documents\KnivesOnStrings\DSKlusion\User Library (Settings → Sound), listed first in the disk browser.

---

## v0.5.89 — 2026-09-15 — Internal improvements

- Internal improvements.

---

## v0.5.88 — 2026-09-15 — Write protection enforced

### Browser

- **Improved:** Library disks come write-protected, and factory, OS and commercial disks ask twice before you unprotect them. Your own disks are writable.
- **Fixed:** A write-protected disk refuses saves, and the Mirage shows **Pd**.

---

## v0.5.87 — 2026-09-13 — Consistent Settings

### UI

- **Improved:** Settings rows look the same in both products.

---

## v0.5.86 — 2026-09-13 — LLE asks for its boot ROM

### LLE / HLE

- **Improved:** Without a usable boot ROM, LLE falls back to HLEv2 and says what is missing, offering **Choose Boot ROM…** or **Use HLEv2**.

---

## v0.5.85 — 2026-09-13 — Standalone settings kept

### LLE / HLE

- **New:** Settings → Sound → Boot ROM sets the file LLE boots from, by default `Documents\KnivesOnStrings\DSKlusion\Firmware\mirage.bin`, and says whether it is usable.
- **Improved:** The Engine Mode description lists what LLE needs: the boot ROM and an OS disk.

### Hosts & formats

- **Fixed:** The standalone apps keep the settings you choose; a folder lost this way needs choosing once more.

---

## v0.5.84 — 2026-09-12 — About box links and credits

### UI

- **Improved:** Credits link to the projects behind them.
- **Fixed:** The About box's Website, GitHub and Manual buttons open real pages; Manual appears only in Mample.
- **Fixed:** The mc6809 CPU core is credited to its author, and the HFE format to the HxC Floppy Emulator project.

---

## v0.5.83 — 2026-09-12 — Typeface credits

### UI

- **Improved:** The About box credits the shipped fonts: Inter, Noto Sans Symbols 2, Noto Sans Math, Courier Prime and IBM Plex Mono.
- **Fixed:** The About box names JUCE 9, not JUCE 8.

## v0.5.79 — 2026-09-12 — One type scale

### UI

- **Improved:** Text in both products follows one five-step type scale.

---

## v0.5.70 — 2026-09-11 — No pale edge lines

### UI

- **Fixed:** No pale seam where the page meets the window.

---

## v0.5.69 — 2026-09-08 — Opt-in telemetry, switched off

### UI

- **New:** Opt-in telemetry and an issue reporter, switched off in every build so far. When on, nothing is sent until you agree, and never audio or samples.

---

## v0.5.66 — 2026-09-07 — Disk catalogue and one shared engine

### Browser

- **New:** A bundled catalogue of 400+ disks recognises each disk by its content, even renamed or Gotek-numbered.
- **New:** Disk metadata (wavesamples, key ranges, program names) is editable.
- **New:** Save a mounted disk to a file, with a backup before any overwrite; a destructive firmware write asks first.
- **New:** A floppy disk browser: see what is on a disk before mounting it, and rename as you go.
- **Improved:** Your disk names join the shipped catalogue.
- **Fixed:** Disk loads reach sounds 2 and 3.
- **Fixed:** Write protection is honoured.

### LLE / HLE

- **New:** Parameters follow the booted OS (OS 3.2, MASOS or SP), and values that differ from the disk show in bold.
- **Improved:** RESET is a real power cycle, from a reboot glyph on the disk pill.

### UI

- **New:** A KEYS tab maps the numpad to the front panel.
- **New:** An iPad layout: the UI scales to fit, and the keyboard is sized for touch.
- **Improved:** The keyboard is half its old height and the waveform panels about 30% smaller.
- **Fixed:** A key you slide off the on-screen keyboard no longer sticks.

### Hosts & formats

- **New:** `.edm` images load, and HFE and EDM disks boot in HLEv2.
- **Improved:** A file that isn't a Mirage disk is reported as invalid.

