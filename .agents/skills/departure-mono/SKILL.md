---
name: departure-mono
description: "Use when a design wants a pixel, lo-fi, retro-tech monospace accent: labels, eyebrows, badges, terminal-style UI, game HUDs, or credits. Reference skill for the Departure Mono pixel font."
---

# Departure Mono

A monospaced pixel font with a lo-fi, techy vibe, inspired by early command-line and GUI constraints, tiny pixel fonts of the late 90s/early 00s, and sci-fi film and TV.

- Repo: https://github.com/rektdeckard/departure-mono
- License: the font is SIL OFL 1.1 (public/assets/LICENSE); the website code is MIT (repo LICENSE).
- Checked 2026-12-14: about 3.7K stars, last commit 2025-05-25
- Source post item 9. The video label read "T-R-S / Departure Mono"; the real repo is rektdeckard/departure-mono.

## How to get it (from the README)
~~~sh
brew install font-departure-mono
~~~
Or download the latest release: https://github.com/rektdeckard/departure-mono/releases/latest. Web files are in the repo at public/assets/ (DepartureMono-Regular.woff2, DepartureMono-Regular.otf).

Web usage (standard @font-face, not quoted from the README):
~~~css
@font-face {
  font-family: "Departure Mono";
  src: url("/fonts/DepartureMono-Regular.woff2") format("woff2");
}
.label { font-family: "Departure Mono", monospace; font-size: 11px; }
~~~

## Usage tips (from the README)
- For pixel-perfect results, set the font size to increments of 11px (11, 22, 33...).
- Experiment with tighter or wider tracking (letter-spacing).

## Gotchas
- Pixel fonts get blurry at non-multiple sizes or with fractional scaling; check rendering on Windows and at non-100% zoom.
- Best as an accent, not for long body copy; check contrast and legibility at small sizes.

## Example prompt
> Use Departure Mono at 11px or 22px for the small labels, badges and HUD readouts in this game landing page, with slightly wider tracking. Keep headings and body in our main typefaces.
