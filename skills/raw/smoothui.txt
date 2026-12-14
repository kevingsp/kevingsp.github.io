---
name: smoothui
description: Use when a React + Tailwind project needs polished, smoothly animated UI components (inputs, popovers, card stacks, text effects, buttons, iOS-style Dynamic Island) or when you want shadcn-registry or MCP-installable animated components. Reference skill for SmoothUI.
---

# SmoothUI

Animated React components built with React, Tailwind CSS, shadcn/ui and Motion. TypeScript, dark mode, and a shadcn-compatible registry.

- Repo: https://github.com/educlopez/smoothui
- Site: https://smoothui.dev
- License: MIT
- Checked 2026-12-14: about 1.1K stars, last commit 2026-12-14
- Source post item 2: "SmoothUI: buttery smooth components on React, Tailwind and Motion."

## When to use it
- Micro-interactions and animated controls: FloatInput, RichPopover, ButtonCopy, DotMorphButton, ClipCornersButton.
- Showcase layouts: ScrollableCardStack, ExpandableCards, AppDownloadStack.
- Text and cursor effects: ScrambleHover, WaveText, TypewriterText, CursorFollow. Decorative: SiriOrb, FluidMorph, MatrixCard, DynamicIsland.

## How to install (from the README)
~~~bash
# SmoothUI CLI (recommended)
npx smoothui-cli add siri-orb
npx smoothui-cli add siri-orb rich-popover float-input
npx smoothui-cli list

# Or shadcn CLI (official shadcn registry, @smoothui namespace)
npx shadcn@latest add @smoothui/siri-orb
~~~

Usage:
~~~tsx
import { SiriOrb } from "@/components/smoothui/ui/SiriOrb";
export default function App() {
  return <SiriOrb size="200px" />;
}
~~~

Manual: pnpm add motion tailwindcss lucide-react clsx tailwind-merge, copy the component files, and add cn (clsx + tailwind-merge).

MCP (for agents): add to components.json
~~~json
{ "registries": { "@smoothui": "https://smoothui.dev/r/{name}.json" } }
~~~
then npx shadcn@latest mcp init --client claude (or cursor / vscode).

## Gotchas
- Imports use @/components/smoothui/ui/...; make sure the @/* alias exists in tsconfig.json.
- A 401 "not authorized" usually means a Vercel preview registry URL; use https://smoothui.dev/r/{name}.json.
- Installed files land in components/smoothui/ui/, plus lib/utils/cn.ts if needed.

## Example prompt
> Build a settings popover and a floating-label input for this React app using SmoothUI (npx shadcn@latest add @smoothui/rich-popover @smoothui/float-input). Match our tokens, keep keyboard focus states visible, and respect reduced motion.
