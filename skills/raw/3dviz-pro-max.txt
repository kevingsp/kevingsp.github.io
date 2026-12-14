---
name: 3dviz-pro-max
description: "Use when turning an idea into an explorable 3D scene or visualization in Three.js or Blender: worlds, products, architecture, anatomy, math, physics or data systems, with a chosen art direction and visual verification. Reference skill pointing to the 3dviz-pro-max agent skill."
---

# 3dviz-pro-max

Agent skill for creative 3D visualization: turn an idea into a Three.js/Blender scene worth exploring. Claude Code + Codex plugin, with recipes, knowledge records, kits and runnable studies.

- Repo: https://github.com/viettranx/3dviz-pro-max
- Skill: skills/3dviz-pro-max/SKILL.md
- Site: https://3dviz.dev
- License: MIT for the repo's own code, data and authored media; third-party anatomy meshes (BodyParts3D, CC BY-SA 2.1 Japan) and fonts (OFL) keep their own terms.
- Checked 2026-12-14: about 1.8K stars, last commit 2026-09-11

## This repo is already an agent skill
The canonical skill is the whole skills/3dviz-pro-max/ folder: a ten-step workflow (intent, object reasoning, grounding, construction routing, quality targets, first view, behavior, run-and-inspect, refinement, honest reporting), 223 recipes across 24 directions, 440 knowledge records, 22 kit blueprints, templates (Vite + Three.js scaffold, rigs), and scripts/capture.py to capture rendered frames for inspection.

## Install (from the README)
Copy the whole skills/3dviz-pro-max/ folder, never SKILL.md alone.

Claude Code:
~~~sh
ln -s "$(pwd)/skills/3dviz-pro-max" ~/.claude/skills/3dviz-pro-max
# or
claude --plugin-dir /path/to/3dviz-pro-max
~~~
~~~text
/plugin marketplace add viettranx/3dviz-pro-max
/plugin install 3dviz-pro-max@3dviz-pro-max
~~~
(The README says the marketplace route is untested.)

Codex: install the same folder in a skill location recognized by your Codex version, check it appears in the session's available skills, and name it explicitly in your first prompt.

Optional capture: pip install playwright then playwright install chromium. Blender 4.2 LTS+ is recommended, not required.

## Gotchas
- Recipes are guidance; not every recipe has been rendered. The author's own before/after eval showed only a thin margin over baseline.
- Without Playwright capture, the agent must say no frame was observed.
- Examples: cd examples && pnpm install && pnpm dev.

## Example prompt (from the README)
> Use 3dviz-pro-max to build a small fantasy village I can explore. Choose a distinctive art direction, add a few moving creatures, and inspect the result.
