# User guide

Opentone starts with a blank project. Choose audio and MIDI inputs under
**File → Settings → Audio**. Audio import supports WAV, AIFF, FLAC and MP3.

## Transport

The compact transport includes Link network tempo/phase synchronization (right-click
Link for shared Start/Stop), tap tempo, meter and loop-position editing, punch recording,
MIDI overdub, mixer automation recording, follow playback, draw mode, major/minor scale
highlighting, and a simple sixteenth-note swing amount. Cue/metronome volume currently shares the main
output pair. MIDI/Key mapping mode overlays available controls: click a control, then
move an absolute MIDI CC, play a MIDI note, or press a key. Right-click a mapped control
to remove its assignment. External plug-in device buttons offer a parameter picker.
Mappings, cue level, scale and swing settings are saved in native projects;
older formats remain readable. Existing projects keep their saved send levels; new
tracks start with their return sends at silence. The arrangement ruler stays fixed while
tracks scroll, and the grid's shaded sections adapt to zoom.

## Controls

- **Cmd/Ctrl+T / Shift+T:** add audio / MIDI tracks.
- **Tab:** switch between Arrangement and Mixer.
- **Double-click a MIDI clip header / `~`:** open the piano roll.
- **Cmd/Ctrl+L:** loop the selected region; drag the loop brace to adjust it.
- **Record:** arm tracks beside Solo, then press the transport Record button.
- **Automation:** use the button above tracks; click to add points and drag to select or move them.
- **Cmd/Ctrl+C, X, V, D / Delete:** copy, cut, paste, duplicate or delete automation points.
- **Double-click volume or pan:** reset to 0 dB or center.

Select Master to add effects to its Device View. Device power controls are green
when enabled. UI colors are editable under **Settings → Appearance**.

Recording currently captures MIDI notes and velocity; controller automation and
pedals are not recorded. MIDI takes stop at 512 notes, and arrangement looping
pauses during recording.

## Return tracks

New projects include **A Reverb** and **B Delay**, both fully wet. Audio and MIDI
tracks have post-fader A/B sends (new tracks default to silence, adjustable up to +6 dB). Returns have volume, pan, mute,
solo, meters, effects, and volume/pan automation; they stay above Master in the
arrangement. Return-to-return feedback uses a one-block delay.

## Track groups

Cmd/Ctrl-click or Shift-click track headers to select tracks, then use
**Cmd/Ctrl+G** or **Edit → Group tracks**. **Cmd/Ctrl+Shift+G** ungroups them.
Groups can contain audio/MIDI tracks and nested groups. Fold buttons hide their
members; group lanes show member clip overviews. Members route through the group's
volume, pan, effects and sends. Mute/solo respect the hierarchy. Drag headers onto
a group to move them in, or onto an ungrouped track/empty timeline to move them
out; the header context menu also has **Move out of group**. Group deletion removes
its members; Group/Ungroup/membership changes support Undo. Copying/duplicating a
group copies its members, devices and clips.

Folded groups show a compact arrangement overview of their child tracks. Hold Alt/Option before dragging a clip header or piano-roll note to copy the selection; dragging selected regions copies only the selected portions. Escape cancels the drag, and Undo reverses it in one step.
