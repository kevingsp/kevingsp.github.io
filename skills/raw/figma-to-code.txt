---
name: figma-to-code
description: Use when a Figma frame or selection needs to become starter code in HTML, React, Svelte, Tailwind CSS, Flutter, SwiftUI or Jetpack Compose, or when checking how a design's Auto Layout maps to flex/grid code. Reference skill for the Figma to Code plugin.
---

# Figma to Code

Turns Figma layers into editable HTML, React, Svelte, Tailwind CSS, Flutter, SwiftUI or Jetpack Compose code. Free and open source; conversion runs inside Figma without uploading the design to another service.

- Repo: https://github.com/bernaferrari/FigmaToCode
- Plugin: https://www.figma.com/community/plugin/842128343887142055
- License: GPL-3.0
- Checked 2026-12-14: about 5.3K stars, last commit 2026-12-12
- Source post item 20 ("Figma to Code: turn Figma into HTML, Tailwind, Flutter or SwiftUI"). The video frame was unreadable and its thumbnail said "next-themes"; the post's own link is FigmaToCode.

## How to use (from the README)
1. Install Figma to Code and select a small Auto Layout frame, such as a toolbar or card.
2. Run the plugin in Figma Design. Choose Tailwind and set Format to React (JSX). Turn off Round colors to keep exact colors.
3. Check the preview and conversion warnings. Copy the code, or choose Download project > Vite for a standalone React app.

In Dev Mode, select a layer and choose a Figma to Code output in the code generation panel.

## Output targets
- HTML: HTML, React (JSX), Svelte, styled-components
- Tailwind CSS (v3 and v4): HTML, React (JSX), Twig
- Flutter: snippet, stateless widget, full app
- SwiftUI: snippet, View struct, preview
- Jetpack Compose: snippet, composable, full screen

Responsive variants: design each layout in a separate frame named with the same name plus @ and a width, e.g. Catalog @ 360, Catalog @ 768, Catalog @ 1200, and select them together. The export switches layouts based on the parent's width; the smallest frame is the fallback.

## Gotchas
- Output is a starting point: add behavior and accessibility (real button elements, labels, focus), and connect data and state yourself.
- The plugin preview uses HTML even for native exports; verify in the target browser, simulator or device.
- Limits: 4,000 nested layers max; above 1,200 layers it skips preview and palette but still generates code.
- No network access, no AI service, no telemetry (per the plugin manifest).

## Example prompt
> I exported this Figma card with Figma to Code as Tailwind React. Refactor it into our component library: replace hardcoded colors with our tokens, make the card a semantic article with an accessible button, and compare the render against the Figma frame at 390px and desktop.
