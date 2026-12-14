---
name: motion-skills
description: "Use when the task is motion graphics or video made in code: explainers, launch videos from a README, animated charts, infographics, kinetic typography, lower thirds, Remotion video, canvas animation, or fixing motion that feels stiff or robotic. Reference skill that points to the iart.ai motion-skills collection, which is itself a set of agent skills."
---

# motion-skills

Open-source agent skills that teach a coding agent to make motion graphics, animation and video: explainers, animated charts, short-form social videos, b-roll, launch videos, transparent lower thirds, Remotion video and code-drawn canvas animation. By iart.ai.

- Repo: https://github.com/iart-ai/motion-skills
- License: MIT
- Checked 2026-12-14: about 3.1K stars, last commit 2026-12-09
- Source post item 4. The video label read "ui-art / motion-skills"; the post's own link is iart-ai/motion-skills.

## This repo is already agent skills
It ships 10 core skills in skills/, each a folder with SKILL.md, references/ and a small scripts/ toolkit (freeze a frame, tile a contact sheet, probe the MP4):

explainer-video, repo-launch-video, chart-animation, animated-infographic, talking-head-b-roll, remotion-video, javascript-animation, lower-thirds, motion-art-direction, animation-principles.

The "56 skills" in the post are spread across 19 packs, each its own repo (tiktok, youtube, ads, maps, web animation, motion design, kinetic type, WebGL, Manim and more): npx skills add iart-ai/<pack>.

## Install (from the README)
~~~bash
npx skills add iart-ai/motion-skills
~~~

Or in Claude Code:
~~~bash
/plugin marketplace add iart-ai/motion-skills
/plugin install motion-skills@motion-skills
~~~

Optional local studio (live preview next to the chat, version history, click-to-mark feedback):
~~~bash
npx iart-motion ~/Videos/launch-video
~~~
Code-only films need no API keys; optional ElevenLabs and Gemini keys add narration and generated pictures. The hosted iArt MCP is a paid-plan feature and is not needed to use the skills.

## When to use it
- Product or repo launch videos, feature explainers, animated data.
- UI motion craft: animation-principles covers easing, duration, stagger and beat sync; motion-art-direction covers pacing and consistency.
- Note: this is mostly video/motion-graphics output (MP4), not in-app UI animation libraries.

## Gotchas
- Rendering video needs the toolchain each skill names (for example Remotion or a headless browser + ffmpeg); check the skill's own SKILL.md.
- Prefer skills that check their own frames (contact sheets) before reporting done.

## Example prompt (from the README)
> Use the repo-launch-video skill to make a 20-second launch video for this project from its README. Render it to out/launch.mp4 and check a few frames before you finish.
