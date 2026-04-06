<h1 align="center">promptkit</h1>

<p align="center"><strong>Configure your stack. Describe your project. Get a phased AI development plan.</strong></p>


promptkit is a single-file interactive tool that generates a ready-to-paste mega prompt for any AI chat (Claude, ChatGPT, Cursor, etc). You configure your tech stack, design preferences, and project description — it outputs a structured prompt that tells the AI to create a complete `PHASES.md` development roadmap with copy-paste prompts for every phase.

<div align="center">
  <h3>Prompt Kit UI Preview</h3>
  <p>Full-page screenshot of the promptkit interface.</p>
  <img src="./prompt-kit.png" alt="Promptkit full page UI screenshot" width="100%" />
</div>

### What it solves

Starting a new project with AI tools means repeating the same context over and over: what's your stack, what are your conventions, what should be built first. promptkit captures all of that once, then generates a single prompt that gives any AI the full picture — so the AI creates your entire build plan in one shot.

### How it works

1. **Select your stack** — framework, language, styling, backend, extras
2. **Set design preferences** — icon library (no emojis), typography style
3. **Describe your project** — paste features, a PRD, or a requirements doc
4. **Toggle options** — CLAUDE.md/.cursorrules, MCP servers, testing, PWA, deployment
5. **Generate** — copies a structured prompt that produces a phase-by-phase `PHASES.md`

### What the generated prompt produces

The AI will output a `PHASES.md` containing:

- **Phase 0** — project setup, tooling config, AI rule files (CLAUDE.md + .cursorrules)
- **Phase 1–N** — feature phases (1–3 hours each) with AI tool assignments, paste-ready prompts, edge cases, and config file updates
- **Final Phase** — responsiveness audit, accessibility, performance, deployment
- **Quick Reference** — file index, tool decision matrix, common commands

### Key features

- Icon library selection (Lucide, Phosphor, Heroicons, Tabler, Iconoir, Remix) — enforced across the entire project, no emojis
- Typography style preference baked into every generated prompt
- PWA toggle with framework-specific instructions (Vite vs Next.js)
- Living CLAUDE.md and .cursorrules that update with every phase
- Custom tech additions for anything not in the preset list

### Usage

Open `promptkit.html` in any browser. No dependencies, no build step, no server.

---

*Open before every project. Configure once, build with clarity.*
