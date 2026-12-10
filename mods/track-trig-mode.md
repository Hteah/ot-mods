# TRACK TRIG MODE

**Each audio track remembers its own trig mode: TRACKS, CHROMATIC, SLOTS,
SLICES, QUICK MUTE or DELAY CONTROL.**

## What it is

On a stock Octatrack the trig mode (FUNC + UP/DOWN) is global. If track 1
plays slices and track 2 plays chromatically, you have to switch the mode
every time you change track. With TRACK TRIG MODE **each track keeps the mode
you last picked on it**, so changing track changes what the trig keys do. The
modes are saved with the project and survive a power cycle.

## Mini manual

**Set a track's mode**

1. Select the track.
2. Hold **FUNC** and press **UP / DOWN** to choose a trig mode, as usual. That
   track now remembers it.
3. Select another track and its own mode comes up on the trig keys.

**Good to know**

- All six modes are kept per track. QUICK MUTE or DELAY CONTROL picked on one
  track does not follow you to the next: change track with the track keys and
  you get that track's mode; come back and it is there again.
- A track you've never set takes whatever mode is showing.
- Modes are saved with **SAVE PROJECT** (and the working copy) and kept over
  a power cycle. When a project loads, the current track's mode shows.
- In the project file they're one comment line, `#TRIG_MODES=12300456` (T1–T8:
  0 none, 1 CHROMATIC, 2 SLOTS, 3 SLICES, 4 TRACKS, 5 QUICK MUTE, 6 DELAY
  CONTROL). Stock OS ignores comment lines, so the project still opens on a
  stock Octatrack.
- MIDI tracks are not handled (MIDI trig mode is stock).

**Changed on 10 Dec 2026**

Until then only CHROMATIC, SLOTS and SLICES were kept per track, and TRACKS,
QUICK MUTE and DELAY CONTROL were global. That surprised people: with track 1
on TRACKS and track 2 on SLOTS, going back to track 1 showed track 1's older
CHROMATIC. Projects saved before the change read back the same. A project
saved after it, opened on an older build, loses the modes from the first
track that holds TRACKS, QUICK MUTE or DELAY CONTROL onwards.

## Status

- Hardware: MKI. Three modes per track since ACCLOOP15 (27 Oct 2026):
  switching, save, reload and power cycle. All six modes per track in
  ACCLOOP36 (10 Dec 2026): switching, save and reopening the project. Once,
  on the first try, track 1 came back as TRACKS instead of CHROMATIC; it has
  not happened again and is not explained.
- Emulator gate: `tools/verify/verify_track_trig_mode.py`.
- Source and firmware details: [`overlay/modules/track-trig-mode/`](../overlay/modules/track-trig-mode/).
