---
name: maple-mono
description: Use when a design needs a rounded monospace typeface with ligatures, for code samples, terminals, dev-tool UIs, labels, or a techy brand accent, including CJK text. Reference skill for the Maple Mono font.
---

# Maple Mono

Open-source monospace font with rounded corners, ligatures and Nerd Font icons, with fine-grained customization options.

- Repo: https://github.com/subframe7536/maple-font
- Site/playground: https://font.subf.dev
- License: SIL Open Font License 1.1 (OFL.txt)
- Checked 2026-12-14: about 30.3K stars, last commit 2026-12-14

## What it offers
- Variable weight, rounded glyphs, smart ligatures (calt), character variants (cvXX) and stylistic sets (ssXX).
- Three widths: default (600), narrow (550), slim (500). Nerd Font icons in default, fixed-width (NFMono) or proportional (NFPropo) spacing.
- CJK glyphs at exactly 2:1 width to Latin, so multilingual text and Markdown tables align.

## How to get it (from the README)
Download archives from https://github.com/subframe7536/maple-font/releases/latest, or:

~~~sh
# Scoop (Windows)
scoop bucket add nerd-fonts
scoop install Maple-Mono-NF
# Homebrew (macOS, Linux)
brew install --cask font-maple-mono-nf
~~~

Web: available on CDN via Fontsource (https://fontsource.org/fonts/maple-mono). Which file: TTF/OTF for general coding, NF variants for terminal icons, WOFF2 for web pages. WOFF2 files are in the repo under woff2/ (for example woff2/variable/MapleMono[wght]-VF.woff2).

Web usage (standard @font-face; adjust the path to where you put the file):
~~~css
@font-face {
  font-family: "Maple Mono";
  src: url("/fonts/MapleMono[wght]-VF.woff2") format("woff2");
  font-weight: 100 800;
}
code, pre { font-family: "Maple Mono", monospace; font-feature-settings: "calt" on; }
~~~
(The @font-face block is the standard pattern, not quoted from the README; check the weight range in the font file.)

## Gotchas
- The default branch (variable) hosts V8, which the README says is still under development and not officially released; for stable, use the v7 branch or tagged releases. Package managers ship v7.9.
- Ligatures can surprise in UI labels; turn calt off where exact characters matter.

## Example prompt
> Set the code blocks and terminal mockups on this docs page in Maple Mono (WOFF2, ligatures on), and keep body text in our sans. Show a screenshot of a code block at desktop and mobile.
