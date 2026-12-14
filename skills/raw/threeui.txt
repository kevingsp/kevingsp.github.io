---
name: threeui
description: Use when a React page needs a live, interactive Three.js / WebGL component (3D hero scenes, shader backgrounds, interactive 3D visuals) and you want a ready component with source instead of building a scene from scratch. Reference skill for ThreeUI Community.
---

# ThreeUI

Open-source ThreeUI Community catalog with live interactive components and complete Community source. React components and interactive templates built on Three.js.

- Repo: https://github.com/MengTo/threeui
- Site: https://threeui.com
- License: MIT for application code, Community component code and ThreeUI-authored Community imagery. Bundled fonts are OFL-1.1; remote thumbnails loaded from threeui.com are not redistributed. See ASSET-LICENSES.md, FONT-LICENSES.md, THIRD_PARTY_NOTICES.md.
- Checked 2026-12-14: about 7.8K stars, last commit 2026-09-01

## What's included (from the README)
- 50 Community parent components, 111 Community routes, 141 free variant records plus 23 singleton components (164 browse results).
- Pro and Beta components are not in this repo or on npm.

## Install (from the README)
~~~bash
npm install @designcodeio/threeui
~~~

~~~tsx
import { AtTheHorizon } from "@designcodeio/threeui";
import "@designcodeio/threeui/style.css";

export function Hero() {
  return <AtTheHorizon />;
}
~~~

Smaller import graph via subpath:
~~~tsx
import { AtTheHorizon } from "@designcodeio/threeui/components/AtTheHorizon";
~~~

Browse the catalog locally: npm install && npm run dev.

## Gotchas
- Components that render full HTML documents expect runtime files at the same root-relative URLs as the ThreeUI preview. Copy them from node_modules/@designcodeio/threeui/lib-dist/assets/ into your app's public directory, or override the sourceUrl or assetBaseUrl prop where available.
- The Pro CLI (npx @designcodeio/threeui-cli add ...) needs a paid Pro membership; not needed for Community components.
- WebGL scenes cost GPU and battery; provide a static poster fallback and respect reduced motion.

## Example prompt
> Browse ThreeUI Community for a calm, atmospheric hero background, install @designcodeio/threeui, add the component behind our hero copy, copy any required assets into public/, add a static fallback for reduced motion, and screenshot desktop and mobile.
