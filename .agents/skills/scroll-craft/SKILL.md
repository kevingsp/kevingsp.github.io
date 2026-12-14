---
name: scroll-craft
description: Use when building a premium, immersive, scroll-driven marketing or landing page (scroll-scrubbed video, pinned sections, layered heroes, sideways rails) and you want a strict design standard and self-verification rather than a generic AI page. Reference skill pointing to the scroll-craft agent skill.
---

# scroll-craft

An agent skill for building premium, scroll-driven websites, with a real design standard. Works with Codex, Claude Code and other coding agents that can read instructions, edit files, run commands and inspect a browser. Also a Claude Code plugin.

- Repo: https://github.com/nateherkai/scroll-craft
- Skill: plugins/nateherk-design/skills/scroll-craft/SKILL.md
- License: MIT
- Checked 2026-12-14: about 6.4K stars, last commit 2026-09-30
- Source post item 5. The video label read "nateherkal"; the real owner is nateherkai.

## This repo is already an agent skill
The complete skill is the folder plugins/nateherk-design/skills/scroll-craft/: SKILL.md (brief, grammar, score, build, verify), references/ (page grammars, feeling curve, scroll devices, taste floor, assets, verification, hero depth, approved ten-site collection), engine/ (scrollcraft.js + .css), templates/ and scripts/ (doctor, workspace, encode, serve, shoot).

## What it enforces (from the README)
- Eight mutually exclusive page grammars, a required bespoke signature move, and a fingerprint gate: a new build must differ from earlier builds on at least 4 of 6 dimensions.
- A feeling curve per act, one engineered peak, typography floor (two families max, 45-75ch measure), 4px spacing scale, color with six roles and one accent.
- A refuse list: identical feature-card grids, 01 / 06 counters, scroll cues, gradient text, invented statistics, fake dashboards, AI-purple gradients.
- Self-check in a headless browser: dead scroll, cues that never reach full opacity, contrast measured on the composited page, clips stuck on a poster.

## Install (from the README)
Codex: copy the complete scroll-craft folder into the project's .agents/skills/ directory, then ask Codex to use the Scrollcraft skill. Keep the folder intact, including references, scripts, templates and engine.

Any coding agent with file access:
~~~text
Read plugins/nateherk-design/skills/scroll-craft/SKILL.md and use it to build
my website. Follow the referenced design and verification workflow.
~~~

Claude Code plugin:
~~~bash
/plugin marketplace add nateherkai/scroll-craft
/plugin install nateherk-design
~~~

First run, from the repo root:
~~~bash
node plugins/nateherk-design/skills/scroll-craft/scripts/doctor.mjs
node plugins/nateherk-design/skills/scroll-craft/scripts/workspace.mjs --ensure
~~~

Requirements: Node 18+, a full ffmpeg build (for scrub-able clips), playwright-core + Chrome for verification (npm i playwright-core in the build folder). KIE_AI_API_KEY only if you want generated assets; building from your own photos and footage needs no key.

## Gotchas
- The engine is never edited per project. Theme it with six color tokens and two fonts, write semantic HTML, and drive bespoke behavior off the --sc-p custom property.
- The author says it has only been run on Windows; scripts search Mac/Linux locations too, and SCROLLCRAFT_FFMPEG / SCROLLCRAFT_CHROME override.
- Generated video costs money; own assets cost nothing.
- Brand guidelines are inputs: point it at a brand kit and its hard rules win.

## Example prompt
> Use the scroll-craft skill to build a scroll-driven landing page for our game. Follow its brief, grammar, feeling-curve and verification steps, use our brand guide as the hard rules, and show the verification report plus desktop and mobile frames.
