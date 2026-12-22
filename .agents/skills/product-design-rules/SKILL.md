---
name: product-design-rules
description: "Use when designing, redesigning or auditing product UI (dashboards, SaaS or consumer app screens, onboarding, agent interfaces, Figma designs) and you want a strict written rulebook with annotated examples of what to avoid. Reference skill for smmd999's Product Design Rules repo."
---

# Product Design Rules

A rulebook that helps coding agents design and redesign product screens. It pairs numbered rules with product screenshots to study, annotated patterns to avoid, component kits and a Figma check script.

- Repo: https://github.com/smmd999/product-design-rules
- License: none stated in the repo. Link to it or install it from the source; do not copy its files into another project or republish them. Its README also says to use the component kits under their upstream terms.
- Checked 2026-12-21 at commit 8f46d1b

## When to use it
- Redesigning an existing product screen from a screenshot or a live app.
- Auditing a screen against specific rules for text, typography, icons, avatars, borders, spacing and layout.
- Reviewing work with its final checklist before showing it to anyone.

## What is in the repo
- PRODUCT-DESIGN-RULES.md: the full rules, a workflow and a final checklist. Start here.
- reference-library/: product and avatar screenshots, with notes on what to learn from them.
- avoid/: annotated images of patterns to avoid.
- kits/: three component kits. Lime suits warm consumer and fintech apps, Coss UI suits neutral SaaS, and Bencho has playful interactive React blocks.
- checks/figma-check.js: an automated check for Figma designs.
- examples/: before and after redesigns.

## How to install (from the repo)

~~~bash
npx skills@latest add smmd999/product-design-rules --skill product-design-rules
~~~

Add -g to install it for every project. Keep the whole folder together, because the rules point to the images and kits.

## Gotchas
- This card and the full skill share a name. Install one or the other in a project, not both.
- The full skill is written to run on any UI task, so it can compete with other design skills. Name the one you want in your prompt.
- Its install prompt opts in to a daily update check that pulls new instructions from the repo. Leave that part out to stay on a version you have read.
- It asks the agent to open many images at full size, which uses a lot of context.
- The screenshots are for study. Adapt the principles, and do not copy another product's screen.

## Example prompt
> Using Product Design Rules as reference, audit this dashboard screen. List the rules it breaks, most important first, then redesign the core working screen in our own colors and components. Run the final checklist before you show me.
