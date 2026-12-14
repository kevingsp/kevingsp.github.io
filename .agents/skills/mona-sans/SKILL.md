---
name: mona-sans
description: Use when a product, web or brand design needs a free, versatile variable sans-serif with weight, width, optical size and italic axes, for headlines and UI text. Reference skill for GitHub's Mona Sans typeface.
---

# Mona Sans

A strong, versatile variable typeface from GitHub, designed with Degarism and inspired by industrial-era grotesques. Works across product, web and print. Its companion is Hubot Sans.

- Repo: https://github.com/github/mona-sans
- Download: https://github.com/github/mona-sans/releases/latest
- License: SIL Open Font License 1.1
- Checked 2026-12-14: about 4.2K stars, last commit 2026-09-29

## Axes
- Weight (wght) 200-900, width (wdth) 75 (Condensed) to 125 (Expanded), italic (ital) 0/1, optical size (opsz) 1-100 (1-20 for body text, 21-100 for display).
- Also monospace styles. Ten stylistic sets (ss01-ss10) and seven ligatures.

## Web usage (from the README)
Use MonaSansVF[wdth,wght,opsz,ital] to access the whole design space:
~~~css
@font-face {
  font-family: 'Mona Sans VF';
  src:
    url('MonaSansVF[wdth,wght,opsz,ital].woff2') format('woff2 supports variations'),
    url('MonaSansVF[wdth,wght,opsz,ital].woff2') format('woff2-variations');
  font-weight: 200 900;
  font-stretch: 75% 125%;
  font-optical-sizing: auto;
}
html {
  font-family: 'Mona Sans VF';
}
~~~

~~~css
.heading {
  font-variation-settings: "wght" 700, "wdth" 125, "opsz" 72; /* Bold, Expanded, Display size */
}
.body-text {
  font-variation-settings: "wght" 400, "wdth" 100, "opsz" 12; /* Regular, Normal width, Text size */
}
~~~

Stylistic sets:
~~~css
html {
  font-family: 'Mona Sans VF';
  font-feature-settings: "ss01" on, "ss03" on, "ss05" on;
}
~~~

Preload to reduce layout shift:
~~~html
<link rel="preload" href="MonaSansVF[wdth,wght,opsz,ital].woff2" as="font" type="font/woff2" crossorigin>
~~~

Files live in the repo under fonts/webfonts/variable/ (subsets exist, e.g. MonaSansVF[opsz,wght].woff2, if you don't need every axis).

## Gotchas
- If you only need weight and optical size, a subset variable file is smaller than the full four-axis file.
- OFL: fine for commercial and web use; don't sell the font itself, and keep the license if you redistribute it.

## Example prompt
> Set this landing page in Mona Sans: display headings at wght 700, wdth 125, opsz 72, body at wght 400, opsz 12, with optical sizing auto. Self-host the WOFF2 and preload it.
