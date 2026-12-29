# Hologram HUD

A heads-up display from science fiction: thin cyan line work, rings and brackets floating over a blue-black field, monospace readouts that count up and type themselves, and slow rotation. The signature cue is that everything is drawn in light, as strokes rather than solid panels, with one warm warning colour.

- **Palette:** field `#03070D`; cyan `#3DE0FF` for lines and type; the same cyan at about a third of its opacity, `#3DE0FF59`, for secondary marks; and amber `#FFB547` for warnings only. Any panel stays under 10% opacity.
- **Type:** `IBM Plex Mono` in capitals, 22 to 36 px on a 1920-wide artboard with a `letter_spacing` of 10 to 20, and large readouts up to about 72 px bold.
- **Timing:** brisk and mechanical. Lines draw on in 0.3 to 0.6 seconds, readouts settle within 1.5 seconds, and an ambient ring turns slowly the whole time. Nothing bounces.

## Making it in FrameLane

- Line work is layers with an `enabled` `stroke` and no fill, drawn on by a `property` op taking `trim.end` from 0 to 100. A ring that draws on is a `shape` whose open path ends where it began (SF-R730); ticks are a thicker `shape` stroke's `dash`.
- The glow is a second copy of a stroke underneath it, five or six times wider in faint cyan; check a server frame.
- Ambient rotation is one slow `rotate` op on a dashed ring, spanning the whole piece.
- Readouts are a `counter` op on a text layer with `tabular_numbers`, its `easing` `custom` or none (SF-R1406); labels type on with an `appear` `text_in` split by `letters`.
- Over footage, set `blend_mode` to `screen` on the line work and add a low-intensity `look` such as `rgb_split` to the video.

## Where it goes wrong

- Solid panels turn the display into a dashboard: keep fills nearly transparent and let strokes carry it.
- Hairlines that drop out: a stroke thinner than a pixel vanishes, so keep line work at 2 px or more.
- Several loops at once: keep one ambient rotation and let everything else settle.
- A readout that jitters while it counts: set `tabular_numbers`.

A complete six-second example:

```json
{
  "version": 9,
  "artboards": [{
    "id": "main", "width": 1920, "height": 1080, "duration": 2160000, "frame_duration": 12000,
    "background": {"color": "#03070D"},
    "layers": [
      {"type": "shape", "id": "ring-glow", "x": 960, "y": 540, "width": 520, "height": 520, "paths": [{"closed": false, "points": [{"anchor": {"x": 0.5, "y": 0}, "out": {"x": 0.776, "y": 0}}, {"anchor": {"x": 1, "y": 0.5}, "in": {"x": 1, "y": 0.224}, "out": {"x": 1, "y": 0.776}}, {"anchor": {"x": 0.5, "y": 1}, "in": {"x": 0.776, "y": 1}, "out": {"x": 0.224, "y": 1}}, {"anchor": {"x": 0, "y": 0.5}, "in": {"x": 0, "y": 0.776}, "out": {"x": 0, "y": 0.224}}, {"anchor": {"x": 0.5, "y": 0}, "in": {"x": 0.224, "y": 0}}]}], "stroke": {"enabled": true, "color": "#3DE0FF59", "weight": 18}, "trim": {"start": 0, "end": 0}},
      {"type": "shape", "id": "ring", "x": 960, "y": 540, "width": 520, "height": 520, "paths": [{"closed": false, "points": [{"anchor": {"x": 0.5, "y": 0}, "out": {"x": 0.776, "y": 0}}, {"anchor": {"x": 1, "y": 0.5}, "in": {"x": 1, "y": 0.224}, "out": {"x": 1, "y": 0.776}}, {"anchor": {"x": 0.5, "y": 1}, "in": {"x": 0.776, "y": 1}, "out": {"x": 0.224, "y": 1}}, {"anchor": {"x": 0, "y": 0.5}, "in": {"x": 0, "y": 0.776}, "out": {"x": 0, "y": 0.224}}, {"anchor": {"x": 0.5, "y": 0}, "in": {"x": 0.224, "y": 0}}]}], "stroke": {"enabled": true, "color": "#3DE0FF", "weight": 3}, "trim": {"start": 0, "end": 0}},
      {"type": "shape", "id": "tick-ring", "x": 960, "y": 540, "width": 600, "height": 600, "paths": [{"closed": true, "points": [{"anchor": {"x": 0.5, "y": 0}, "in": {"x": 0.224, "y": 0}, "out": {"x": 0.776, "y": 0}}, {"anchor": {"x": 1, "y": 0.5}, "in": {"x": 1, "y": 0.224}, "out": {"x": 1, "y": 0.776}}, {"anchor": {"x": 0.5, "y": 1}, "in": {"x": 0.776, "y": 1}, "out": {"x": 0.224, "y": 1}}, {"anchor": {"x": 0, "y": 0.5}, "in": {"x": 0, "y": 0.776}, "out": {"x": 0, "y": 0.224}}]}], "stroke": {"enabled": true, "color": "#3DE0FF59", "weight": 10, "dash": [3, 18]}},
      {"type": "text", "id": "readout", "text": "0", "x": 960, "y": 540, "width": 400, "height": 100, "font": {"family": "IBM Plex Mono", "weight": 700}, "size": 72, "fill": {"color": "#3DE0FF"}, "align": "center", "vertical_align": "middle", "tabular_numbers": true},
      {"type": "text", "id": "label", "text": "SIGNAL STRENGTH", "x": 960, "y": 640, "width": 520, "height": 50, "font": {"family": "IBM Plex Mono"}, "size": 28, "fill": {"color": "#3DE0FF"}, "align": "center", "vertical_align": "middle", "letter_spacing": 15},
      {"type": "text", "id": "warning", "text": "LINK UNSTABLE", "x": 960, "y": 880, "width": 520, "height": 50, "font": {"family": "IBM Plex Mono"}, "size": 28, "fill": {"color": "#FFB547"}, "align": "center", "vertical_align": "middle", "letter_spacing": 15}
    ],
    "operations": [
      {"id": "draw-on", "ops": [
        {"type": "property", "id": "glow-draw", "target": "ring-glow", "start": 0, "end": 180000, "property": "trim.end", "from": 0, "to": 100, "easing": {"name": "slowdown"}},
        {"type": "property", "id": "ring-draw", "target": "ring", "start": 0, "end": 180000, "property": "trim.end", "from": 0, "to": 100, "easing": {"name": "slowdown"}}
      ]},
      {"id": "readouts", "ops": [
        {"type": "counter", "id": "readout-count", "target": "readout", "start": 144000, "end": 648000, "from": 0, "to": 87, "decimals": 0, "suffix": "%", "easing": {"name": "custom", "points": [{"x": 0, "y": 0, "out": {"x": 0.16, "y": 1}}, {"x": 1, "y": 1, "in": {"x": 0.3, "y": 1}}]}},
        {"type": "text_in", "id": "label-in", "target": "label", "start": 180000, "effect": "appear", "node_duration": 12000, "offset": 12000, "split": "letters"},
        {"type": "fade_in", "id": "warning-in", "target": "warning", "start": 900000, "end": 1008000}
      ]},
      {"id": "ambient", "ops": [
        {"type": "rotate", "id": "tick-turn", "target": "tick-ring", "start": 0, "end": 2160000, "to": 135}
      ]}
    ]
  }]
}
```
