---
name: app-store-screenshots
description: Use when creating App Store, Mac App Store or Google Play marketing screenshots or store creative assets for an app, from real app captures, with device frames, headlines, locales and exact export sizes. Reference skill pointing to the app-store-screenshots agent skill.
---

# App Store Screenshots

An agent skill that scaffolds a production-ready Next.js editor for App Store and Google Play marketing screenshots: connected canvas, real device frames, inspector controls, persistent project state, and export bundles at store-ready sizes.

- Repo: https://github.com/ParthJadhav/app-store-screenshots
- Skill: skills/app-store-screenshots/SKILL.md
- License: MIT (Apple's bundled device bezels are licensed by Apple for mock-ups of apps for Apple platforms only)
- Checked 2026-12-14: about 8.3K stars, last commit 2026-12-13

## This repo is already an agent skill
It builds a full screenshot editor, not a one-off image. Supports iPhone, iPhone Duo, iPad, Vision Pro, Apple TV, Apple Watch, CarPlay, Mac, Android phone/tablet and Play feature graphic; locales and RTL; 18 named visual styles with specs (skills/app-store-screenshots/style-prompts/) and a headline copy library (copy-ideas.md). Deck state lives in app-store-screenshots.json.

## Install (from the README)
~~~bash
npx skills add ParthJadhav/app-store-screenshots
npx skills add ParthJadhav/app-store-screenshots -g            # global
npx skills add ParthJadhav/app-store-screenshots -a claude-code # one agent
~~~
Manual: git clone https://github.com/ParthJadhav/app-store-screenshots ~/.claude/skills/app-store-screenshots

Requirements: Node.js 20.9+, and bun, pnpm, yarn or npm.

## Use
~~~text
Build App Store and Google Play screenshots for my app.
~~~
The skill asks for app context, source screenshots, platforms, locales, visual direction and slide count first.

## Export sizes (examples from the README)
iPhone 6.9" 1320 x 2868; iPhone 6.5" 1284 x 2778; iPad 13" 2064 x 2752; Mac 2880 x 1800; Play phone 1080 x 1920; Play feature graphic 1024 x 500.

## Design standards (from the README)
- Screenshots are ads, not documentation; each slide sells one clear user outcome.
- Headlines should pass the one-second thumbnail test.
- Adjacent slides vary layout and device placement; cross-screen elements never split required text.

## Example prompt (from the README)
> Build App Store screenshots for my habit tracker. The app helps people stay consistent with simple daily routines. I want 6 slides, clean minimal style, warm neutrals, and a calm premium feel.
