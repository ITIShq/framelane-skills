# Swiss motion

The International Typographic Style in motion: an asymmetric grid, flush-left grotesque type and flat colour fields that slide into place with mechanical precision. The signature cue is the grid: every edge in the frame lines up with another.

- **Palette:** warm paper `#F2F0EB`, black `#111111` and one signal red `#E30613`. Flat colour only: no gradients, shadows, glows or textures.
- **Type:** `Inter` bold for display and regular for text, or `Archivo Black` for one heavy numeral. Flush left, a `line_height` of 100 to 110, and a steep size jump: display at 140 px or more against 32 to 40 px captions on a 1920-wide artboard.
- **Timing:** quick and exact. Reveals and slides take 0.3 to 0.4 seconds, layers arrive in reading order 0.1 to 0.15 seconds apart, and then everything holds still. No rotation, bounce or scale.

## Making it in FrameLane

- Choose a twelve-column grid inside 6% margins and derive every box from it. `x` is the box centre, so a block whose left edge sits on the 6% margin, 115 px, with a `width` of 883 has its `x` at 557.
- Colour fields and rules are rects with a flat `fill`, revealed with `mask_reveal_in`, a `direction` of down or right and `zoom_content` false: an export refuses it with the default, true (SF-R646).
- Text enters with `slide_in` or `fade_in`, with `align` set to left.
- Break headlines by hand with newlines rather than letting the box wrap them.
- Footage sits in a grid cell, its `fit` `cover`; an `adjust` with `saturation` at -100 gives black-and-white photography, and a `transition` effect such as `sliding_door_horizontal` joins clips.

## Where it goes wrong

- Centred text breaks the grid: align left edges, not centres.
- Left edges that almost line up: compute each box from its column instead of placing it by eye.
- Springy motion: an `overshoot`, `elastic` or `bounce` easing is the opposite of this style, so ease with `slowdown` or `smooth`.
- Decoration creeping in, such as a second accent, a shadow or a rounded corner: remove it. The grid and one red carry the style.

A complete six-second example:

```json
{
  "version": 9,
  "artboards": [{
    "id": "main", "width": 1920, "height": 1080, "duration": 2160000, "frame_duration": 12000,
    "background": {"color": "#F2F0EB"},
    "layers": [
      {"type": "rect", "id": "red-field", "x": 1478, "y": 540, "width": 768, "height": 1080, "fill": {"color": "#E30613"}},
      {"type": "rect", "id": "rule", "x": 557, "y": 248, "width": 883, "height": 6, "fill": {"color": "#111111"}},
      {"type": "text", "id": "display", "text": "Form\nfollows\nfunction", "x": 557, "y": 540, "width": 883, "height": 540, "font": {"family": "Inter", "weight": 700}, "size": 150, "fill": {"color": "#111111"}, "align": "left", "vertical_align": "middle", "line_height": 100},
      {"type": "text", "id": "caption", "text": "A grid, one red, nothing else.", "x": 557, "y": 886, "width": 883, "height": 86, "font": {"family": "Inter"}, "size": 36, "fill": {"color": "#111111"}, "align": "left", "vertical_align": "middle"}
    ],
    "operations": [
      {"id": "fields", "ops": [
        {"type": "mask_reveal_in", "id": "red-in", "target": "red-field", "start": 0, "end": 144000, "direction": "down", "zoom_content": false, "easing": {"name": "slowdown"}},
        {"type": "mask_reveal_in", "id": "rule-in", "target": "rule", "start": 54000, "end": 180000, "direction": "right", "zoom_content": false, "easing": {"name": "slowdown"}}
      ]},
      {"id": "type", "ops": [
        {"type": "slide_in", "id": "display-in", "target": "display", "start": 108000, "end": 252000, "direction": "up", "distance": 40, "easing": {"name": "slowdown"}},
        {"type": "fade_in", "id": "caption-in", "target": "caption", "start": 162000, "end": 288000, "easing": {"name": "slowdown"}}
      ]}
    ]
  }]
}
```
