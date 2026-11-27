# Kinetic type

Words are the picture. Short phrases arrive one beat at a time in heavy condensed capitals, each word animated letter by letter and timed to a voice or a music beat. The signature cue is scale contrast: one huge word against small connecting words.

- **Palette:** black `#0A0A0A` and white `#FFFFFF`, plus one hot accent such as `#FF4D1F` for the word that matters. Nothing behind the type but flat colour.
- **Type:** one condensed display face, `Oswald` or `Barlow Condensed` bold in capitals, or `Archivo Black`. On a 1080-wide portrait artboard, key words run 180 to 300 px and connecting words about a third of that.
- **Timing:** a new word or short phrase every 0.4 to 0.8 seconds, entrances of 0.3 to 0.5 seconds, and a final line that holds for its full reading time before anything leaves.

## Making it in FrameLane

- Give each word or phrase its own text layer, so each gets its own size, place and entrance.
- Letter-by-letter entrances are `text_in` ops split by `letters`. Each letter runs for `node_duration`, and the next starts `offset` later. For an export use `appear` or a `custom_in` from `opacity` or `scale`: `slide_and_fade`, `scale` and `blur`, as below, don't render yet (SF-R545).
- An `offset` well below the `node_duration` overlaps the letters, so a long word still lands on the beat.
- For speech, captions from transcript word times do the same word by word, once their `animator` renders (SF-R570).
- To flip the ground between sections, `show` a full-frame rect of the other colour under the type on the beat.

## Where it goes wrong

- Letters clipped at the box edge: letter moves overshoot, so give each text box spare room and check a server frame.
- Unreadable pace: a word on screen for less than about 0.3 seconds is a flicker, so merge it with a neighbour.
- Too many entrance styles: choose two effects for the whole piece and repeat them.
- A `slide_and_fade` without its `travel_distance` and `slide_direction` is refused: every effect stores what it draws.
- Stacking two entrances on one word: one `text_in` per layer, then stillness.

A complete five-second portrait example:

```json
{
  "version": 9,
  "artboards": [{
    "id": "main", "width": 1080, "height": 1920, "duration": 1800000, "frame_duration": 12000,
    "background": {"color": "#0A0A0A"},
    "layers": [
      {"type": "text", "id": "word-1", "text": "STOP", "x": 540, "y": 653, "width": 950, "height": 346, "font": {"family": "Oswald", "weight": 700}, "size": 280, "fill": {"color": "#FFFFFF"}, "align": "center", "vertical_align": "middle"},
      {"type": "text", "id": "word-2", "text": "SCROLLING", "x": 540, "y": 960, "width": 950, "height": 230, "font": {"family": "Oswald", "weight": 700}, "size": 180, "fill": {"color": "#FFFFFF"}, "align": "center", "vertical_align": "middle"},
      {"type": "text", "id": "word-3", "text": "AND", "x": 540, "y": 1171, "width": 950, "height": 96, "font": {"family": "Oswald", "weight": 700}, "size": 72, "fill": {"color": "#FFFFFF"}, "align": "center", "vertical_align": "middle"},
      {"type": "text", "id": "word-4", "text": "LOOK", "x": 540, "y": 1382, "width": 950, "height": 346, "font": {"family": "Oswald", "weight": 700}, "size": 280, "fill": {"color": "#FF4D1F"}, "align": "center", "vertical_align": "middle"}
    ],
    "operations": [
      {"id": "words", "ops": [
        {"type": "text_in", "id": "w1-in", "target": "word-1", "start": 0, "effect": "slide_and_fade", "node_duration": 108000, "offset": 14400, "split": "letters", "node_easing": {"name": "natural"}, "travel_distance": 50, "slide_direction": "up"},
        {"type": "text_in", "id": "w2-in", "target": "word-2", "start": 216000, "effect": "slide_and_fade", "node_duration": 108000, "offset": 14400, "split": "letters", "node_easing": {"name": "natural"}, "travel_distance": 50, "slide_direction": "up"},
        {"type": "text_in", "id": "w3-in", "target": "word-3", "start": 432000, "effect": "fade", "node_duration": 72000, "offset": 7200, "split": "letters", "node_easing": {"name": "natural"}},
        {"type": "text_in", "id": "w4-in", "target": "word-4", "start": 576000, "effect": "scale", "node_duration": 126000, "offset": 18000, "split": "letters", "node_easing": {"name": "natural"}, "scale": 0}
      ]}
    ]
  }]
}
```
