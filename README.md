# Midular

A MIDI sampler for REAPER, written in JSFX.

Midular treats a MIDI phrase the way Ableton's Simpler or Bitwig's Sampler treat
an audio file: you load a source, map it across the keyboard, and shape it with a
filter, an envelope, warping and looping. The difference is that every stage
operates on **notes** rather than samples — nothing here renders audio, it emits
MIDI for whatever instrument sits after it in the chain.

```
MIDI in ──▶ trigger ──▶ [ mode engine ] ──▶ [ note filter ] ──▶ [ amp envelope ] ──▶ MIDI out
                        classic / one-shot     LP HP BP notch        A D S R
                        slice   / granular
```

## Install

**With ReaPack** (easiest, and it keeps it up to date): Extensions ->
ReaPack -> Import repositories, paste
`https://raw.githubusercontent.com/KallumS/Midular/main/index.xml`,
then Browse packages, find Midular and Install. Install both Midular and Midular - Import MIDI. That link only works
once this has been merged into the main branch.

**By hand:**

1. Copy these four files into `<REAPER resource path>/Effects/Midular/`
   (Options → Show REAPER resource path):

   ```
   Midular.jsfx
   midular_core.jsfx-inc
   midular_engine.jsfx-inc
   midular_ui.jsfx-inc
   ```

   They must stay in the same folder — the `.jsfx-inc` files are imported by name.

2. *Optional:* copy `Data/midular/` into `<REAPER resource path>/Data/` for
   the demo phrase and the **Source File** fallback (see below). Without it
   Midular starts on a small built-in pattern.

3. Copy `Scripts/midular_import.lua` anywhere and add it with
   Actions → Show action list → New action → Load ReaScript.

4. Add **JS: Midular** to a track, ahead of whatever instrument should play the
   notes.

## Importing a phrase

JSFX cannot read `.mid` files or MIDI items itself, so `midular_import.lua`
reads them and hands the notes to the plug-in:

* **Select one or more MIDI items** and run the action — it captures those items,
  including take markers and any project markers inside them.
* **Select nothing** and run the action — it asks for a `.mid` file on disk and
  parses it (format 0 and 1, running status, tempo and time-signature meta
  events, SMPTE or ticks-per-quarter division, marker meta events).

The phrase goes straight into Midular — no dialog, the plug-in just switches to
it. Which Midular gets it:

1. the one whose window is open, else
2. the only one on the selected tracks, else
3. the only one in the project.

With several and none of those deciding, the script asks you to open the one you
want. The phrase is **saved in the project**, so the project plays the same on
any machine and needs no extra files; the header shows it as *In Project*.

**Fallback:** with no Midular in the project, the script saves the phrase as a
`.txt` file in `<resource>/Data/midular/` (format in
[docs/FORMAT.md](docs/FORMAT.md)) instead, for the **Source File** selector.
Picking a file there replaces the current phrase, and it too is then saved in
the project.

## Modes

| Mode | Behaviour |
| --- | --- |
| **Classic** | Polyphonic. Each held key plays the phrase, looping for as long as the key is down. Keys transpose (or repitch, see Key Tracking). |
| **One-Shot** | Monophonic. One trigger plays the phrase from start to finish; note-off is ignored. Retrigger behaviour is Restart, Ignore or Legato. Loops only for a set Loop Count (see Looping). |
| **Slice** | The phrase is chopped and the pieces are laid out from *Map Root* upwards, one slice per key. |
| **Granular** | Up to 256 grains read small windows of the phrase at once, each with its own position, direction and pitch offset. |

### Slicing

Five ways to decide where the cuts go:

* **Divisions** — *n* equal pieces across the region.
* **Beats** — a fixed musical grid (1/32 … 2 bars).
* **Onsets** — note starts, clustered by *Sensitivity*. Low sensitivity groups
  loosely and ignores quiet notes; high sensitivity cuts at every distinct start.
* **Pitch Changes** — a new slice whenever the leading (highest) pitch of an
  onset group changes.
* **Manual Markers** — markers carried in from the import, plus any you place in
  the editor. **Command-click** the piano roll to add one, **right-click** to remove
  the nearest. Edited markers are saved with the project.

### Granular

*Grains* sets how many windows are live at once (1–256) and *Size* how much of
the phrase each one reads. *Spread* decides where they sit — `Even` splits the
region into parallel slots and starts them together, `Random` scatters them,
`Cloud` clusters them around a centre. *Motion* drifts that centre across the
phrase in source-beats per project-beat; *Spray* jitters each new grain.
*Direction* runs grains forwards, backwards, alternating or randomly, and
*Pitch Spread* detunes each one. *Density* is the duty cycle of a grain slot —
below 100% each grain waits before respawning, opening gaps in the cloud.
Grains fade in and out with a raised-cosine velocity window.

## The signal path

**Note filter.** A filter that removes notes instead of frequencies. *Cutoff* is
a note number; *Slope* is how many semitones it takes to fade from full to
silent past the corner; *Width* sets the band for bandpass/notch; *Resonance*
emphasises notes sitting at the corner; *Key Tracking* moves the cutoff with the
played key. Anything whose weight falls below *Threshold* is dropped outright —
the rest just lose velocity. Filtered-out notes are drawn greyed in the roll.

**Amp envelope.** A standard ADSR sampled at each note-on and applied to
velocity, with an *Envelope Curve* control that bends it and an *Envelope Amount* that blends it
against the untouched velocity. Releasing a key plays the phrase out through the
release stage rather than cutting it off.

**Warping.** *Free* plays at the phrase's own recorded tempo, *Sync* locks it to
the project (so 1 source beat = 1 project beat), *Fixed Length* stretches the
whole phrase to a set number of beats. *Speed* multiplies whichever you pick.
Tempo, Speed and Warp changes also apply to keys that are already held.
*Start Mode* chooses between retriggering from the region start and locking to
the project timeline so voices stay phase-aligned to the grid, and *Trigger
Quantize* delays a trigger to the next 1/16 … 1 bar.

**Looping.** *Region Start/Length* trims the part of the phrase that plays at
all; *Loop Start/Length* sets the loop inside it, so playback can run in from
before the loop point the way a sampler does. *Loop Mode* is Forward, Reverse or
Ping-Pong, and *Loop Count* can stop it after *n* passes. One-Shot, and Slice
with Gate set to *Until Slice End*, ignore note-off, so they only loop for a set
Loop Count — at 0 they play the region once instead of looping forever. *Reverse* mirrors the
phrase — the last note plays first and note lengths are preserved.

## Interface

The piano roll shows the loaded phrase with the region shaded, loop bounds in
amber, slice boundaries and their numbers in green, markers in violet, and a
live playhead for every sounding voice or grain. The five tabs below — Play,
Warp and Loop, Amp and Filter, Slice and Granular — hold the controls.

* Drag a knob vertically; hold **Command** (Ctrl on Windows) for fine adjustment.
* **Double-click** a knob to reset it to its default.
* The mouse wheel nudges whatever is under the pointer.
* Click the phrase name in the header to pick a `.txt` phrase from `Data/midular/`.
* **Options → Theme**: the window in any of Kalibre's twenty-one colour
  themes: Midnight Yellow (as it always was), Violet Lime, Crimson Night,
  Obsidian, Porcelain, Cobalt Flare, Emerald Glow, Ember Gold, Frostbite,
  Copper Tide, Plum Gold, Pebble Lemon, Graphite Tangerine, Gunmetal Blue,
  Slate Mint, Ink Azure, Chalk Apricot, Concrete Green, Steel Turquoise, Linen
  Meadow and Silver Lagoon. Porcelain, Pebble Lemon, Chalk Apricot, Concrete
  Green, Linen Meadow and Silver Lagoon are the light ones.
* What a click changes in the window passes from how it was to how it is,
  instead of jumping. **Fades** in the same menu turns them off.

## Notes on behaviour

* The plug-in consumes the notes that trigger it; enable **MIDI Thru** to pass
  them through as well. Other CCs, pitch bend, aftertouch and SysEx always pass.
* The sustain pedal (CC64) holds Midular's voices and is **not** passed on —
  otherwise the instrument would also sustain every generated note and smear the
  phrase. CC120/CC123 or stopping the transport silences everything cleanly.
* **Output Channel** 0 keeps each source note's own channel; 1–16 forces one.
* A `(channel, pitch)` pair can only sound once at a time in MIDI, so a repeat
  of a note that is already sounding emits its note-off first. Up to 512 output
  notes can be sounding at once.

## Tests

JSFX normally only runs inside REAPER. `tests/` carries a small EEL2 interpreter
and JSFX host stub so the engine can be exercised as ordinary code — it loads the
real `.jsfx` and its imports, runs the sections, and inspects the MIDI that comes
out.

```
python3 tests/test_midular.py     # engine, modes, slicing, envelope, filter, UI
lua5.4  tests/test_import.lua      # the importer's Standard MIDI File reader
```

See [tests/README.md](tests/README.md) for what the interpreter does and does not
cover.

## Repository layout

```
Midular.jsfx               plug-in: description, sliders, sections
midular_core.jsfx-inc      memory map, sorting, source loading, slice analysis
midular_engine.jsfx-inc    note pool, envelope, filter, streams, voices, grains
midular_ui.jsfx-inc        @gfx interface
Scripts/midular_import.lua ReaScript importer (MIDI items or .mid files)
Data/midular/default.txt   demo phrase, installed into <resource>/Data/midular/
docs/FORMAT.md              source file format
tests/                      EEL2 interpreter and test suites (development only)
```

## Licence

GPL v3 — see [LICENSE](LICENSE).
