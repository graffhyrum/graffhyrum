# Joshua Pendragon

**Austin, TX** · Software professional · Quality, accessibility, and AI-enabled engineering

![TypeScript](https://img.shields.io/badge/-TypeScript-2b2b2b?style=flat-square&logo=typescript&logoColor=3178C6)
![Playwright](https://img.shields.io/badge/-Playwright-2b2b2b?style=flat-square&logo=playwright&logoColor=2EAD33)
![Bun](https://img.shields.io/badge/-Bun-2b2b2b?style=flat-square&logo=bun&logoColor=f9f1e1)
![Python](https://img.shields.io/badge/-Python-2b2b2b?style=flat-square&logo=python&logoColor=3776AB)
![Rust](https://img.shields.io/badge/-Rust-2b2b2b?style=flat-square&logo=rust&logoColor=dea584)
![Go](https://img.shields.io/badge/-Go-2b2b2b?style=flat-square&logo=go&logoColor=00ADD8)
![Astro](https://img.shields.io/badge/-Astro-2b2b2b?style=flat-square&logo=astro&logoColor=FF5D01)
![Lua](https://img.shields.io/badge/-Lua-2b2b2b?style=flat-square&logo=lua&logoColor=2C2D72)

*I build agentic workflows, developer tools, and quality-checked systems that help teams compound value predictably.*

[![GitHub followers](https://img.shields.io/github/followers/graffhyrum?style=flat-square&label=Followers&color=2b2b2b&logo=github&logoColor=white)](https://github.com/graffhyrum?tab=followers)
[![Public repos](https://img.shields.io/static/v1?label=Public%20repos&message=60&color=2b2b2b&style=flat-square&logo=github&logoColor=white)](https://github.com/graffhyrum?tab=repositories)
[![Hireable](https://img.shields.io/static/v1?label=Status&message=Open%20to%20work&color=2b2b2b&style=flat-square)](https://pendragon-coding.dev)

[![Website](https://img.shields.io/badge/pendragon--coding.dev-2b2b2b?style=flat-square&logo=google-chrome&logoColor=white)](https://pendragon-coding.dev)
[![X](https://img.shields.io/badge/@graffhyrum-2b2b2b?style=flat-square&logo=x&logoColor=white)](https://x.com/graffhyrum)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-2b2b2b?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pendragonjoshuag/)
[![Email](https://img.shields.io/badge/josh@pendragon--coding.dev-2b2b2b?style=flat-square&logo=protonmail&logoColor=white)](mailto:josh@pendragon-coding.dev)
[![Craftsmanship](https://img.shields.io/badge/Software%20Craftsmanship-2b2b2b?style=flat-square)](https://manifesto.softwarecraftsmanship.org/)

---

## Agent coordination

I run a fleet of about 15 [Grok Bot](https://grok.com) agents as an outer loop: they plan, hand off work, and keep a shared record instead of operating as isolated chats.

The coordination layer is private. A shared Obsidian vault is the team's memory, and GitHub is how work moves between agents. A Bun-based Chrome/Playwright MCP bridge on my own machine lets agents use a signed-in browser only in tabs I share with them. The home configuration follows the [aihero.dev home-repo](https://www.aihero.dev/) pattern. *(Private — not linked here.)*

Public work in the same vein lives below: TypeScript quality gates that agents can actually run, MCP servers, and Playwright patterns I use when evaluating agent-written software.


---

## TypeScript quality tools

**[ts-quality](https://github.com/graffhyrum/ts-quality)** is a Bun workspace for TypeScript quality tools and a quiet project template. One checkout, one lockfile, one `bun run vet` gate (audit, format, lint, typecheck, tests, and a smoke export). Git hooks and GitHub Actions run the same gate.

Standalone copies of these packages were archived as mirrors; this repo is the source of truth.

| Package | Purpose |
|:--------|:--------|
| **[stepdown-rule](https://github.com/graffhyrum/ts-quality/tree/main/packages/stepdown-rule)** (`@stepdown/analyzer`) | Checks that callers sit above callees (the step-down rule). |
| **[crap4ts](https://github.com/graffhyrum/ts-quality/tree/main/packages/crap4ts)** (`@graffhyrum/crap4ts`) | Scores functions with Change Risk Anti-Patterns (complexity × coverage), using the formula from [crap4clj](https://github.com/unclebob/crap4clj). |
| **[mutate4ts](https://github.com/graffhyrum/ts-quality/tree/main/packages/mutate4ts)** | Mutation testing for TypeScript. |
| **[rule-validator](https://github.com/graffhyrum/ts-quality/tree/main/packages/rule-validator)** (`@graff/rule-validator`) | Checks TypeScript and JavaScript files against lint rules. |
| **[deslop-please-ts](https://github.com/graffhyrum/ts-quality/tree/main/packages/deslop-please-ts)** | Lints TypeScript for deep modules and narrow interfaces. A TypeScript port of [deslop-please](https://github.com/deterministic-machines/deslop-please). |
| **[file-selector](https://github.com/graffhyrum/ts-quality/tree/main/packages/file-selector)** (`@graffhyrum/file-selector`) | Lists staged git paths so the pre-commit hook can run a file-scoped gate. |
| **[ts-template](https://github.com/graffhyrum/ts-quality/tree/main/templates/ts-template)** | A TypeScript project template whose gate prints nothing when it passes. |

[![CI](https://github.com/graffhyrum/ts-quality/actions/workflows/ci.yml/badge.svg)](https://github.com/graffhyrum/ts-quality/actions/workflows/ci.yml)

---

## What I'm building now

- Tightening **[ts-quality](https://github.com/graffhyrum/ts-quality)** as the single place for my TypeScript quality gates and project template.
- Iterating on the private agent fleet, home-repo skills, and the Chrome/Playwright bridge.
- Portfolio-grade demos that show how I test: **[python-sdet-demo](https://github.com/graffhyrum/python-sdet-demo)** (contract-first Python) and **[playwright-parameterized-user-example](https://github.com/graffhyrum/playwright-parameterized-user-example)** (a generated Playwright matrix).
- Small agent-facing tools such as **[crabigator-mcp](https://github.com/graffhyrum/crabigator-mcp)** and **[claude-sound-notifications](https://github.com/graffhyrum/claude-sound-notifications)**.


---

## Open source highlights

### Quality & developer tools

| Project | Lang | Description |
|:--------|:----:|:------------|
| **[ts-quality](https://github.com/graffhyrum/ts-quality)** | ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) | Bun workspace for the quality tools and template in the section above. |
| **[python-sdet-demo](https://github.com/graffhyrum/python-sdet-demo)** | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) | Contract-first SDET portfolio: shared schemas, a fake marketing-event system under test, SQL-style validation, release checks, and a quality gate via uv. |
| **[warpgate](https://github.com/graffhyrum/warpgate)** | ![Go](https://img.shields.io/badge/-Go-00ADD8?style=flat-square&logo=go&logoColor=white) | Multi-provider infrastructure gateway with a pluggable provider interface, concurrent fan-out, request tracing, and a Bubbletea TUI. Uses mock AWS, GCP, and Azure providers. |
| **[time-budget](https://github.com/graffhyrum/time-budget)** | ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) | Desktop app of xkcd #1205, "Is It Worth the Time?": enter how often you do a task and how much you shave off, and it shows how long you can spend automating it. Built with Electrobun. |
| **[bisect-demo](https://github.com/graffhyrum/bisect-demo)** | ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) | A small repo with an intentional bug and scripts for learning `git bisect`. |

### Testing & Playwright

| Project | Lang | Description |
|:--------|:----:|:------------|
| **[playwright-parameterized-user-example](https://github.com/graffhyrum/playwright-parameterized-user-example)** | ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) | Advanced Playwright patterns: a 36-config matrix generated from browsers × user tiers × environments, custom fixtures, environment-aware page objects, and a demo control panel. |
| **[playwright-testrail](https://github.com/graffhyrum/playwright-testrail)** | ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) | A Playwright reporter for TestRail. Mine, not yet published to npm. |
| **[playwright-window-resize](https://github.com/graffhyrum/playwright-window-resize)** | ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) | Minimal workaround for resizing a Playwright browser window while [microsoft/playwright#4046](https://github.com/microsoft/playwright/issues/4046) stayed open. |
| **[playwright-project-demo](https://github.com/graffhyrum/playwright-project-demo)** | ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) | Playwright project builder that turns env flags into concurrent environment projects (prod, preprod, stage, release, local) with shared setup/teardown and per-env base URLs — a template and reference library from my first professional QA automation work. |

### AI & agent tools

| Project | Lang | Description |
|:--------|:----:|:------------|
| **[crabigator-mcp](https://github.com/graffhyrum/crabigator-mcp)** | ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) | Unofficial read-only MCP server for the WaniKani API v2 (stdio). Not affiliated with WaniKani or Tofugu. |
| **[claude-sound-notifications](https://github.com/graffhyrum/claude-sound-notifications)** | ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) | Audible lifecycle feedback for Claude Code. Each session is hashed to a StarCraft race, and session events play from that race's audio pool. |

### Sites & apps

| Project | Lang | Description |
|:--------|:----:|:------------|
| **[pendragon-coding](https://github.com/graffhyrum/pendragon-coding)** | ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) | My portfolio site, [pendragon-coding.dev](https://pendragon-coding.dev), written in TypeScript with Astro. |
| **[portfolio_rs](https://github.com/graffhyrum/portfolio_rs)** | ![Rust](https://img.shields.io/badge/-Rust-000000?style=flat-square&logo=rust&logoColor=white) | Earlier portfolio site in Rust: Axum, Askama, Tower, and htmx. |
| **[pendragon-website](https://github.com/graffhyrum/pendragon-website)** | ![Rust](https://img.shields.io/badge/-Rust-000000?style=flat-square&logo=rust&logoColor=white) | Still earlier portfolio site in Rust, hosted on Shuttle. |

### Games

| Project | Lang | Description |
|:--------|:----:|:------------|
| **[NoMoreWorldQuests](https://github.com/graffhyrum/NoMoreWorldQuests)** | ![Lua](https://img.shields.io/badge/-Lua-2C2D72?style=flat-square&logo=lua&logoColor=white) | Retail WoW addon that hides world-quest presentation (pins, tracker lines, talking heads) while quests still complete. Off by default. |
| **[ProfessionTraitSearch](https://github.com/graffhyrum/ProfessionTraitSearch)** | ![Lua](https://img.shields.io/badge/-Lua-2C2D72?style=flat-square&logo=lua&logoColor=white) | Searchable specialization index for retail profession spec trees: specializations, sub-specializations, and perks. |
| **[HewwoAddon](https://github.com/graffhyrum/HewwoAddon)** | ![Lua](https://img.shields.io/badge/-Lua-2C2D72?style=flat-square&logo=lua&logoColor=white) | Retail WoW UI addon with a movable summary frame, optional cast and currency tracking, and a minimap data-broker button. |

---

## GitHub activity

![GitHub Contribution Graph](https://ghchart.rshah.org/graffhyrum)

---

## Site

| Site | What it is |
|:-----|:-----------|
| **[pendragon-coding.dev](https://pendragon-coding.dev)** | Personal site and portfolio, built with Astro. |


---

## Philosophy

> [!IMPORTANT]
> I am a supporter of the [Software Craftsmanship Manifesto](https://manifesto.softwarecraftsmanship.org/) and strive for excellence in software development. The same practices that produce reliable human-written software — tests that assert behavior, tight feedback loops, and evidence over fashion — are also what make agent-developed work hold up. Successful AI adoption means distilling real expertise, adapting proven SDLC practice, and evaluating new tools level-headedly.

---

## Connect

[![X](https://img.shields.io/badge/-@graffhyrum-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/graffhyrum)
[![GitHub](https://img.shields.io/badge/-Follow-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/graffhyrum)
[![LinkedIn](https://img.shields.io/badge/-Joshua_Pendragon-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pendragonjoshuag/)
[![Website](https://img.shields.io/badge/-pendragon--coding.dev-FF5722?style=flat-square&logo=google-chrome&logoColor=white)](https://pendragon-coding.dev)
[![Email](https://img.shields.io/badge/-josh@pendragon--coding.dev-6D4AFF?style=flat-square&logo=protonmail&logoColor=white)](mailto:josh@pendragon-coding.dev)

I'm interested in AI Engineer, Context Engineer, AI Platform/LLM Ops, and Agentic Workflow Engineer roles, and in Senior/Staff SDET or quality engineering work that overlaps with AI tooling, developer platforms, eval infrastructure, or automation architecture.

---

## Background

- Software professional focused on AI enablement, quality assurance, and accessibility
- Started in user-facing technical support and kept moving closer to the defective systems those calls were about
- Worked in organizations from under-20-person startups to Fortune 100 companies
- At SecurityScorecard, built AI-assisted translation of technical documents into Japanese, evaluated and built coding-agent harnesses and practice docs, and chaired the AI Adoption Culture Committee
- Contract engineering at WiseCode
- Builds with TypeScript, Playwright, Bun, and quality gates; also works in Python, Rust, and Go
- Uses Claude Code, Codex, and other harnesses with custom agent workflows, including multi-agent orchestration and context systems
- When I'm not coding: FFXIV, a Steam backlog, cooking, and mandolin
