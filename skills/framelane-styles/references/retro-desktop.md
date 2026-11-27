# Retro desktop

A late-1990s desktop as a stage set: grey bevelled windows on teal, a navy title bar, and monospace copy that types itself out ahead of a blinking cursor. The signature cue is the bevel: a light edge on the top and left of each panel, a dark one on the bottom and right.

- **Palette:** desktop `#008080`, window grey `#C0C0C0`, bevel light `#FFFFFF` and dark `#404040`, title bar `#000080`, black text. Hard edges only: no gradients, blur or soft shadows.
- **Type:** `IBM Plex Mono` for everything, 28 to 40 px on a 1920-wide artboard, bold white in title bars.
- **Timing:** things appear rather than glide. Panels pop in at once, text types at about 15 characters a second, and the cursor blinks once a second.

## Making it in FrameLane

- Build a window from three rects in layer order: the dark bevel offset 3 to 4 px down and right, the light bevel offset 2 to 3 px up and left, then the grey face. A navy rect inside the top edge is the title bar.
- Typing is a `text_in` op split by `letters` with the `appear` effect, each letter starting `offset` 24000 ticks, a fifteenth of a second, after the last.
- The cursor is a black rect that `show` and `hide` ops toggle every half second. Its first op is a `show` where the typing ends, so it stays hidden until then.
- In `IBM Plex Mono` each character advances 0.6 × `size`, so a left-aligned line of n characters ends n × 0.6 × `size` pixels past its box's left edge, where the cursor goes.
- Footage inside a window takes the `crt` look.

## Where it goes wrong

- Real operating-system trade dress, such as a product's logo or startup sound: keep the panels generic.
- A cursor that drifts from the text: only a monospace face makes its position computable, so type in `IBM Plex Mono` and check a frame.
- Smooth fades and eased slides look modern: keep moves instant, with `appear` and the toggles.

A complete six-second example:

```json
{
  "version": 9,
  "artboards": [{
    "id": "main", "width": 1920, "height": 1080, "duration": 2160000, "frame_duration": 12000,
    "background": {"color": "#008080"},
    "layers": [
      {"type": "rect", "id": "window-dark", "x": 964, "y": 544, "width": 1152, "height": 576, "fill": {"color": "#404040"}},
      {"type": "rect", "id": "window-light", "x": 957, "y": 537, "width": 1152, "height": 576, "fill": {"color": "#FFFFFF"}},
      {"type": "rect", "id": "window-face", "x": 960, "y": 540, "width": 1150, "height": 574, "fill": {"color": "#C0C0C0"}},
      {"type": "rect", "id": "title-bar", "x": 960, "y": 278, "width": 1138, "height": 40, "fill": {"color": "#000080"}},
      {"type": "text", "id": "title-text", "text": "NOTES.TXT", "x": 960, "y": 278, "width": 1100, "height": 40, "font": {"family": "IBM Plex Mono", "weight": 700}, "size": 28, "fill": {"color": "#FFFFFF"}, "align": "left", "vertical_align": "middle"},
      {"type": "text", "id": "typed", "text": "HELLO, WORLD. LET'S BUILD SOMETHING.", "x": 960, "y": 540, "width": 1100, "height": 60, "font": {"family": "IBM Plex Mono"}, "size": 34, "fill": {"color": "#000000"}, "align": "left", "vertical_align": "middle"},
      {"type": "rect", "id": "cursor", "x": 1158, "y": 540, "width": 18, "height": 40, "fill": {"color": "#000000"}}
    ],
    "operations": [
      {"id": "typing", "ops": [
        {"type": "text_in", "id": "typed-in", "target": "typed", "start": 180000, "effect": "appear", "node_duration": 12000, "offset": 24000, "split": "letters"}
      ]},
      {"id": "cursor-blink", "ops": [
        {"type": "show", "id": "cursor-0", "target": "cursor", "start": 1080000},
        {"type": "hide", "id": "cursor-1", "target": "cursor", "start": 1260000},
        {"type": "show", "id": "cursor-2", "target": "cursor", "start": 1440000},
        {"type": "hide", "id": "cursor-3", "target": "cursor", "start": 1620000},
        {"type": "show", "id": "cursor-4", "target": "cursor", "start": 1800000},
        {"type": "hide", "id": "cursor-5", "target": "cursor", "start": 1980000}
      ]}
    ]
  }]
}
```
