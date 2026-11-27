<!-- Copied from api/mcp/skills/craft/delivery.md (sha256 d8d349f5316ddf8f91f3bb6ca4b50875e5e3344ed805308fa22cbb6179a3afa6) by scripts/build_skills_bundle.py. Edit the source, not this copy. -->

# Delivery

For the artboard, frame rate, format and length a destination needs, and for exporting variants.

## Core

- Choose the artboard from where the video will play: 1920 × 1080 for landscape players, slides and the web; 1080 × 1920 for vertical feeds and stories; 1080 × 1080 or 1080 × 1350 for square and portrait feed posts. Use the requested size when one is given.
- Set `frame_duration` explicitly, in ticks per frame: 12000 is 30 fps and suits most work, 15000 is 24 for a film cadence, and 6000 is 60 for fast screen recordings. Match the source footage where you can, because mixing 25 and 30 fps material stutters.
- The export's `output` is `format` `mp4`, `webm` or `mov`, with `scale` and `alpha`; `mp4` is the usual deliverable. A transparent overlay needs `alpha` with `webm` or `mov`, so draw any backdrop as a layer rather than the artboard's `background`.
- Export only when asked, from the reviewed version, with `render_project`. Checks are free; exports spend the plan's export minutes.
- One project per variant. Each aspect ratio, language or length gets its own named project, created from the whole document of the version you reviewed.

## Length

- The artboard's `duration` is explicit. Let the content set it, then check it against the destination. Platforms change their limits, so confirm a cap rather than assuming one.
- A longer `duration` does not extend media: a clip plays only while a play op governs it, and layers and ops past the end are cut.

## Stills and posters

- The project's thumbnail is the editor's capture of the poster frame: the artboard's `poster_time`, else its first settled frame. Set `poster_time` to a settled, expressive moment.
- An export carries no watermark, and none is a field you set.

## Naming the deliverable

- Name each export by its idea and variant, such as the aspect ratio or language, and keep the project link separate from the temporary download link.
