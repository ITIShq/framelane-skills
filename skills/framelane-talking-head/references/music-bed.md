# Music bed

One instrumental track under the whole video, kept well below the voice. The bed is a track the person owns, from their workspace (`list_assets`) or a file they supply, added with `create_upload`, and confirming the right to use it is theirs; or one made for them with a music task.

## Choosing the track

- The person's request wins, whether it names a track, a mood, or no music at all.
- Otherwise write a one-sentence brief, in English, from the opening minute of kept speech and the scene titles. Give the mood in two or three adjectives, one to three instruments, the tempo or the way the energy moves, and a theme tied to the topic. For example: "Calm and quietly hopeful, felt piano and brushed drums at a walking pace that lifts for the last scene, for a video about building a morning routine."
- Before sourcing a new track, look for a close match among the person's assets and reuse it.
- With no match, that sentence can be the prompt of a music task: instrumental, and as long as the cut once it is made. Ask before generating a bed the person did not ask for. The track lands in their workspace like any other.
- Use one bed for the whole video, not a new track for each scene.
- When the recording already carries music, such as a sting or a song played on camera, leave those stretches uncut, because a cut inside music jumps audibly, and keep the bed out of them.

## Placing it

- Add the bed after the cut, once the artboard's `duration` is the cut length, so the bed's play op can run to the end.
- The bed is its own audio layer, never mixed into the voice: speech sits at a `volume` of 1; start the bed around 0.12 to 0.18 and listen. There is no automatic ducking.
- The fades run about half a second in and a second out, each shorter than the bed. Linear `property` ops on `volume` write them, as below: up from 0 at the play's start, down to 0 at its end. The render farm draws only that shape, on a layer with one play; a render with any other volume key fails with `render_refused`.
- When the track is shorter than the video, repeat it with several `play_audio` ops on the one layer, back to back, each with its own `offset`. Volume keys don't export on such a layer, so put its fades in the file before upload, or give the first and last repeat a layer of their own. A longer `duration` never extends a source.
- The bed exports through its `play_audio` ops. Leave them uneased: the farm refuses an eased one until it reads the rate ramp.

On a cleaned project of 30 seconds,

```json
{"version":9,"assets":[{"id":"asset_talk","type":"video","duration":14400000,"width":1920,"height":1080}],"artboards":[{"id":"main","width":1920,"height":1080,"duration":10800000,"frame_duration":12000,"background":{"color":"#111827"},"layers":[{"type":"video","id":"talk","asset":"asset_talk","x":960,"y":540,"width":1920,"height":1080}],"operations":[{"id":"talk-cut","ops":[{"type":"play_video","id":"talk-1","target":"talk","start":0,"end":10800000,"offset":720000}]}]}]}
```

this adds a bed from a supplied track for the whole length, keeping the recording in `assets`:

```json-edit
{"if_version":5,"author":"agent","run_id":"talking-head-music","ops":[{"op":"set_assets","assets":[{"id":"asset_talk","type":"video","duration":14400000,"width":1920,"height":1080},{"id":"asset_calm_piano","type":"audio","duration":12960000}]},{"op":"upsert_layer","layer":{"type":"audio","id":"music-bed","asset":"asset_calm_piano","volume":0.14}},{"op":"upsert_op_group","group":{"id":"music","ops":[{"type":"play_audio","id":"music-play","target":"music-bed","start":0,"end":10800000,"offset":0},{"type":"property","id":"music-in","target":"music-bed","property":"volume","start":0,"end":180000,"from":0,"to":0.14},{"type":"property","id":"music-out","target":"music-bed","property":"volume","start":10440000,"end":10800000,"to":0}]}}]}
```

Listen to a stretch where the voice is quiet and one where it is loud before calling the balance right, in an export or with the person; a still frame cannot tell you either.

A mono clip plays 3 dB quieter in the stereo mix than its file (SF-R752). Raise a mono voice by about 3 dB against the bed, or upload it as stereo. An export is stereo only when one of its first ten files with sound, videos included, in the order of the artboard's `layers`, is stereo (SF-R1394): with many mono voices, put the stereo music's layer before them, and start it no more than a second after the tenth of them.
