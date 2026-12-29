# Uploads

How `create_upload` brings one local file into the workspace, by each route, and what each answer proves. A file already at a public URL needs no upload: `import_asset` registers it by its URL.

## The file picker

On a host with interactive panels the call is the file picker: one appears with the result, the person drops the file there, and the panel reports the final asset id. The result's next-step text says which case you are in; follow it exactly.

## A small file you made

For a small file you produced yourself, such as a chart, a rendered SVG or a cropped logo, under about 150 KB (the hard cap is 256 KB): pass its bytes as base64 in content_base64 and you are done in one call. The answer says uploaded is true, and its `source_url` is usable at once.

## A larger file

Leave content_base64 out and PUT the bytes to upload_url in one request with the same Content-Type, not multipart. Those bytes never pass through the server, so the call's success means a slot exists, not that a file arrived: call `get_asset` with the asset id afterwards, and its bytes_uploaded answers whether it did. If your network refuses that host, first_party_upload_url is the same slot on a FrameLane hostname.

## Size caps

Each kind of file has its own cap, whether uploaded or imported: video 2 GiB, audio 500 MiB, images 50 MiB, SVG 2 MiB, a brand font 10 MiB, a document file 8 MiB. Check a file's size before sending it: `create_upload` doesn't ask for it, so a file past its cap is refused only after its bytes have arrived. `get_capabilities`, section limits, has this deployment's numbers.

## Duration and types

For video and audio, pass `duration` if you know it, so the asset is usable immediately; an image ignores it. It is in seconds, from 0 to 10,000,000, and 0 means unknown, as if you left it out. An unsupported `content_type` is refused before any bytes move: `input_formats` lists what is accepted.

## Brand fonts

A brand font is uploaded as font/ttf, font/otf, font/woff or font/woff2, with brand_kit_id 'workspace' and its `family`. A family holds one face per `weight` and `style`, read from the file unless you pass them. A variable font is cut at the `weight` you pass: upload the file once per weight you need. The answer carries brand_font_id: wait until `get_brand_kit` shows the face `ready` before rendering.
