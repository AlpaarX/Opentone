# Project import

Use **File → Open** to import an `.als` project. Opentone converts Arrangement
tracks and their palette colors, heights/folding, annotations, armed state,
audio references, MIDI notes/loops, clip names/colors/gain/enabled state, static
mixer/send settings, MIDI input channels, fixed meter, locators, arrangement loops,
and volume/pan automation. Audio transposition uses repitch playback; fades are
converted to linear fades. Disabled notes/clips remain editable (select and press
`0` to toggle them). Track height/folding is saved in Opentone projects. It copies only referenced
samples into its working project and leaves the source file untouched. Save creates
an Opentone project, not an `.als` file. Existing Opentone projects still open.

Opentone focuses on Arrangement. Launcher clips, scenes, and clip launching are
intentionally omitted from `.als` import. Legacy clip launcher data in existing native
projects is retained on save, without a launch UI or playback.

The importer skips take lanes/comping, frozen processing, groove,
MIDI/key mappings, external inputs/outputs, custom input/MIDI routing, cyclic
audio output routing, clip/device envelopes, tempo/meter
changes, and independent audio warping. Unsupported devices and
third-party plug-in state are reported; editable source clips are kept. Reverb/Delay and single-sample instruments are mapped to Opentone
counterparts with sound/parameter differences. Up to 32 returns and 4096 notes per MIDI clip are supported. Warped audio plays at original sample speed;
audio loops are split into source-valid clips. Missing samples remain marked.
Audio output destinations for tracks, groups and returns are imported and saved.
Use the track output dropdown to change them. A receiving audio track uses its
In/Auto monitoring setting; group and return inputs remain active. Output cycles
are rejected, and deleted destinations reroute to Main. Unsupported `.als` routes
are reported and mapped to Main. Right-click a send field to choose any return. Return-to-return feedback is delayed one audio block and
bounded to prevent non-finite feedback. Mute/send automation and Bézier curves
are retained. MIDI probability, signed velocity variation and release velocity
are retained; per-note pitch/pressure/timbre curves are sent as MPE to compatible
instruments (15 simultaneous member channels, 48-semitone bend range). Sampler
does not reproduce MPE modulation.
**File → Import notes** shows a report that is saved with the converted project.

Imported projects also retain unsupported devices as inert cards, including the
original device XML
(up to the existing state-size limit), so saving and reopening keeps these entries.
Previously imported sets that discarded those devices need the original `.als` file
reimported to recover the missing entries.

Collect referenced media alongside the source project before moving it to another computer.
