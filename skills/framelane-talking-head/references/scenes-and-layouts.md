# Scenes and layouts

How a cleaned talking-head recording becomes a run of scenes, each with a title and a layout. Work on the cut timeline: build scenes from kept speech only, and place everything in artboard ticks mapped through the play ops that play each word (`craft-speech-editing`).

## Scenes

- One idea per scene, told in 3 to 10 sentences.
- Leave at least 15 seconds between scene starts. A would-be scene that starts sooner is not a scene of its own: demote its title to a sub-heading inside the scene before it.
- The one shorter scene is a full-screen quote card, which holds a single sentence.
- The first scene starts at the artboard's start, and its title is the video's title.
- Plan the scenes as a numbered list that names each scene's first and last sentence. Before building, check that every sentence named exists in the kept speech, that no scene number repeats, and that the scenes run in ascending order without overlapping. When a check fails, repair the plan; never drop the failing scene, and never renumber the scenes after it.

## Titles

- A title is 1 to 6 words in one of three styles: curiosity ("The habit nobody films"), descriptive ("Lighting a small room") or prescriptive ("Script the first line"). Keep one style through the video unless the person asks for another.
- Never "Introduction" or "Conclusion", and no question or exclamation mark.
- Write titles in the video's language, with names and terms spelled as the person's vocabulary spells them.
- A title style the person asks for applies to this project only; it is part of this project's direction once they accept it, not a rule for their other videos.
- A title enters in the pause before its scene's first word. When that pause lasts 1 second or more, the title enters 1 second before the speech; otherwise it enters as the speech starts. Either way it stays for at least its words/3 + 1 seconds (`craft-typography`).

## Layouts

Choose a layout per scene from what the scene says and what the frame already shows. Write the reasoning first, one line per scene: the kind of content (story, demonstration, facts, steps, list, recap, quotable line), what the footage shows, and so the layout. Only then build.

| Layout | Use it for | In FrameLane |
| --- | --- | --- |
| Presenter only | footage that carries the information itself: a screen share, a demonstration, full-frame B-roll | the scene's pieces in a full-frame box; its title, if shown, as a short plated label |
| Presenter + title | stories, openings, moments with little information | full-frame video, with the title as a plated text layer in the upper or lower part of the working region |
| Presenter + text panel | information-rich speech: facts, figures, how-tos, lists; not when the footage itself is informative | the scene's pieces in a half-frame box and a raised-surface panel in the other half, holding the title and two to four short lines |
| Full-screen quote card | one quotable sentence | an opaque full-frame rect above the video, with that sentence in large type; the voice keeps playing underneath |
| Text slide | recaps, calls to action, information with nothing to look at | the same cover rect, with a title and up to four short lines |

The on-screen text setting shifts the mix:

- **Presenter-first:** mostly presenter only and presenter + title; panels only for figures and lists.
- **Balanced** (the default): panels for the information-rich scenes, a quote card for the strongest line or two, and a text slide for a recap or a call to action.
- **Text-heavy:** panels for most scenes that carry information, quote cards for strong lines and slides for recaps; the presenter alone only when the footage is the point.

## Building a layout

The render farm doesn't draw a text `plate` yet (SF-R730 stage 2), so the title below previews in the editor but its render fails with `render_refused`; leave the plate off for an export.

- Text on panels and slides quotes or condenses the kept speech of that scene, in its language. A spoken list becomes a lead-in line and one short line per item.
- Colours, sizes and plates come from `craft-color-and-brand`, `craft-typography` and `craft-layout-and-safe-areas`, or from the project's direction.
- A video layer's `fit` `cover` fills its box and crops the overflow, so a 16:9 recording in a half-frame box shows only about the middle half of the frame. Check that the speaker is inside it, and aim the crop at them with the crop arithmetic in the `reframe` skill.
- After the cut each kept stretch is a piece, a video layer of its own with one play op, so a scene's layout is the box its pieces play in: send each piece whole with `upsert_layer` and the box that scene needs. The presenter's box changes only where one piece ends and the next begins, and each piece keeps its box through later plans.
- When a scene boundary falls inside a piece, split the piece there first: `plan_cut` with `split_at`, the artboard time of the pause at the boundary in seconds. It removes and moves nothing, and the split stays through later plans. Then give the new piece the next scene's box.
- A video's play op draws through its `end` tick, so when another video layer takes over at the same moment, end the first op one tick earlier and no frame shows both. The pieces of a cut already meet that way.
- A panel, title or cover that appears mid-video comes in with an In, or with a `show` op where it appears; a `hide` op takes it away where it goes.
- On a portrait artboard, stack instead of splitting the width: the presenter's layer above, the panel below.

This landscape example shows three scenes after a cleanup whose plan kept three pieces. The first is presenter + title, carrying the video's title; the second is presenter + text panel, its piece in the left half; the third is a quote card over the last piece, whose sound keeps playing. The asset is illustrative.

```json
{
  "version": 9,
  "assets": [{"id": "asset_talk", "type": "video", "duration": 14400000, "width": 1920, "height": 1080}],
  "artboards": [{
    "id": "main", "width": 1920, "height": 1080, "duration": 12960000, "frame_duration": 12000,
    "background": {"color": "#111827"},
    "layers": [
      {"type": "video", "id": "talk", "asset": "asset_talk", "x": 960, "y": 540, "width": 1920, "height": 1080},
      {"type": "video", "id": "talk:18200", "asset": "asset_talk", "x": 480, "y": 540, "width": 960, "height": 1080},
      {"type": "video", "id": "talk:35000", "asset": "asset_talk", "x": 960, "y": 540, "width": 1920, "height": 1080},
      {"type": "text", "id": "scene-1-title", "text": "Three habits that slow editing", "x": 960, "y": 184, "width": 1344, "height": 151, "font": {"family": "Inter", "weight": 700}, "size": 88, "align": "center", "vertical_align": "middle", "fill": {"color": "#FFFFFF"}, "plate": {"color": "#111827", "opacity": 87, "padding": {"x": 24, "y": 12}, "corner_radius": 8}},
      {"type": "rect", "id": "scene-2-panel", "x": 1440, "y": 540, "width": 960, "height": 1080, "fill": {"color": "#1F2937"}},
      {"type": "text", "id": "scene-2-title", "text": "Plan the first line", "x": 1440, "y": 302, "width": 806, "height": 130, "font": {"family": "Inter", "weight": 700}, "size": 64, "vertical_align": "middle", "fill": {"color": "#FFFFFF"}},
      {"type": "text", "id": "scene-2-points", "text": "• Write the opening sentence\n• Say it twice before filming\n• Keep the later take", "x": 1440, "y": 594, "width": 806, "height": 324, "font": {"family": "Inter"}, "size": 44, "fill": {"color": "#D1FAE5"}},
      {"type": "rect", "id": "scene-3-cover", "x": 960, "y": 540, "width": 1920, "height": 1080, "fill": {"color": "#111827"}},
      {"type": "text", "id": "scene-3-quote", "text": "The first sentence decides who stays.", "x": 960, "y": 540, "width": 1459, "height": 389, "font": {"family": "Lora"}, "size": 88, "align": "center", "vertical_align": "middle", "fill": {"color": "#FFFFFF"}}
    ],
    "operations": [
      {"id": "talk-cut", "ops": [
        {"type": "play_video", "id": "talk-1", "target": "talk", "start": 0, "end": 5759999, "offset": 540000, "freeze": "none"},
        {"type": "play_video", "id": "talk-1:18200", "target": "talk:18200", "start": 5760000, "end": 11519999, "offset": 6552000, "freeze": "none"},
        {"type": "play_video", "id": "talk-1:35000", "target": "talk:35000", "start": 11520000, "end": 12959999, "offset": 12600000, "freeze": "none"}
      ]},
      {"id": "scene-1", "ops": [
        {"type": "fade_in", "id": "title-1-in", "target": "scene-1-title", "start": 0, "end": 144000, "easing": {"name": "smooth"}},
        {"type": "fade_out", "id": "title-1-out", "target": "scene-1-title", "start": 1296000, "end": 1440000}
      ]},
      {"id": "scene-2", "ops": [
        {"type": "show", "id": "panel-on", "target": "scene-2-panel", "start": 5760000},
        {"type": "hide", "id": "panel-off", "target": "scene-2-panel", "start": 11520000},
        {"type": "fade_in", "id": "title-2-in", "target": "scene-2-title", "start": 5760000, "end": 5904000, "easing": {"name": "smooth"}},
        {"type": "hide", "id": "title-2-off", "target": "scene-2-title", "start": 11520000},
        {"type": "fade_in", "id": "points-in", "target": "scene-2-points", "start": 5976000, "end": 6120000, "easing": {"name": "smooth"}},
        {"type": "hide", "id": "points-off", "target": "scene-2-points", "start": 11520000}
      ]},
      {"id": "scene-3", "ops": [
        {"type": "show", "id": "cover-on", "target": "scene-3-cover", "start": 11520000},
        {"type": "fade_in", "id": "quote-in", "target": "scene-3-quote", "start": 11520000, "end": 11700000, "easing": {"name": "smooth"}}
      ]}
    ]
  }]
}
```

Check a settled frame of every layout before calling the structure done, when server frames are available, and check the panel text against the speech it condenses.
