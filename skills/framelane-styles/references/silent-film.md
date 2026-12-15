# Silent film

Early cinema before synchronized sound: grainy black-and-white footage under a soft vignette, dips to black between shots, and dialogue carried by intertitle cards of pale serif text in a ruled frame on black. The signature cue is the intertitle between shots.

- **Palette:** monochrome only. Black `#0B0B0B` and paper white `#EFE9DC` for cards and frames; a light sepia tone is the one permitted tint, and there are no colour accents.
- **Type:** `Playfair Display` or `Lora`, 64 to 88 px on a 1920-wide artboard, centred, a dozen words at most per card, inside a double-ruled frame.
- **Timing:** cards hold for their reading time plus a second; shots last three to six seconds; shots change with a dip to black or an iris.

## Making it in FrameLane

- Set `frame_duration` to 15000, 24 frames a second.
- Grade each clip in its `effects`, in order: a `look` such as `dusty_film`; then an `adjust` with `saturation` at -100, `contrast` around 15 and `vignette` around 45; then a sepia `tint`, last.
- Switch each clip's sound off with `audio_enabled`; a piano bed, if wanted, is an audio layer from the person's own library.
- A dip to black is a `fade_out` on one shot and a `fade_in` on the next over the black background. An iris between overlapping shots is a `transition` effect of `circle_open`, which previews only until the render farm draws transitions (SF-R614 stage B).
- A card is centred text on the black background, framed by two rects with a `stroke` and no fill, all shown for the card's time.

## Where it goes wrong

- Flicker faked with the `strobe` look: it reads as a fault and can trouble viewers who are sensitive to flashing. Grain holds still between frames (SF-R750).
- Crushed blacks that hide faces: check a dark shot in a server frame and lower `contrast` before adding more grain.
- Plain grey where sepia was meant: the `tint` belongs after the `adjust` that removes the colour.
- A modern sans serif, a lower third or a colour accent: each of these breaks the period.

A complete ten-second example:

```json
{
  "version": 9,
  "assets": [
    {"id": "asset_shot_1", "type": "video", "duration": 1440000, "width": 1920, "height": 1080},
    {"id": "asset_shot_2", "type": "video", "duration": 1440000, "width": 1920, "height": 1080}
  ],
  "artboards": [{
    "id": "main", "width": 1920, "height": 1080, "duration": 3600000, "frame_duration": 15000,
    "background": {"color": "#0B0B0B"},
    "layers": [
      {"type": "video", "id": "shot-1", "asset": "asset_shot_1", "audio_enabled": false, "x": 960, "y": 540, "width": 1920, "height": 1080, "effects": [{"type": "look", "params": {"name": "dusty_film", "intensity": 60}}, {"type": "adjust", "params": {"saturation": -100, "contrast": 15, "vignette": 45}}, {"type": "tint", "params": {"color": "#E8D9BC"}}]},
      {"type": "video", "id": "shot-2", "asset": "asset_shot_2", "audio_enabled": false, "x": 960, "y": 540, "width": 1920, "height": 1080, "effects": [{"type": "look", "params": {"name": "dusty_film", "intensity": 60}}, {"type": "adjust", "params": {"saturation": -100, "contrast": 15, "vignette": 45}}, {"type": "tint", "params": {"color": "#E8D9BC"}}]},
      {"type": "rect", "id": "card-frame-outer", "x": 960, "y": 540, "width": 1344, "height": 648, "stroke": {"color": "#EFE9DC", "weight": 4}},
      {"type": "rect", "id": "card-frame-inner", "x": 960, "y": 540, "width": 1296, "height": 600, "stroke": {"color": "#EFE9DC", "weight": 2}},
      {"type": "text", "id": "card-text", "text": "The train was late,\nand so was the letter.", "x": 960, "y": 540, "width": 1152, "height": 389, "font": {"family": "Playfair Display"}, "size": 80, "fill": {"color": "#EFE9DC"}, "align": "center", "vertical_align": "middle"}
    ],
    "operations": [
      {"id": "shots", "ops": [
        {"type": "play_video", "id": "shot-1-play", "target": "shot-1", "start": 0, "end": 1260000, "offset": 0},
        {"type": "fade_out", "id": "shot-1-dip", "target": "shot-1", "start": 1116000, "end": 1260000},
        {"type": "play_video", "id": "shot-2-play", "target": "shot-2", "start": 2340000, "end": 3600000, "offset": 0},
        {"type": "fade_in", "id": "shot-2-up", "target": "shot-2", "start": 2340000, "end": 2484000}
      ]},
      {"id": "card", "ops": [
        {"type": "show", "id": "outer-on", "target": "card-frame-outer", "start": 1260000},
        {"type": "hide", "id": "outer-off", "target": "card-frame-outer", "start": 2340000},
        {"type": "show", "id": "inner-on", "target": "card-frame-inner", "start": 1260000},
        {"type": "hide", "id": "inner-off", "target": "card-frame-inner", "start": 2340000},
        {"type": "show", "id": "text-on", "target": "card-text", "start": 1260000},
        {"type": "hide", "id": "text-off", "target": "card-text", "start": 2340000}
      ]}
    ]
  }]
}
```
