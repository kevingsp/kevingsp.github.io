---
name: canvas-ui
description: "Use when a web page needs a creative canvas/WebGL or WebGPU effect: fluid, liquid, glass, fire, glitch, VHS, particle or ASCII effects running over real interactive HTML, or stylized 3D object renders (chrome, glass, dithered, wireframe) of a logo or model. Reference skill for Canvas UI."
---

# Canvas UI

A library of creative canvas components: fluid simulations, shader effects and 3D scenes, running over your live, interactive interface or drawn on their own. React, Vue, Svelte, Solid, Preact and vanilla; WebGL or WebGPU (via vgpu).

- Repo: https://github.com/DavidHDev/canvas-ui
- Site: https://canvasui.dev (docs, components, playground)
- License: MIT + Commons Clause. Free in your own projects, commercial or not; the Commons Clause only restricts selling or redistributing the components themselves.
- Checked 2026-12-14: about 5.9K stars, last commit 2026-12-02

## Two kinds of effect
- Live HTML: draws your real DOM into the canvas with the HTML-in-canvas API (Liquid, Ripple, Cloth, Glass, Frost, Blaze, VHS, Glitch, Shatter, Particle Scroll, and more). The full effect needs that API, on by default in Chrome 157 and later; other browsers fall back to a GPU overlay or plain HTML.
- Universal: draws its own scene on the GPU, so it looks the same in every modern browser (Asciify cursor trail, Canvas/paper surfaces, and object renderers such as Chrome Object, Glass Object, ASCII Object, Wireframe Object).

## How to install (from the README)
Copy, don't install: source lands in your repo through a shadcn-compatible registry (run npx shadcn@latest init first if needed):

~~~bash
npx shadcn@latest add @canvas-ui/liquid-react
~~~

Swap liquid for any component, and react for solid, preact, vue, svelte or vanilla. Source lands in components/canvasui/.

~~~tsx
import { Liquid } from "@/components/canvasui/Liquid";
export default function Page() {
  return (
    <Liquid>
      <YourEntirePage />
    </Liquid>
  );
}
~~~

Live HTML components wrap your content. Universal object renderers take a src instead:

~~~tsx
<ChromeObject src="/logo.svg" className="h-96" />
~~~

WebGPU build (same props):

~~~bash
npx shadcn@latest add @canvas-ui/liquid-react-webgpu
~~~

MCP: npx shadcn@latest mcp init --client claude (works with Claude Code, Cursor, VS Code, Codex, OpenCode), then ask "add the Liquid component from Canvas UI".

## Gotchas
- Live HTML effects only show the full effect in Chrome 157+; design so the fallback still looks finished.
- WebGPU builds need Chrome/Edge 113+, Safari/iOS 26+, or Firefox 141+; without WebGPU the wrapped content renders unchanged.
- WebGL builds are dependency-free except three for the object effects.
- Heavy GPU effects hurt battery and low-end devices; offer a reduced-motion / no-effect path.

## Example prompt
> Add a subtle Liquid pointer effect over the hero of this landing page with Canvas UI (npx shadcn@latest add @canvas-ui/liquid-react). Keep text readable and selectable, make sure the non-Chrome fallback looks complete, and screenshot the result in Chrome and Safari-like fallback.
