---
name: ui-layouts
description: Use when designing or building a React/Next.js page that needs animated layouts, sections or blocks (hero, pricing, FAQ, footer, cards, clip-path and masking effects, scroll text, animated buttons) and you want a proven open-source component to start from instead of inventing one. Reference skill for the UI Layouts registry.
---

# UI Layouts

Open-source component library focused on creative, animated designs: components, effects, design tools and ready-to-use blocks. React + Tailwind CSS, with Motion for animation.

- Repo: https://github.com/ui-layouts/uilayouts
- Site: https://www.ui-layouts.com (components, blocks, labs)
- License: MIT (repo LICENSE)
- Checked 2026-12-14: about 3.9K stars, last commit 2026-12-09

## When to use it
- Landing-page sections and blocks: hero, feature, pricing, FAQ, stats, team, footer, about.
- Animated details: buttons (shine, gradient, flip, underline), scroll text and marquees, motion numbers, image ripple, clip-path and image/video masking, R3F blob, mesh gradients, noise, globe cards.
- As a reference library of layout patterns to adapt, not to paste unedited into a brand system.

## How to install / use (from the repo)
The README requires Tailwind CSS and says most components use Motion:

~~~bash
npm install motion clsx tailwind-merge
~~~

Add the cn helper to utils.ts:

~~~tsx
import { type ClassValue, clsx } from 'clsx'
import { twMerge } from 'tailwind-merge'
export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
~~~

The repo also ships its own CLI (apps/ui-layout/cli/README.md):

~~~bash
npx ui-layouts list
npx ui-layouts add phone-input
~~~

The CLI asks for TypeScript or JavaScript, installs dependencies, and saves components under components/ui-layouts/. The registry (apps/ui-layout/registry.json) lists about 338 entries.

Some components use a useMediaQuery(query) hook; the README gives its source. Copy it when a component needs it.

## Gotchas
- Components are copy-in source, so you own the code. Expect to restyle colors, type and spacing to the project's tokens.
- Several effects are WebGL/R3F based (R3F blob, mesh gradients, globe). Check bundle size and provide a static fallback.
- Add prefers-reduced-motion handling for scroll and hover animations.

## Example prompt
> Using UI Layouts as reference, build a hero and pricing section for a solarpunk game landing page. Start from the closest hero/pricing blocks via npx ui-layouts add, then restyle to our brand tokens, keep motion subtle, and respect reduced motion. Show screenshots at desktop and 390px.
