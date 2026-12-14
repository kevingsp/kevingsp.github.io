---
name: superdesign
description: Use when exploring several UI mockup, component or wireframe directions from a prompt on a canvas inside the IDE, or when evaluating AI product-design agents. Reference skill for Superdesign; note the open-source repo is unmaintained and the product moved to a web app.
---

# Superdesign

"AI Product Design Agent - Open Source." The repo is the original open-source Superdesign IDE extension (2025) that generates UI mockups, components and wireframes from natural-language prompts inside Cursor, Windsurf, Claude Code and VS Code.

- Repo: https://github.com/superdesigndev/superdesign
- Current product: https://www.superdesign.dev (web app, infinite canvas)
- Design skill for coding agents: https://github.com/superdesigndev/superdesign-skill (linked from the README; not separately verified here)
- License: "Super Design License": mostly AGPLv3, with files marked /* @license Enterprise */ under a separate commercial license.
- Checked 2026-12-14: about 7.7K stars, last commit 2026-06-29
- Source post item 18. The video frame for this item was unreadable.

## Status gotcha
The README says: "This repo is the original open-source Superdesign IDE extension (2025). It's kept here for history and is no longer actively maintained." The product is now a web app. Treat the repo as a reference, not a maintained tool.

## How it was used (from the README)
1. Install the extension from the Cursor/VS Code Marketplace.
2. Open the SuperDesign sidebar panel.
3. Type a prompt (e.g., "Design a modern login screen").
4. View generated mockups, components and wireframes.
5. Fork, tweak, and paste into your project.

Generated designs are saved locally in .superdesign/. Local OpenAI-compatible servers (e.g. LM Studio at http://127.0.0.1:1234/v1) can be set as the provider.

## When it helps
- Divergent exploration: many layout options for one screen before committing.
- Quick wireframes or component drafts to react to.

## Gotchas
- Unmaintained extension; compatibility with current editors may have drifted.
- Generated mockups need design review for accessibility, real states and brand fit.

## Example prompt
> Explore five layout directions for a mobile onboarding screen for a habit app. Present them side by side with a one-line rationale each, then recommend one and explain the tradeoffs.
