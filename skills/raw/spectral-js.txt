---
name: spectral-js
description: Use when generating color palettes, tints, shades or gradients that should mix like real paint (blue + yellow gives green, not gray) instead of muddy RGB blends, or for realistic color mixing in canvas, WebGL or creative-coding work. Reference skill for Spectral.js.
---

# Spectral.js

A lightweight JavaScript library for realistic, paint-like color mixing based on the Kubelka-Munk theory. It also uses OKLab/OKLCh for perceptual work and gamut mapping.

- Repo: https://github.com/rvanwijnen/spectral.js
- Demo: https://spectraljs.com
- License: MIT
- Checked 2026-12-14: about 1.3K stars, last commit 2026-01-01

## When to use it
- Building palette ramps between two brand colors that stay lively in the middle.
- Gradients that avoid the gray dead zone of plain RGB interpolation.
- Color pickers, painting tools, generative art; a GLSL port (spectral.glsl) mixes 2-4 colors on the GPU.

## Install (from the README)
~~~
npm install spectral.js
~~~
Or in HTML: <script src="spectral.js"><\/script>

## API (from the README)
~~~js
let color = new spectral.Color('#002185');

let color1 = new spectral.Color('#002185');
let color2 = new spectral.Color('#FCD200');
let mix = spectral.mix([color1, 0.5], [color2, 0.5]);
console.log(mix.toString()); //#3D933E

// palette: gradual steps between two colors
let palette = spectral.palette(color1, color2, 8);

// gradient: color at position t (0-1) across stops
let gradient = spectral.gradient(t, [color1, 0], [color2, 0.5], [color3, 1]);

// tinting strength: reduce a dominant color's influence
color1.tintingStrength = 0.35;
~~~

Color accepts hex, rgb() strings or [r, g, b] arrays. Color exposes sRGB, lRGB, XYZ, OKLab, OKLCh, luminance, inGamut(), toGamut({ method }) and toString({ format, method }).

## Gotchas
- Version 3.0 broke compatibility with 2.0.2: mix, palette and gradient now expect Color objects, not raw hex strings.
- Tinting strength is perceptual; the README says there is no programmatic way to know a color is too dominant.
- Palette mixes are for color exploration; always check contrast of the resulting text/background pairs.

## Example prompt
> Generate a 9-step palette from our brand blue to our accent yellow with Spectral.js (spectral.palette), output the hex values as CSS custom properties, and compare it side by side with a plain RGB interpolation. Report WCAG contrast of each step against white and near-black.
