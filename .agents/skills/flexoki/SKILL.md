---
name: flexoki
description: Use when choosing a warm, ink-on-paper color palette for a reading/writing product, docs, blog, marketing page, or a light/dark theme and syntax colors, and you want a ready, coherent scheme instead of inventing one. Reference skill for the Flexoki color scheme.
---

# Flexoki

An inky color scheme for prose and code, designed for reading and writing on screens, inspired by analog printing inks and warm shades of paper. By Steph Ango.

- Repo: https://github.com/kepano/flexoki
- Site: https://stephango.com/flexoki
- License: MIT (include attribution and a link to stephango.com/flexoki when porting)
- Checked 2026-12-14: about 3.9K stars, last commit 2026-03-07
- Source post item 11. The video label read "stephango / Flexoki"; Steph Ango's GitHub account is kepano, so kepano/flexoki is correct.

## Palette (from the README)
Base: paper #FFFCF0, base-50 #F2F0E5, base-100 #E6E4D9, base-150 #DAD8CE, base-200 #CECDC3, base-300 #B7B5AC, base-400 #9F9D96, base-500 #878580, base-600 #6F6E69, base-700 #575653, base-800 #403E3C, base-850 #343331, base-900 #282726, base-950 #1C1B1A, black #100F0F.

Accents for light backgrounds (400): red #D14D41, orange #DA702C, yellow #D0A215, green #879A39, cyan #3AA99F, blue #4385BE, purple #8B7EC8, magenta #CE5D97.
Accents for dark backgrounds (600): red #AF3029, orange #BC5215, yellow #AD8301, green #66800B, cyan #24837B, blue #205EA6, purple #5E409D, magenta #A02F6F.

The extended palette adds 50-950 for every accent, for UIs and complex projects. The README points to stephango.com/flexoki for how to apply the colors.

## How to use on the web (from the repo)
- css/flexoki.css: CSS custom properties (--flexoki-paper, --flexoki-50 ... --flexoki-black, and the accents).
- tailwind/ (Tailwind 4): namespaced.css keeps your existing Tailwind colors and adds e.g. bg-flexoki-paper, text-flexoki-blue-600; replacement.css replaces the Tailwind palette, e.g. bg-paper, text-blue-600.
- Ports exist for many editors and apps, plus a Figma community file.

## Gotchas
- Several mid-tone accents (yellow, green) can fail contrast for small text on paper; check WCAG contrast per use.
- Light theme uses 400 accents, dark theme uses 600 accents, per the standard palette.

## Example prompt
> Theme this docs site with Flexoki: paper background and base neutrals for text in light mode, base-950 background in dark mode, and one accent for links. Use the CSS variables from css/flexoki.css, and report contrast ratios for body text, secondary text and links in both modes.
