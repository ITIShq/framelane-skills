# FrameLane agent skills

Skills that teach an AI agent to make video with [FrameLane](https://framelane.io): compose a project, check it on frames the server renders, hand it to a person in the browser editor and export it. They work through the FrameLane MCP server, which the Claude Code plugin in this repository connects for you.

| Skill | Kind | Use it when |
| --- | --- | --- |
| `framelane` | reference | FrameLane's shared contract for building, checking, reviewing, handing off and exporting a versioned video project over MCP. Read it before the first document in any FrameLane workflow. |
| `framelane-ad` | workflow | Make a short ad or a product video in FrameLane, with several openings to test when asked. Use for social and video ads, bumpers, UGC-style spots, and marketplace or app store product videos. |
| `framelane-app-demo` | workflow | Turn an app or website into a product demo or launch film in FrameLane: screens in motion, a cursor that leads the eye, figures that count. Use for SaaS demos, launches and walkthroughs; with no screens to show, use teaser. |
| `framelane-brief-to-video` | workflow | Assemble a narrated, editable FrameLane video from a written brief, with the person's own media or narration, music and footage made as tasks. Use when someone hands over a brief or a script, with or without media. |
| `framelane-caption` | workflow | Add or revise timed captions in FrameLane from a real transcript. Use when a video needs subtitles, burned-in captions or word-by-word caption styling. |
| `framelane-commercial` | workflow | Make a commercial in FrameLane, a filmed or illustrated spot built on one idea, with its shorter cutdowns. Use for TV, connected TV, cinema and pre-roll spots of 15 to 60 seconds. |
| `framelane-explainer` | workflow | Explain an idea with motion graphics in FrameLane, silent or narrated. Use for concept, process, comparison or how-it-works explainers built from text, shapes and simple diagrams. |
| `framelane-founder-film` | workflow | Cut an interview into a founder film, a customer testimonial or a case study in FrameLane. Use when one person tells a story to camera, from recordings or from quotes to be filmed. |
| `framelane-localize` | workflow | Create a translated locale variant of a FrameLane project that preserves meaning and readability, with honest caption timing and script checks. Use when someone wants a video translated or adapted for another language or market. |
| `framelane-lyric-video` | workflow | Animate words in FrameLane: a lyric video, a quote, a poem or kinetic type. Use when the words are the picture, with a song, a voice or silence. |
| `framelane-occasion` | workflow | Make an invitation, a greeting, a personal video or a photo slideshow in FrameLane. Use for weddings, birthdays, parties, thank-yous, farewells, memorials and end-of-season films. |
| `framelane-onboard` | workflow | Introduce FrameLane's workflows and, when someone wants to try editing, create a real, editable sample project. Use when someone is new to FrameLane or asks what it can do. |
| `framelane-reframe` | workflow | Create faithful versions of a FrameLane project for another aspect ratio. Use when someone needs 9:16, 1:1 or 16:9 variants of an existing video. |
| `framelane-review` | workflow | Review a FrameLane project from server-rendered frames and its document, and repair it with targeted edits when asked. Use when asked to check, critique, QA or fix an existing video project. |
| `framelane-short-film` | workflow | Make a short film or a music video in FrameLane from generated, illustrated or supplied pictures. Use for stories told in shots, mood films and videos cut to a song. |
| `framelane-shorts` | workflow | Cut captioned vertical shorts from real footage in FrameLane. Use when someone has a long video recording, such as an interview, talk or podcast, and wants 9:16 clips. |
| `framelane-styles` | reference | Named visual styles for FrameLane videos, such as dark keynote, Swiss motion, kinetic type or silent film. Use when a brief asks for a stylized look or names a style, before the first document. |
| `framelane-talking-head` | workflow | Clean up a talking-head recording in FrameLane: remove ums, stutters, false starts, retakes, mistakes and dead air by transcript, then add titles, captions and B-roll. Use when someone asks to clean up or polish their recording. |
| `framelane-teaser` | workflow | Build a short branded launch teaser in FrameLane. Use for a product or feature launch, an event or an announcement with one clear promise and one next action. |
| `framelane-titles` | workflow | Make a logo intro, an opener, lower thirds or an end card in FrameLane, as a short video or a transparent overlay. Use for logo stings, show openers, name bars and title packs. |

Start with `framelane`, the handbook: every workflow builds on it. A workflow carries one job from brief to delivery; a reference is read beside one. Each skill folder carries the shared craft skills it cites (color, type, motion, layout, delivery, speech editing), copied into its `references/craft/` folder: `craft-<id>` is `references/craft/<id>.md` there. Where a skill names another as `<name>`, that is the `framelane-<name>` folder here (the handbook is `framelane`); on the MCP server the same name is the resource `skill://<name>/SKILL.md` and the `get_capabilities` section `skills.<name>`.

## Install

### Claude Code

```
/plugin marketplace add ITIShq/framelane-skills
/plugin install framelane@framelane
```

The plugin brings the skills and the MCP server configuration together.

### The skills CLI

```
npx skills add ITIShq/framelane-skills
```

It asks which agents to install for and puts the skills in their skill folders. It installs into the current project by default; add `-g` to install for your user instead, into folders such as `~/.claude/skills` and `~/.agents/skills`.

### Codex, Cursor and other agents

Copy the folders under `skills/` into the folder your agent reads:

| Agent | Folder |
| --- | --- |
| Codex | `~/.codex/skills` |
| Cursor | `~/.cursor/skills` |
| Agents that share one folder | `~/.agents/skills` |

```
git clone https://github.com/ITIShq/framelane-skills.git framelane-skills
cp -R framelane-skills/skills/* ~/.codex/skills/
```

### Voyager

Voyager indexes `~/.claude/skills`, `~/.codex/skills`, `~/.agents/skills` and `~/.cursor/skills`, and the same folders inside a project, but not Claude Code's plugin cache. Install with the skills CLI or copy the folders as above: the plugin alone does not reach it. When two folders hold a skill with the same name, the first one found wins, so keep every copy current.

## Connect the MCP server and sign in

The skills call tools on the FrameLane MCP server at `https://mcp.framelane.io/mcp` (Streamable HTTP). With the Claude Code plugin the server is already configured: run `/mcp`, choose `framelane` and sign in with your FrameLane account. Anywhere else, add the URL as a remote MCP server and sign in when your agent asks, or, for headless use, send a FrameLane API key as `Authorization: Bearer <key>`. Setup for each host is in the [MCP guide](https://docs.framelane.io/mcp/overview).

## About this repository

It is generated from the skills the FrameLane MCP server serves, and every build replaces it, so a change belongs in that source rather than in these files. `skill.md` (the handbook with an index of the workflows) and `llms.txt` (one line per skill) are generated for the FrameLane homepage. The plugin version is the date of the commit it was built from plus a digest of the shipped files, so it changes whenever a file here does.

Licensed under the MIT License; see [LICENSE](LICENSE).
