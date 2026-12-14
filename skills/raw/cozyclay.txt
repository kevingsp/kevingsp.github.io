---
name: cozyclay
description: "Use when planning a shot or scene for an AI video model or animation: blocking a 3D greybox scene, posing characters, authoring camera moves and cuts, and exporting a reference video the video model follows. Reference skill for CozyClay, which ships its own agent skills and MCP server."
---

# CozyClay

Open-source previs software in the browser: block a scene, pose characters, author camera moves and cuts, then take the same shots to an AI video model.

- Repo: https://github.com/HaD0Yun/CozyClay
- Site: https://cozyclay.org
- License: AGPL-3.0-or-later (modified versions offered over a network must offer their source)
- Checked 2026-12-14: about 1.9K stars, last commit 2026-12-14
- Source post item 16 ("CozyClay: block scenes, pose characters and plan camera moves in the browser"). The video thumbnail read "Cursor for Design"; the post's link is CozyClay.

## Workflow (from the README)
1. Stage: build the place and cast (buildings, props, lights, cube-figure actors), by hand or by telling the agent.
2. Move: describe what happens; the agent turns it into motion and checks feet stay planted and hands stay on what they hold.
3. Shoot: add shots on the timeline, lay a camera rail or follow an actor, frame through the lens.
4. Export: File > Export gives an AI video reference (mosaic-and-blur reference video + prompt with each shot's action, in one zip), a depth video, or an mp4 of the timeline.

## Install / run (from the README)
~~~bash
npx cozyclay
~~~
Needs Node.js 22.19 or newer and a Chromium browser; no GPU required. Studio opens at http://127.0.0.1:5180/app/. Desktop installers exist for macOS and Windows.

Agent control:
- MCP server: npx -y cozyclay mcp (Claude Desktop, Claude Code, Cursor or any MCP client)
~~~json
{ "mcpServers": { "cozyclay": { "command": "npx", "args": ["-y", "cozyclay", "mcp"] } } }
~~~
- Terminal: cclay live status --wait (JSON in and out)

## This repo ships agent skills
plugins/cozyclay/skills/cozyclay-previs/SKILL.md and plugins/cozyclay/skills/cozyclay-mcp/SKILL.md, via the plugin marketplace in .agents/plugins/ or Claude Code/Codex manifests (for example /plugin install cozyclay --marketplace HaD0Yun/CozyClay). Agent setup notes: INSTALL_FOR_AGENTS.md.

## Gotchas
- Runs locally in the browser; it is a previs tool, not a UI component library.
- AGPL: fine to use; redistributing or hosting modified versions carries source-sharing obligations.
- Anonymous telemetry can be turned off with cclay telemetry off.

## Example prompt
> Start CozyClay (npx cozyclay) and use its previs skill to block a 10-second shot: a character walks across a bridge at dusk, camera dollying alongside, one cut to a close shot. Export the AI video reference zip and show me the storyboard sheet.
