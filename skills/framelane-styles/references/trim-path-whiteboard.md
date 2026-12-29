# Trim-path whiteboard

A diagram that draws itself, stroke by stroke, on a clean white board, like a teacher sketching an idea with markers. The signature cue is order: every line appears the way a hand would draw it, and each label arrives only after its line is finished.

- **Palette:** board `#FAFAF7`, marker black `#222222` for structure, blue `#1F5FBF` and red `#D64545` with one meaning each, and a pale yellow highlight `#FFE58A` behind one phrase at most.
- **Type:** `Zilla Slab` for labels and `Libre Franklin` for sentences, 40 to 56 px on a 1920-wide artboard, in sentence case. No handwriting face is verified, so do not imitate one.
- **Timing:** strokes draw one at a time, each over 0.6 to 1.2 seconds and an arrowhead in about 0.3; a label fades in over 0.3 seconds as its stroke ends; the finished diagram holds for its reading time.

## Making it in FrameLane

- Every stroke is a layer with no fill and an `enabled` `stroke`, its `cap` round, and a `trim` from 0 to 0. A `property` op takes `trim.end` to 100 while the stroke draws: only a `shape` with open paths exports it (SF-R730).
- A line, a circle and a box are each a `shape` with one open path. A closed outline ends where it began, `closed` false. An arrow is a shaft, then a separate short head path.
- A dotted connector adds a `dash`; the trim applies before the dash, so the pattern does not crawl while it draws.
- A highlight is a translucent yellow rect behind the words, revealed with `mask_reveal_in` and `zoom_content` false (SF-R646).

## Where it goes wrong

- A filled shape: the trim draws the outline, but a fill appears at once, so leave the fill out.
- Arrows drawn from the head back to the tail: a path draws in the order its points are written, so start it at the tail.
- Everything drawing at once: stagger the strokes.
- Trim values written as fractions: `trim.end` runs from 0 to 100, a percent of the path's length.

A complete eight-second example:

```json
{
  "version": 9,
  "artboards": [{
    "id": "main", "width": 1920, "height": 1080, "duration": 2880000, "frame_duration": 12000,
    "background": {"color": "#FAFAF7"},
    "layers": [
      {"type": "rect", "id": "highlight", "x": 1344, "y": 778, "width": 560, "height": 70, "fill": {"color": "#FFE58A"}},
      {"type": "shape", "id": "idea-circle", "x": 480, "y": 540, "width": 320, "height": 320, "paths": [{"closed": false, "points": [{"anchor": {"x": 0.5, "y": 0}, "out": {"x": 0.776, "y": 0}}, {"anchor": {"x": 1, "y": 0.5}, "in": {"x": 1, "y": 0.224}, "out": {"x": 1, "y": 0.776}}, {"anchor": {"x": 0.5, "y": 1}, "in": {"x": 0.776, "y": 1}, "out": {"x": 0.224, "y": 1}}, {"anchor": {"x": 0, "y": 0.5}, "in": {"x": 0, "y": 0.776}, "out": {"x": 0, "y": 0.224}}, {"anchor": {"x": 0.5, "y": 0}, "in": {"x": 0.224, "y": 0}}]}], "stroke": {"enabled": true, "color": "#222222", "weight": 6, "cap": "round"}, "trim": {"start": 0, "end": 0}},
      {"type": "shape", "id": "arrow-shaft", "x": 960, "y": 540, "width": 480, "height": 8, "paths": [{"closed": false, "points": [{"anchor": {"x": 0, "y": 0.5}}, {"anchor": {"x": 1, "y": 0.5}}]}], "stroke": {"enabled": true, "color": "#1F5FBF", "weight": 6, "cap": "round", "join": "round"}, "trim": {"start": 0, "end": 0}},
      {"type": "shape", "id": "arrow-head", "x": 1180, "y": 540, "width": 40, "height": 80, "paths": [{"closed": false, "points": [{"anchor": {"x": 0, "y": 0}}, {"anchor": {"x": 1, "y": 0.5}}, {"anchor": {"x": 0, "y": 1}}]}], "stroke": {"enabled": true, "color": "#1F5FBF", "weight": 6, "cap": "round", "join": "round"}, "trim": {"start": 0, "end": 0}},
      {"type": "shape", "id": "result-box", "x": 1440, "y": 540, "width": 400, "height": 280, "paths": [{"closed": false, "points": [{"anchor": {"x": 0, "y": 0}}, {"anchor": {"x": 1, "y": 0}}, {"anchor": {"x": 1, "y": 1}}, {"anchor": {"x": 0, "y": 1}}, {"anchor": {"x": 0, "y": 0}}]}], "stroke": {"enabled": true, "color": "#222222", "weight": 6, "cap": "round", "join": "round"}, "trim": {"start": 0, "end": 0}},
      {"type": "text", "id": "idea-label", "text": "An idea", "x": 480, "y": 540, "width": 280, "height": 80, "font": {"family": "Zilla Slab", "weight": 700}, "size": 52, "fill": {"color": "#222222"}, "align": "center", "vertical_align": "middle"},
      {"type": "text", "id": "result-label", "text": "A plan", "x": 1440, "y": 540, "width": 360, "height": 80, "font": {"family": "Zilla Slab", "weight": 700}, "size": 52, "fill": {"color": "#222222"}, "align": "center", "vertical_align": "middle"},
      {"type": "text", "id": "note", "text": "drawn one stroke at a time", "x": 1344, "y": 778, "width": 560, "height": 70, "font": {"family": "Libre Franklin"}, "size": 40, "fill": {"color": "#222222"}, "align": "center", "vertical_align": "middle"}
    ],
    "operations": [
      {"id": "strokes", "ops": [
        {"type": "property", "id": "circle-draw", "target": "idea-circle", "start": 72000, "end": 432000, "property": "trim.end", "from": 0, "to": 100, "easing": {"name": "smooth"}},
        {"type": "property", "id": "shaft-draw", "target": "arrow-shaft", "start": 576000, "end": 864000, "property": "trim.end", "from": 0, "to": 100, "easing": {"name": "smooth"}},
        {"type": "property", "id": "head-draw", "target": "arrow-head", "start": 864000, "end": 972000, "property": "trim.end", "from": 0, "to": 100, "easing": {"name": "smooth"}},
        {"type": "property", "id": "box-draw", "target": "result-box", "start": 1080000, "end": 1440000, "property": "trim.end", "from": 0, "to": 100, "easing": {"name": "smooth"}}
      ]},
      {"id": "labels", "ops": [
        {"type": "fade_in", "id": "idea-in", "target": "idea-label", "start": 432000, "end": 540000},
        {"type": "fade_in", "id": "result-in", "target": "result-label", "start": 1440000, "end": 1548000},
        {"type": "mask_reveal_in", "id": "highlight-in", "target": "highlight", "start": 1656000, "end": 1872000, "direction": "right", "zoom_content": false, "easing": {"name": "smooth"}},
        {"type": "fade_in", "id": "note-in", "target": "note", "start": 1800000, "end": 1908000}
      ]}
    ]
  }]
}
```
