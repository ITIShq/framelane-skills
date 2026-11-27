# B-roll

Cutaway footage over the presenter's voice: how much to use, what earns it, and how to place it. Add B-roll only after the cut, against kept speech, and only from footage that really exists.

## How much

| Density | Share of the kept speech covered | Notes |
| --- | --- | --- |
| none | none | |
| minimal | about 10% | only lines whose picture is unmistakable |
| light | about 30% | |
| balanced | about 40% | the default |
| rich | about 60% | visual analogies become eligible |
| heavy | about 90% | |
| full | every eligible line | |

Quality comes before the quota. A strong edit often lands near 25% even when the target is higher; never fill the share with a weak match.

## What earns a clip

Good candidates show something concrete:

- the creator's own workflow, or a look behind the scenes;
- a physical action;
- a particular place or object;
- a process, step by step;
- data or results;
- people working or talking together;
- a visible reaction.

These stay on the presenter:

- the first and the last line;
- a self-introduction;
- branded products, proprietary interfaces and screen demonstrations: show the category generically instead, such as hands on a keyboard rather than a named app;
- opinions with no visual subject;
- transitions between topics, fillers and calls to action.

An abstract line gets B-roll only when the density needs it, and then in this order: a literal picture, a prop that stands for the idea, a visual metaphor. Give adjacent lines with distinct visuals separate clips, and split a long line that names two visuals into two clips.

## Rights

No logos, and no recognisable portrait of a named real person. Use a stand-in instead: hands, a silhouette, a crowd, or the place rather than the person.

## Timing

- Clips run 3 to 15 seconds. Group consecutive short lines until a clip reaches 3 seconds, and split a line longer than about 10 seconds that names two visuals.
- Adjacent clips either butt together or leave at least 2 seconds of presenter between them.
- Never put B-roll over a full-screen quote card or a text slide.
- Start a clip at the first kept word of its line, mapped onto the cut timeline through the play op that plays it (`craft.speech-editing`), and end it with the line.

## Footage

Use clips from `list_assets`, files the person supplies, added with `create_upload`, or a stock clip at a public URL, found with `search_stock` or given by the person, registered with `import_asset` as it is. A clip on a video platform comes from the person who holds it, through a `create_upload_link`. Trim and crop every clip in the document rather than re-encoding it. Check a clip's length with `get_asset` before placing it; a clip cannot play past its own end. When a slot has no footage, give the person one to three search phrases for it instead: plain English, from specific to general, naming a subject and an action and, when it matters, a setting, such as "hands sliding a fader on a mixing desk in a studio", "adjusting audio levels", "audio mixing". When the person would rather have the shot made, the most specific phrase starts the prompt of a video task at the clip's length; ask before generating one they did not ask for, and the rights rule above holds for it too. Never invent a URL or an asset id.

A B-roll clip is a video layer above the presenter's pieces, full frame with its sound off, so the voice keeps coming from the presenter. It plays under its own `play_video` op, and its asset joins the document's `assets`; `set_assets` sends the whole list, so keep every asset already there. On a project after a cleanup that kept two pieces,

```json
{"version":9,"assets":[{"id":"asset_talk","type":"video","duration":14400000,"width":1920,"height":1080}],"artboards":[{"id":"main","width":1920,"height":1080,"duration":10800000,"frame_duration":12000,"background":{"color":"#111827"},"layers":[{"type":"video","id":"talk","asset":"asset_talk","x":960,"y":540,"width":1920,"height":1080},{"type":"video","id":"talk:15400","asset":"asset_talk","x":960,"y":540,"width":1920,"height":1080}],"operations":[{"id":"talk-cut","ops":[{"type":"play_video","id":"talk-1","target":"talk","start":0,"end":4319999,"offset":720000,"freeze":"none"},{"type":"play_video","id":"talk-1:15400","target":"talk:15400","start":4320000,"end":10799999,"offset":5544000,"freeze":"none"}]}]}]}
```

this adds a five-second cutaway from a supplied clip, from 13.2 to 18.2 seconds, while the speaker describes the mixing desk:

```json-edit
{"if_version":4,"author":"agent","run_id":"talking-head-broll","ops":[{"op":"set_assets","assets":[{"id":"asset_talk","type":"video","duration":14400000,"width":1920,"height":1080},{"id":"asset_mixing_desk","type":"video","duration":2880000,"width":1920,"height":1080}]},{"op":"upsert_layer","layer":{"type":"video","id":"broll-mixing-desk","asset":"asset_mixing_desk","audio_enabled":false,"x":960,"y":540,"width":1920,"height":1080}},{"op":"upsert_op_group","group":{"id":"broll","ops":[{"type":"play_video","id":"broll-1","target":"broll-mixing-desk","start":4752000,"end":6552000,"offset":0}]}}]}
```
