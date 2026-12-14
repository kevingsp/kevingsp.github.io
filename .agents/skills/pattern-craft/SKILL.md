---
name: pattern-craft
description: Use when a hero, landing section, card or empty area needs a subtle CSS background pattern or gradient (grids, dots, lines, glows, decorative textures) and you want a copy-paste starting point for React/Tailwind. Reference skill for Pattern Craft.
---

# Pattern Craft

100+ modern CSS background patterns and gradient snippets, copy-paste ready, built with modern CSS and Tailwind CSS. React, Next.js, Vue, Angular or any frontend framework.

- Repo: https://github.com/megh-bari/pattern-craft
- Site: https://patterncraft.store
- License: MIT
- Checked 2026-12-14: about 3.1K stars, last commit 2026-09-02. The data file src/data/patterns.ts holds about 258 pattern entries.

## When to use it
- Hero sections, landing pages, cards and sections, background art.
- Categories: gradients, geometric (grids, dots, lines), decorative textures, effects.

## How to use (from the README)
1. Visit https://patterncraft.store
2. Browse the background patterns and gradients.
3. Click a pattern to open its preview.
4. Copy the CSS/Tailwind-compatible snippet.
5. Paste it into your project.

Important: the README says the project does not provide plain HTML or vanilla CSS snippets; all code is optimized for JSX (React/Next.js) and Tailwind CSS.

Snippet shape (from the README):
~~~jsx
{/* Pattern Name Background */}
<div
  className="absolute inset-0 z-0"
  style={{
    backgroundImage: \`
      // background layers
    \`,
    backgroundSize: "96px 64px, 100% 100%",
  }}
/>
{/* Your Content/Components */}
~~~

Customization: change hex values in backgroundImage gradients, adjust backgroundSize for scale, adjust gradient positions and directions, and stack layers.

To run the site locally: git clone https://github.com/megh-bari/pattern-craft.git, npm install, npm run dev, open http://localhost:3000.

## Gotchas
- Patterns sit behind content (absolute inset-0 z-0); the content needs relative positioning and a higher stacking order.
- Busy patterns reduce text contrast; check text over the brightest and darkest parts.
- Many patterns use light-lavender tones; recolor to the brand palette.

## Example prompt
> Pick a subtle grid-plus-glow background from Pattern Craft for the hero of this Next.js page, recolor it to our palette, keep body text at WCAG AA contrast, and show desktop and 390px screenshots.
