# ecp-skillman-marketplace-test

Claude Code plugin marketplace, managed with [ecp-skillman](https://ecp-skillman.itdo.at/).

## Install

### Claude Code CLI

Add the marketplace, then install any plugin by name:

```
/plugin marketplace add ari-ayvazyan/ecp-skillman-marketplace-test
```

```
/plugin install experimental@ecp-skillman-marketplace-test
/plugin install frontend@ecp-skillman-marketplace-test
/plugin install chat-skills@ecp-skillman-marketplace-test
/plugin install code-agent-skills@ecp-skillman-marketplace-test
```

### Claude Code web & app

No commands. Add the repo once in Settings, then pick plugins from the directory.

1. Open **Settings · Plugins** and choose **Add marketplace**.
2. Paste the repo as the URL:

   ```
   ari-ayvazyan/ecp-skillman-marketplace-test
   ```

3. Turn on **Sync automatically**, then **Sync**.
4. In **Directory · Plugins**, open **Personal** and add the plugins you want.

Auto-sync keeps it current on every publish.

<details>
<summary><strong>Other agents</strong> (Cursor, Codex, Copilot, Antigravity, OpenCode, and others)</summary>

Serve the skills live over MCP with [ecp-bridge](https://www.npmjs.com/package/ecp-bridge). Skills stay in this repo and auto-update whenever it changes, with no reinstall needed:

```json
{
  "mcpServers": {
    "ecp-bridge": {
      "command": "npx",
      "args": [
        "-y",
        "ecp-bridge",
        "ari-ayvazyan/ecp-skillman-marketplace-test",
        "experimental,frontend,chat-skills,code-agent-skills"
      ]
    }
  }
}
```

Add that to your MCP client config. The final argument is optional: omit it to serve every plugin in the marketplace, or pass a comma-separated subset as shown.

</details>

<details>
<summary><strong>One-time copy</strong> (no auto-updates)</summary>

Copy the skills once with [Vercel Labs Skills](https://github.com/vercel-labs/skills). This is a snapshot: it will not update when this marketplace changes.

```bash
npx skills@latest add ari-ayvazyan/ecp-skillman-marketplace-test
```

</details>

## Plugins

Each plugin lists its skills with a summary, source, and license.

> | | |
> |---|---|
> | 🤖👤 | invoked either way: Claude can load it on its own, and you can call it with `/name` |
> | 🤖 | self-invoked by the agent only, hidden from the `/` menu |
> | 👤 | user-invoked only, Claude will not load it on its own |

### experimental · v0.1.6

_No description._

```
/plugin install experimental@ecp-skillman-marketplace-test
```

| Skill | Use | What it does | Source | License |
|---|---|---|---|---|
| [game-ui-design](plugins/experimental/skills/game-ui-design) | 🤖👤 | World-class game UI design expertise combining the clarity of Nintendo's UI philosophy, the immersive diegetic interfaces of Dead Space and Metroid Prime, and the competitive readability principles from esports titles. Game UI is the invisible bridge between player intent and game response. Great game UI serves the player without breaking immersion. It communicates critical information at a glance during intense action, guides new players without patronizing veterans, and adapts gracefully from 4K monitors to handheld screens and from keyboard to touch to controller. The best game UI designers understand that every pixel of screen space is sacred - borrowed from the game world itself. Use when "game ui, game interface, hud design, heads up display, game menu, inventory ui, health bar, stamina bar, game hud, minimap, crosshair, reticle, button prompt, controller ui, gamepad navigation, diegetic interface, in-world ui, quest tracker, damage numbers, cooldown indicator, radial menu, game tooltip, game-ui, hud, game-interface, game-menu, controller-ui, diegetic, game-design, accessibility, console, mobile-games" mentioned. | [Source](https://github.com/omer-metin/skills-for-antigravity/tree/e8dcf4e8737921a10088bd5c9eb65e81f74c051f/skills/game-ui-design) | [License](https://github.com/omer-metin/skills-for-antigravity/blob/e8dcf4e8737921a10088bd5c9eb65e81f74c051f/LICENSE) |
| [knowledge-base](plugins/experimental/skills/knowledge-base) | 🤖👤 | Persistent file-based knowledge base of compact learnings and commented references, shared across agents. Use before non-trivial work, creative work or decisions in a field it may cover, when debugging something recurring, or when asked what is known about a topic. Also use when asked to save or ingest a learning, a source such as a link, document or email, or a reference such as a website, image, video, audio or text; never write to it otherwise. | - | - |
| [test-freshness](plugins/experimental/skills/test-freshness) | 🤖👤 | Audit tests that pass despite broken behavior, stale mocks, or changed interfaces in any repository. Use when reviewing test validity or proposing SHA-256 freshness guards; not for routine test execution or CI configuration. | - | - |

**taste**

| Skill | Use | What it does | Source | License |
|---|---|---|---|---|
| [brandkit](plugins/experimental/skills/brandkit) | 🤖👤 | Premium brand-kit image generation skill for creating high-end brand-guidelines boards, logo systems, identity decks, and visual-world presentations. Trained for minimalist, cinematic, editorial, dark-tech, luxury, cultural, security, gaming, developer-tool, and consumer-app brand systems. Optimized for intentional logo concepting, refined composition, sparse typography, strong symbolic meaning, premium mockups, art-directed imagery, and flexible grid layouts. | [Source](https://github.com/Leonxlnx/taste-skill/tree/e988add20dab0fa97d7a76781c48961c8184288e/skills/brandkit) | [License](https://github.com/Leonxlnx/taste-skill/blob/e988add20dab0fa97d7a76781c48961c8184288e/LICENSE) |
| [design-taste-frontend](plugins/experimental/skills/design-taste-frontend) | 🤖👤 | Anti-slop frontend skill for landing pages, portfolios, and redesigns. The agent reads the brief, infers the right design direction, and ships interfaces that do not look templated. Real design systems when applicable, audit-first on redesigns, strict pre-flight check. | [Source](https://github.com/Leonxlnx/taste-skill/tree/e988add20dab0fa97d7a76781c48961c8184288e/skills/taste-skill) | [License](https://github.com/Leonxlnx/taste-skill/blob/e988add20dab0fa97d7a76781c48961c8184288e/LICENSE) |
| [full-output-enforcement](plugins/experimental/skills/full-output-enforcement) | 🤖👤 | Overrides default LLM truncation behavior. Enforces complete code generation, bans placeholder patterns, and handles token-limit splits cleanly. Apply to any task requiring exhaustive, unabridged output. | [Source](https://github.com/Leonxlnx/taste-skill/tree/e988add20dab0fa97d7a76781c48961c8184288e/skills/output-skill) | [License](https://github.com/Leonxlnx/taste-skill/blob/e988add20dab0fa97d7a76781c48961c8184288e/LICENSE) |
| [gpt-taste](plugins/experimental/skills/gpt-taste) | 🤖👤 | Elite UX/UI & Advanced GSAP Motion Engineer. Enforces Python-driven true randomization for layout variance, strict AIDA page structure, wide editorial typography (bans 6-line wraps), gapless bento grids, strict GSAP ScrollTriggers (pinning, stacking, scrubbing), inline micro-images, and massive section spacing. | [Source](https://github.com/Leonxlnx/taste-skill/tree/e988add20dab0fa97d7a76781c48961c8184288e/skills/gpt-tasteskill) | [License](https://github.com/Leonxlnx/taste-skill/blob/e988add20dab0fa97d7a76781c48961c8184288e/LICENSE) |
| [high-end-visual-design](plugins/experimental/skills/high-end-visual-design) | 🤖👤 | Teaches the AI to design like a high-end agency. Defines the exact fonts, spacing, shadows, card structures, and animations that make a website feel expensive. Blocks all the common defaults that make AI designs look cheap or generic. | [Source](https://github.com/Leonxlnx/taste-skill/tree/e988add20dab0fa97d7a76781c48961c8184288e/skills/soft-skill) | [License](https://github.com/Leonxlnx/taste-skill/blob/e988add20dab0fa97d7a76781c48961c8184288e/LICENSE) |
| [image-to-code](plugins/experimental/skills/image-to-code) | 🤖👤 | Elite website image-to-code skill for Codex. For visually important web tasks, it must first generate the design image(s) itself, deeply analyze them, then implement the website to match them as closely as possible. In Codex, it must prefer large, readable, section-specific images instead of tiny compressed boards, generate fresh standalone images for sections or detail views instead of cropping old ones, avoid lazy under-generation, avoid cards-inside-cards-inside-cards UI, and keep the hero clean, spacious, readable, and visible on a small laptop. | [Source](https://github.com/Leonxlnx/taste-skill/tree/e988add20dab0fa97d7a76781c48961c8184288e/skills/image-to-code-skill) | [License](https://github.com/Leonxlnx/taste-skill/blob/e988add20dab0fa97d7a76781c48961c8184288e/LICENSE) |
| [imagegen-frontend-mobile](plugins/experimental/skills/imagegen-frontend-mobile) | 🤖👤 | Elite mobile app image-generation skill for creating premium, app-native screen concepts and flows. Designed for iOS, Android, and cross-platform mobile products. Prioritizes clean hierarchy, comfortably readable text, strong multi-screen consistency, controlled color palettes, non-generic creative direction, textured surfaces, image-led composition, tasteful custom iconography, and clean phone mockup framing. By default, screens should be shown inside a subtle premium iPhone or similar phone mockup with a visible frame, while the main focus stays on the app content itself. This skill generates images only. It does not write code. | [Source](https://github.com/Leonxlnx/taste-skill/tree/e988add20dab0fa97d7a76781c48961c8184288e/skills/imagegen-frontend-mobile) | [License](https://github.com/Leonxlnx/taste-skill/blob/e988add20dab0fa97d7a76781c48961c8184288e/LICENSE) |
| [imagegen-frontend-web](plugins/experimental/skills/imagegen-frontend-web) | 🤖👤 | Elite frontend image-direction skill for generating premium, conversion-aware website design references. CRITICAL OUTPUT RULE — generate ONE separate horizontal image FOR EVERY section. A landing page with 8 sections produces 8 images. Never compress multiple sections into one image. Enforces composition variety (not always left-text / right-image), background-image freedom, varied CTAs, varied hero scales (giant / mid / mini minimalist), narrative concept spine, second-read moments, and a single consistent palette across all images. Optimized for landing pages, marketing sites, and product comps that developers or coding models can accurately recreate. | [Source](https://github.com/Leonxlnx/taste-skill/tree/e988add20dab0fa97d7a76781c48961c8184288e/skills/imagegen-frontend-web) | [License](https://github.com/Leonxlnx/taste-skill/blob/e988add20dab0fa97d7a76781c48961c8184288e/LICENSE) |
| [industrial-brutalist-ui](plugins/experimental/skills/industrial-brutalist-ui) | 🤖👤 | Raw mechanical interfaces fusing Swiss typographic print with military terminal aesthetics. Rigid grids, extreme type scale contrast, utilitarian color, analog degradation effects. For data-heavy dashboards, portfolios, or editorial sites that need to feel like declassified blueprints. | [Source](https://github.com/Leonxlnx/taste-skill/tree/e988add20dab0fa97d7a76781c48961c8184288e/skills/brutalist-skill) | [License](https://github.com/Leonxlnx/taste-skill/blob/e988add20dab0fa97d7a76781c48961c8184288e/LICENSE) |
| [minimalist-ui](plugins/experimental/skills/minimalist-ui) | 🤖👤 | Clean editorial-style interfaces. Warm monochrome palette, typographic contrast, flat bento grids, muted pastels. No gradients, no heavy shadows. | [Source](https://github.com/Leonxlnx/taste-skill/tree/e988add20dab0fa97d7a76781c48961c8184288e/skills/minimalist-skill) | [License](https://github.com/Leonxlnx/taste-skill/blob/e988add20dab0fa97d7a76781c48961c8184288e/LICENSE) |
| [redesign-existing-projects](plugins/experimental/skills/redesign-existing-projects) | 🤖👤 | Upgrades existing websites and apps to premium quality. Audits current design, identifies generic AI patterns, and applies high-end design standards without breaking functionality. Works with any CSS framework or vanilla CSS. | [Source](https://github.com/Leonxlnx/taste-skill/tree/e988add20dab0fa97d7a76781c48961c8184288e/skills/redesign-skill) | [License](https://github.com/Leonxlnx/taste-skill/blob/e988add20dab0fa97d7a76781c48961c8184288e/LICENSE) |
| [stitch-design-taste](plugins/experimental/skills/stitch-design-taste) | 🤖👤 | Semantic Design System Skill for Google Stitch. Generates agent-friendly DESIGN.md files that enforce premium, anti-generic UI standards — strict typography, calibrated color, asymmetric layouts, perpetual micro-motion, and hardware-accelerated performance. | [Source](https://github.com/Leonxlnx/taste-skill/tree/e988add20dab0fa97d7a76781c48961c8184288e/skills/stitch-skill) | [License](https://github.com/Leonxlnx/taste-skill/blob/e988add20dab0fa97d7a76781c48961c8184288e/LICENSE) |

### frontend · v0.1.7

_No description._

```
/plugin install frontend@ecp-skillman-marketplace-test
```

| Skill | Use | What it does | Source | License |
|---|---|---|---|---|
| [git-sync-demo](plugins/frontend/skills/git-sync-demo) | 🤖👤 | Demo skill uploaded by a git push to test ecp-skillman git sync. Use when asked to say hello from git sync. | - | - |

**web**

| Skill | Use | What it does | Source | License |
|---|---|---|---|---|
| [favicon-generator](plugins/frontend/skills/favicon-generator) | 👤 | Generate professional-quality favicons. Trigger when you need favicons, app icons, or browser tab icons. | - | - |
| [og-image-creator](plugins/frontend/skills/og-image-creator) | 👤 | Smart OG image generation that studies your codebase, understands routes and brand identity, then creates contextually appropriate Open Graph images using Playwright and React components. | - | - |
| [seo-optimizer](plugins/frontend/skills/seo-optimizer) | 👤 | Comprehensive SEO optimization for web applications. Use when asked to improve search rankings, add meta tags, create structured data, generate sitemaps, optimize for Core Web Vitals, or analyze SEO issues. Works with Next.js, Astro, React, and static HTML sites. | - | - |

**web/planning**

| Skill | Use | What it does | Source | License |
|---|---|---|---|---|
| [color-architect](plugins/frontend/skills/color-architect) | 👤 | Generates strategic color palettes. Use when creating or updating app color schemes, theming, or brand colors. | - | - |
| [minimalist-web-design](plugins/frontend/skills/minimalist-web-design) | 👤 | Designs and reviews minimalist, editorial-feeling web interfaces to a 2026 standard — distinctive layouts, extreme typographic hierarchy, restrained-but-bold color, strict performance budgets, and motion/SVG developer handoff. Use when designing a landing page or marketing site, auditing an existing design for generic "visual recycling," or preparing animated SVGs (e.g. GSAP DrawSVG) for developer handoff. | - | - |

### chat-skills · v0.1.16

Web/Chat Skills

```
/plugin install chat-skills@ecp-skillman-marketplace-test
```

| Skill | Use | What it does | Source | License |
|---|---|---|---|---|
| [caveman](plugins/chat-skills/skills/caveman) | 👤 | Ultra-compressed communication mode. Use when user says "caveman mode" or invokes /caveman. | - | - |
| [clear-language](plugins/chat-skills/skills/clear-language) | 🤖👤 | Call this skill to respond in a user readable way | - | - |
| [edit-article](plugins/chat-skills/skills/edit-article) | 👤 | Edit and improve articles by restructuring sections, improving clarity, and tightening prose. Use when user wants to edit, revise, or improve an article draft. | [Source](https://github.com/mattpocock/skills/tree/ed37663cc5fbef691ddfecd080dff42f7e7e350d/skills/personal/edit-article) | [License](https://github.com/mattpocock/skills/blob/ed37663cc5fbef691ddfecd080dff42f7e7e350d/LICENSE) |
| [formatted-summary](plugins/chat-skills/skills/formatted-summary) | 👤 | Summarizes texts in well digestible way | - | - |
| [generate-app-names](plugins/chat-skills/skills/generate-app-names) | 👤 | Generates strategic product and application names using linguistic engineering. Trigger when invoked with /generate-app-names | - | - |
| [grilling](plugins/chat-skills/skills/grilling) | 🤖👤 | Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases. | [Source](https://github.com/mattpocock/skills/tree/6654f6b60cd9d5be8b54c6fafe44346dabeb3b76/skills/productivity/grilling) | [License](https://github.com/mattpocock/skills/blob/6654f6b60cd9d5be8b54c6fafe44346dabeb3b76/LICENSE) |
| [humanizer](plugins/chat-skills/skills/humanizer) | 🤖👤 | Remove signs of AI-generated writing from text. Use when editing or reviewing text to make it sound more natural and human-written. Based on Wikipedia's comprehensive "Signs of AI writing" guide. Detects and fixes patterns including: inflated symbolism, promotional language, superficial -ing analyses, vague attributions, em dash overuse, rule of three, AI vocabulary words, passive voice, negative parallelisms, and filler phrases. | [Source](https://github.com/blader/humanizer/tree/523374dee72d67c7b2b5f858ea0094ffda49c3ac) | [License](https://github.com/blader/humanizer/blob/523374dee72d67c7b2b5f858ea0094ffda49c3ac/LICENSE) |
| [i-have-adhd](plugins/chat-skills/skills/i-have-adhd) | 👤 | Shape output for a reader with ADHD: lead with the next action, number multi-step work, restate state across turns, suppress tangents, give specific time estimates, make wins visible. Invoke with /i-have-adhd; stays on until "stop adhd mode". | [Source](https://github.com/ayghri/i-have-adhd/tree/7b9069b39972e269e61bd95c2f66ebb90cac6a02/skills/i-have-adhd) | [License](https://github.com/ayghri/i-have-adhd/blob/7b9069b39972e269e61bd95c2f66ebb90cac6a02/LICENSE) |
| [micro-spec](plugins/chat-skills/skills/micro-spec) | 👤 | Turn a project idea into a minimal, on-point SPEC.md (caveman style — least text, max info). Use when the user runs /micro-spec or asks to spec out / document a project idea. | - | - |

### code-agent-skills · v0.1.16

Coding Agent Skills

```
/plugin install code-agent-skills@ecp-skillman-marketplace-test
```

| Skill | Use | What it does | Source | License |
|---|---|---|---|---|
| [archify](plugins/code-agent-skills/skills/archify) | 👤 | Create polished, validated architecture, workflow, sequence, data-flow, and lifecycle/state diagrams. Use when the user asks to visualize system architecture, infrastructure, cloud/security/network topology, technical workflows, API call sequences, request lifecycles, data pipelines, ETL/ELT, data lineage, state machines, or to convert/beautify Mermaid. | [Source](https://github.com/tt-a1i/archify/tree/c6519401f7b91b9d43011657880893b0a8955548/archify) | [License](https://github.com/tt-a1i/archify/blob/c6519401f7b91b9d43011657880893b0a8955548/archify/LICENSE) |
| [architecture-decisions](plugins/code-agent-skills/skills/architecture-decisions) | 🤖👤 | ALWAYS Execute this skills before deciding any technical/architectural matter, to avoid reintroducing already-solved issues. | - | - |
| [architecture-plan](plugins/code-agent-skills/skills/architecture-plan) | 🤖👤 | Generate concise, mobile-friendly architecture cards for reviewing plans, proposed changes, finished work and commit overviews. | - | - |
| [diagnosing-bugs](plugins/code-agent-skills/skills/diagnosing-bugs) | 🤖👤 | Diagnosis loop for hard bugs and performance regressions. Use when the user says "diagnose"/"debug this", or reports something broken/throwing/failing/slow. | [Source](https://github.com/mattpocock/skills/tree/6654f6b60cd9d5be8b54c6fafe44346dabeb3b76/skills/engineering/diagnosing-bugs) | [License](https://github.com/mattpocock/skills/blob/6654f6b60cd9d5be8b54c6fafe44346dabeb3b76/LICENSE) |
| [gauntlet-loop](plugins/code-agent-skills/skills/gauntlet-loop) | 👤 | Create a .md file for a goal driven gauntlet loop | - | - |
| [image-gen-edit-agy](plugins/code-agent-skills/skills/image-gen-edit-agy) | 🤖👤 | Generate or modify an image with ai by using agy | - | - |
| [svg-critic](plugins/code-agent-skills/skills/svg-critic) | 🤖👤 | Advanced instructions, protocols, and evaluation rubrics for SVG critique agents auditing vector graphic recreations against reference images in a Gauntlet Loop. | - | - |
| [tdd](plugins/code-agent-skills/skills/tdd) | 🤖👤 | Test-driven development. Use when the user wants to build features or fix bugs test-first, mentions "red-green-refactor", or wants integration tests. | [Source](https://github.com/mattpocock/skills/tree/6654f6b60cd9d5be8b54c6fafe44346dabeb3b76/skills/engineering/tdd) | [License](https://github.com/mattpocock/skills/blob/6654f6b60cd9d5be8b54c6fafe44346dabeb3b76/LICENSE) |
| [teach](plugins/code-agent-skills/skills/teach) | 👤 | Teach the user a new skill or concept, within this workspace. | [Source](https://github.com/mattpocock/skills/tree/6654f6b60cd9d5be8b54c6fafe44346dabeb3b76/skills/productivity/teach) | [License](https://github.com/mattpocock/skills/blob/6654f6b60cd9d5be8b54c6fafe44346dabeb3b76/LICENSE) |

**meta**

| Skill | Use | What it does | Source | License |
|---|---|---|---|---|
| [create-agent-skills](plugins/code-agent-skills/skills/create-agent-skills) | 👤 | Expert guidance for Claude Code Skills. Use when working with SKILL.md files, authoring new skills, improving existing skills, or understanding skill structure. | - | - |
| [init-agent-project](plugins/code-agent-skills/skills/init-agent-project) | 👤 | Bootstraps a project for AI-agent usage in any agent. | - | - |
| [mcp-builder](plugins/code-agent-skills/skills/mcp-builder) | 👤 | Guide for creating high-quality MCP (Model Context Protocol) servers that enable LLMs to interact with external services through well-designed tools. Use when building MCP servers to integrate external APIs or services, whether in Python (FastMCP) or Node/TypeScript (MCP SDK). | - | - |

**planning**

| Skill | Use | What it does | Source | License |
|---|---|---|---|---|
| [codebase-design](plugins/code-agent-skills/skills/codebase-design) | 🤖👤 | Shared vocabulary for designing deep modules. Use when the user wants to design or improve a module's interface, find deepening opportunities, decide where a seam goes, make code more testable or AI-navigable, or when another skill needs the deep-module vocabulary. | [Source](https://github.com/mattpocock/skills/tree/6654f6b60cd9d5be8b54c6fafe44346dabeb3b76/skills/engineering/codebase-design) | [License](https://github.com/mattpocock/skills/blob/6654f6b60cd9d5be8b54c6fafe44346dabeb3b76/LICENSE) |
| [improve-codebase-architecture](plugins/code-agent-skills/skills/improve-codebase-architecture) | 👤 | Scan a codebase for deepening opportunities, present them as a visual HTML report, then grill through whichever one you pick. | [Source](https://github.com/mattpocock/skills/tree/6654f6b60cd9d5be8b54c6fafe44346dabeb3b76/skills/engineering/improve-codebase-architecture) | [License](https://github.com/mattpocock/skills/blob/6654f6b60cd9d5be8b54c6fafe44346dabeb3b76/LICENSE) |

---

_Generated by [ecp-skillman](https://ecp-skillman.itdo.at/). Most files here are generated and get overwritten: read [AGENTS.md](AGENTS.md) before editing._
