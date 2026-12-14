---
name: morphicons
description: Use when an icon should animate into another icon (menu to close, play to pause, copy to check, expand to collapse) with spring physics, in React, Vue, Svelte, React Native, Astro or plain HTML. Reference skill for Morphicons.
---

# Morphicons

Any icon morphs into any other, stroked or filled, with spring physics. Works with Lucide, Tabler, Heroicons, Material Symbols, Phosphor or your own paths. Zero runtime dependencies.

- Repo: https://github.com/guillermolg00/morphicons
- Playground: https://morphicons.com
- License: MIT
- Checked 2026-12-14: about 3.3K stars, last commit 2026-10-24
- Source post item 14. The video label read "a-n-d-r-e-v / Morphicons"; the real repo is guillermolg00/morphicons.

## Install (from the README)
~~~bash
npm install morphicons
~~~

~~~tsx
import { MorphIcon } from "morphicons/react";
import { Menu, X } from "lucide"; // icon data, not components
~~~

Icons are data: an IconNode (Lucide's format) or a d string. For Lucide, import from lucide, not lucide-react.

Entry points: morphicons/react, vue, svelte, react-native (MorphIcon); morphicons/astro and element (<morph-icon> for plain HTML); morphicons/dom (createMorph(), no framework); morphicons/adapters (svgToIcon, maskTarget, canvasTarget); morphicons (pure core).

## Options (from the README)
Three modes: change the icon prop and it animates; drive progress yourself with from/to/progress; or ref.current.morphTo(X) / set(X) to jump.
- size, color, strokeWidth, absoluteStrokeWidth: as in lucide-react.
- spring: "snappy" (default), "smooth", "bouncy" or { stiffness, damping }.
- reducedMotion: "never" (default), "user" (follow the OS) or "always".
- label: accessible name; without it the icon is aria-hidden.

## Gotchas
- reducedMotion defaults to "never"; set "user" so OS reduced-motion settings are respected.
- Filled-icon morphing loads extra code (5.4 KB gzip) on first use; preloadRegion() can fetch it early.
- Any set on a 24x24 grid works as is; for other grids use fitIcon(icon, 32) or svgToIcon, which reads the viewBox.
- Icon buttons still need an accessible name (label or aria-label on the button).

## Example prompt
> Replace the mobile menu button icon in this React header with MorphIcon from morphicons/react, morphing between Lucide's Menu and X, spring "smooth", reducedMotion "user". Keep the button's aria-label in sync with open/closed state.
