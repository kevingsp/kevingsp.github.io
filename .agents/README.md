# NYshift design skills

This project includes the Playful Design Router and its 43 companion skills in `.agents/skills/`. Complete skill folders retain upstream references, scripts, templates and licenses. This is a pinned copy; see `upstream.json` for its source commit. Installation copied files only and ran no third-party scripts.

Open this repository as the project in Codex to discover repository skills. Local and cloud environments need a checkout containing these files. This does not install personal skills on a computer or add an account-wide plugin. Codex normally detects skill changes automatically; restart the session if they are missing.

Use `$playful-design-router` to choose a workflow, or mention a specific skill. Skills that require explicit invocation retain their upstream settings. The collection includes Benji Taylor's Stageshow; use the installed copy rather than installing another version with the same name.

The user's MapleStory material direction and this project's established conventions take precedence over generic styling defaults. Installing the collection does not change the website.

Sources and licenses: https://github.com/Playful-Design/router . Original author attributions and all license files supplied by the upstream collection are retained.

## Reference cards

Twenty reference skills from @0xclayo's list of design repos (https://x.com/0xclayo/status/2132240846791774615) sit beside the collection in `.agents/skills/`. Each is a short SKILL.md that points to an upstream GitHub repo; the repos keep their own licenses. They form a separate reference shelf, apart from the five purpose groups. `references.json` is the shelf's index: its `groups` list orders the cards by kind (Product design, Type, Color, Patterns & icons, Motion & video, 3D & WebGL, Components, Workflow), and each card records its group, author, repo and license. Other skills can point to this file, or to the published https://nyshift.com/skills/reference.json, to find the shelf. Several carry stricter terms: Canvas UI (MIT + Commons Clause), CozyClay (AGPL-3.0-or-later), Superdesign (AGPL-3.0 with commercial-only files) and Figma to Code (GPL-3.0). The list's `animate` card is installed as `animate-video`, because Emil Kowalski's `animate` already uses that name. Seven cards had their description wrapped in quotes so the frontmatter parses as YAML; the wording is unchanged.

Product Design Rules (https://github.com/smmd999/product-design-rules) was added on December 21, 2026, separately from that list. Its repo states no license, so the card links to it and copies none of its files.
