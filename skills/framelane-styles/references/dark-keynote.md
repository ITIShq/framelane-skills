# Dark keynote

A stage presentation recorded as video: one statement at a time, set large in white on a near-black field lit by a soft central glow. The signature cue is restraint. A single accent colour appears once per frame, and nothing moves while the viewer reads.

- **Palette:** background `#0B0E14` lifted to `#1B2230` at the centre, statements in `#F5F7FA`, labels in `#8B95A7`, and one accent, `#5B8CFF` here or the brand's primary. Never two accents in one frame.
- **Type:** `Inter` only. Statements bold at 96 to 120 px on a 1920-wide artboard, eight words at most. Labels regular at 32 to 40 px, in capitals, with a `letter_spacing` of 10 to 15.
- **Timing:** one idea per beat, held for its reading time plus a breath. Entrances are fades or short slides of 0.5 to 0.7 seconds; no bounces, spins or loops.

## Making it in FrameLane

- The stage light is the artboard's `background`: a fill whose `gradient` has `type` `radial`, centred, with two close stops.
- Statements are text layers with a `fade_in` or `slide_in` op and, when the next beat replaces them, a `fade_out` that ends where the next one begins.
- Colour one word with a `runs` entry over its characters, its `style` filling it with the accent.
- A thin accent rule is a `rect` with a flat `fill`.
- A product still takes a slow `scale` op for a push in; overlapping footage beats join with a `transition` effect such as `cross_dissolve`.

## Where it goes wrong

- Several statements on screen at once: split them into beats rather than shrinking the type.
- Accent creep, where every label and rule turns blue: keep the accent to one layer per frame.
- Labels that sink into the background in the export: keep them at `#8B95A7` or lighter here, and check a server frame.
- Sluggish pacing: keep fades under 0.7 seconds and move on once the reading time is met.
- A stage light so strong it reads as a spotlight on nothing: keep the centre stop within a few shades of the edge.

A complete nine-second example:

```json
{
  "version": 9,
  "artboards": [{
    "id": "main", "width": 1920, "height": 1080, "duration": 3240000, "frame_duration": 12000,
    "background": {"gradient": {"type": "radial", "stops": [{"offset": 0, "color": "#1B2230"}, {"offset": 1, "color": "#0B0E14"}]}},
    "layers": [
      {"type": "text", "id": "eyebrow", "text": "PRODUCT UPDATE", "x": 960, "y": 356, "width": 1152, "height": 86, "font": {"family": "Inter"}, "size": 34, "fill": {"color": "#8B95A7"}, "align": "center", "vertical_align": "middle", "letter_spacing": 12},
      {"type": "rect", "id": "accent-rule", "x": 960, "y": 410, "width": 77, "height": 4, "fill": {"color": "#5B8CFF"}},
      {"type": "text", "id": "statement-1", "text": "One clear idea per slide", "x": 960, "y": 540, "width": 1613, "height": 173, "font": {"family": "Inter", "weight": 700}, "size": 112, "fill": {"color": "#F5F7FA"}, "align": "center", "vertical_align": "middle"},
      {"type": "text", "id": "statement-2", "text": "Then let it breathe", "x": 960, "y": 540, "width": 1613, "height": 173, "font": {"family": "Inter", "weight": 700}, "size": 112, "fill": {"color": "#F5F7FA"}, "align": "center", "vertical_align": "middle", "runs": [{"start": 12, "end": 19, "style": {"fill": {"color": "#5B8CFF"}}}]}
    ],
    "operations": [
      {"id": "stage", "ops": [
        {"type": "fade_in", "id": "eyebrow-in", "target": "eyebrow", "start": 0, "end": 216000, "easing": {"name": "smooth"}},
        {"type": "fade_in", "id": "rule-in", "target": "accent-rule", "start": 0, "end": 216000, "easing": {"name": "smooth"}}
      ]},
      {"id": "beats", "ops": [
        {"type": "fade_in", "id": "s1-in", "target": "statement-1", "start": 108000, "end": 324000, "easing": {"name": "smooth"}},
        {"type": "fade_out", "id": "s1-out", "target": "statement-1", "start": 1404000, "end": 1620000, "easing": {"name": "smooth"}},
        {"type": "fade_in", "id": "s2-in", "target": "statement-2", "start": 1620000, "end": 1836000, "easing": {"name": "smooth"}}
      ]}
    ]
  }]
}
```
