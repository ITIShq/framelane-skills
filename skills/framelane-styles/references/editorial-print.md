# Editorial print

The calm authority of a magazine spread: a large serif headline, an italic standfirst, generous margins, hairline rules and a small sans byline on warm paper. The signature cue is the contrast between a high-contrast display serif and tiny, widely tracked labels, with white space doing the rest.

- **Palette:** paper `#F4EFE6`, ink `#1C1A17`, a softer ink `#3A3631` for secondary lines, and one muted accent, oxblood `#8A2B2B`, for section labels and rules only.
- **Type:** `Playfair Display` bold for headlines at 96 to 130 px on a 1920-wide artboard; `Source Serif 4` or `Lora` in italic for the standfirst at 40 to 48 px; `Libre Franklin` capitals at 24 to 28 px, with a `letter_spacing` of 12 to 15, for labels and bylines. Everything flush left on one column, with a headline `line_height` of about 110.
- **Timing:** slow and quiet. Fades of 0.6 to 0.9 seconds, rules drawn over about a second, beats of five seconds or more; no bounces and no per-letter motion.

## Making it in FrameLane

- Hairline rules are stroked shape layers with no fill, drawn on by a `property` op taking `trim.end` from 0 to 100.
- Text enters with `fade_in`, the standfirst about half a second after the headline. Italic is the font's `style` set to italic.
- Photographs sit in the column as image or video layers whose box matches the source aspect. Soften them with an `adjust` effect, `saturation` around -15 and a little `contrast`; a `look` effect such as `filmic` gives a printed-photo grade.
- Between photographs, overlap a `fade_out` and a `fade_in`.

## Where it goes wrong

- Thin serif strokes shimmer or break up after compression: keep serif text at 40 px or more and set anything smaller in `Libre Franklin`.
- Weight contrast that never appears: the families draw a regular and a bold face, so contrast comes from the face and the size, not from 300 against 500.
- Crowding: keep at least an 8% margin and one headline per frame.
- Italic everywhere: keep it for the standfirst and quotations.

A complete eight-second example:

```json
{
  "version": 9,
  "artboards": [{
    "id": "main", "width": 1920, "height": 1080, "duration": 2880000, "frame_duration": 12000,
    "background": {"color": "#F4EFE6"},
    "layers": [
      {"type": "text", "id": "label", "text": "THE LONG READ", "x": 557, "y": 238, "width": 883, "height": 54, "font": {"family": "Libre Franklin"}, "size": 26, "fill": {"color": "#8A2B2B"}, "align": "left", "vertical_align": "middle", "letter_spacing": 13},
      {"type": "shape", "id": "rule", "x": 557, "y": 284, "width": 883, "height": 4, "paths": [{"points": [{"anchor": {"x": 0, "y": 0.5}}, {"anchor": {"x": 1, "y": 0.5}}]}], "stroke": {"enabled": true, "color": "#8A2B2B", "weight": 2}, "trim": {"start": 0, "end": 0}},
      {"type": "text", "id": "headline", "text": "The quiet craft\nof slow pages", "x": 557, "y": 475, "width": 883, "height": 302, "font": {"family": "Playfair Display", "weight": 700}, "size": 110, "fill": {"color": "#1C1A17"}, "align": "left", "vertical_align": "middle", "line_height": 110},
      {"type": "text", "id": "standfirst", "text": "Why the best stories still make room to breathe.", "x": 557, "y": 718, "width": 883, "height": 130, "font": {"family": "Source Serif 4", "style": "italic"}, "size": 44, "fill": {"color": "#3A3631"}, "align": "left", "vertical_align": "middle"},
      {"type": "text", "id": "byline", "text": "WORDS BY A. WRITER", "x": 557, "y": 842, "width": 883, "height": 54, "font": {"family": "Libre Franklin"}, "size": 26, "fill": {"color": "#3A3631"}, "align": "left", "vertical_align": "middle", "letter_spacing": 13}
    ],
    "operations": [
      {"id": "page", "ops": [
        {"type": "fade_in", "id": "label-in", "target": "label", "start": 0, "end": 252000, "easing": {"name": "smooth"}},
        {"type": "property", "id": "rule-draw", "target": "rule", "start": 72000, "end": 432000, "property": "trim.end", "from": 0, "to": 100, "easing": {"name": "smooth"}},
        {"type": "fade_in", "id": "headline-in", "target": "headline", "start": 144000, "end": 432000, "easing": {"name": "smooth"}},
        {"type": "fade_in", "id": "standfirst-in", "target": "standfirst", "start": 324000, "end": 612000, "easing": {"name": "smooth"}},
        {"type": "fade_in", "id": "byline-in", "target": "byline", "start": 468000, "end": 720000, "easing": {"name": "smooth"}}
      ]}
    ]
  }]
}
```
