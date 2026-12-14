---
name: fluent-emoji
description: "Use when a design needs friendly, modern emoji artwork as illustrations: 3D rendered emoji for marketing, onboarding, empty states, reactions, or flat/color/high-contrast variants for UI. Reference skill for Microsoft Fluent Emoji."
---

# Fluent Emoji

A collection of familiar, friendly and modern emoji from Microsoft, including the well-known 3D style.

- Repo: https://github.com/microsoft/fluentui-emoji
- License: MIT
- Checked 2026-12-14: about 10.3K stars, last commit 2026-08-24

## What's inside
Assets are organized one folder per emoji under assets/ (about 1,596 folders), each with style folders:
- 3D: rendered 3D PNG (e.g. assets/Rocket/3D/rocket_3d.png)
- Color
- Flat
- High Contrast
- metadata.json (CLDR name, glyph, group, keywords)

## How to use
The README is minimal and gives no install command or package. Practical routes:
- Clone or download the repo and copy the PNGs/SVGs you need: git clone https://github.com/microsoft/fluentui-emoji.git
- Or download individual files from GitHub's web view of assets/<Emoji name>/<Style>/.

Use 3D for illustrations and hero art; Color/Flat for small UI icons; High Contrast for accessibility modes.

## Gotchas
- 3D assets are raster PNGs; they get large at high resolution and don't scale like SVG. Check each file's size before shipping many.
- Keep the MIT license notice when redistributing the assets.
- Emoji style is distinctive; use sparingly so the product doesn't look like a default Microsoft set.

## Example prompt
> Find Fluent Emoji 3D assets that fit an onboarding flow for a coffee app (e.g. coffee, sparkles, calendar), copy them into public/emoji/, and use them as 96px illustrations with matching alt text.
