---
name: animate-video
description: "Use when making a short animated video entirely in code: an explainer, a history, a small story or a launch reel, in a built-in illustrated style or a look matched from references, optionally cut to a music track. Reference skill pointing to the animate Claude Code skill."
---

# animate

A Claude Code skill that makes short animated videos entirely in code: one canvas, drawn and scored procedurally, deterministic frame by frame, rendered to MP4 with a headless browser and ffmpeg. Source post item 6: "procedural animation in any style, beat-mapped to your music."

- Repo: https://github.com/cth9191/animate
- Skill: plugins/animate/skills/animate/SKILL.md
- License: MIT
- Checked 2026-12-14: about 3.0K stars, last commit 2026-10-05

## This repo is already an agent skill
It is packaged as a Claude Code plugin/skill. Styles: cut paper, crosshatch ink, riso print, sketchbook, manim-style math, pixel, isometric; plus a new look matched from your references.

Workflow with check-ins: intake questions, story check (beat table), look check (style frames), storyboard, build, delivery with measured checks (cuts on the beat grid, loudness, text overflow).

## Install (from the README)
Requirements: Claude Code, Node 18+, Playwright with Chromium, ffmpeg on PATH. Voice-overs: Python with faster-whisper, optionally the ElevenLabs connector.

~~~bash
npm i -g playwright && npx playwright install chromium
~~~

As a plugin:
~~~
/plugin marketplace add cth9191/animate
/plugin install animate@animate
~~~

Or copy the skill folder by hand: plugins/animate/skills/animate/ to ~/.claude/skills/animate/.

## Use (examples from the README)
~~~
/animate a 45-second history of the bicycle, cut paper
/animate how a hash map works, in the math style
/animate a short about our API in the style of these screenshots: ./refs/
/animate a 20s launch reel for https://my-product.com, cut to ./audio/song.mp3, vertical and square
~~~

Pieces are created under pieces/<name>/. Tools can be driven directly, e.g.:
~~~bash
SKILL=~/.claude/skills/animate
node $SKILL/tools/build.mjs pieces/my-piece
node $SKILL/tools/storyboard.mjs pieces/my-piece
node $SKILL/tools/export.mjs pieces/my-piece --share --formats 9:16,1:1,16:9
node $SKILL/tools/review.mjs pieces/my-piece
~~~

## Gotchas
- The README documents Claude Code install paths only. For Codex, copy the skill folder into Codex's skill location or point it at SKILL.md; that route is not documented by the repo.
- It asks for approval at story, look and storyboard before animating; don't skip those check-ins.
- Outputs 9:16, 1:1, 4:5 and 16:9 laid out per format, not cropped.

## Example prompt
> /animate a 20s launch reel for our product, cut paper style, cut to ./audio/track.mp3, vertical and square. Stop at the storyboard for my approval.
