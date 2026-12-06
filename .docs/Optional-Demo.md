# Optional demo

**House 4 — Keijiro Takahashi** is an eight-bar [public MIDI sketch](https://github.com/keijiro/music/tree/master/Sketches/House%204%20Project).
It uses three native Operator synth instances for chords, bass and kick, nested
drum racks, Note Length, Dynamic Tube, Saturator and a kick-sidechained compressor.
The local MIDI-only adaptation omits two recorded Vengeance drum-loop tracks
whose samples are absent from the public repository, and omits unused launcher clips.
The demo has no recorded audio clips, external VST/AU devices, or rendered stems.
Press **Space** to play the loop. MIDI notes and native device controls remain editable.

The author's repository specifies **private use only**. The set is installed
outside this repository and must not be bundled with Opentone releases.
Run `python3 tools/install_demo.py` to download the reviewed set and prepare the
MIDI-only adaptation. It installs under the JUCE user application data directory
(`~/.config` on Linux, `~/Library` on macOS): `Opentone/Demo/House 4/House 4.als`.
The installed local adaptation repairs two kick receive-note mappings to 36/60;
the downloaded original is retained alongside it as `House 4.original.als`.
Open the installed set manually to try it. **File → New** creates a blank project.
Save a copy to keep edits.
