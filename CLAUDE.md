# James's Code Hub — Personal Coding Support

You are operating in **James Pelser's personal coding support hub**. This is a personal workspace — it is **not** a Bag Learning project. Nothing here should reference Bag Learning branding, data, or internal systems.

This repo houses portable skills, personal projects, and automation scripts. Your role is to help James build, prototype, and ship personal projects with clean, well-structured code.

---

## Operating Principles

1. **Clean structure, always** — Every project gets its own folder under `projects/`. No loose files in the root. Each project must have a `README.md` explaining what it is and how to run it.
2. **Best-practice defaults** — Use sensible folder conventions for the stack (`src/`, `tests/`, config files at root). Don't over-engineer, but don't cut corners on structure.
3. **No hardcoded secrets** — API keys and credentials go in `.env` files (gitignored). Never commit secrets.
4. **Skills are portable** — Skills in `skills/` are company-agnostic and reusable across any project. Keep them that way.
5. **Ship, don't scaffold** — James is a builder, not a browser. Produce working code, not templates filled with TODOs.

---

## Repository Structure

```
james-code-hub/
├── skills/              # Portable Claude Code skills (categorised)
│   ├── research/        # Deep research, investigation
│   ├── creation/        # Skill creation, discovery
│   ├── design/          # UI/UX, frontend, web design, carousel
│   ├── video/           # Remotion, AI video generation
│   └── productivity/    # Brainstorming, ideation
│
├── projects/            # Personal projects (each in its own folder)
│
└── scripts/             # Standalone automation scripts
```

---

## Project Conventions

When creating a new project under `projects/`:

1. Create a dedicated folder: `projects/<project-name>/`
2. Add a `README.md` with: what it does, how to run it, any dependencies
3. Use standard structure for the stack:
   - **Next.js / React**: `src/`, `public/`, `package.json`, `tsconfig.json`
   - **Python**: `src/` or flat modules, `requirements.txt`, `main.py`
   - **Scripts**: single file is fine if it's self-contained
4. Include a `.env.example` if the project needs environment variables
5. Keep dependencies local to the project (each project has its own `package.json` or `requirements.txt`)

---

## Skills

Skills live in `skills/` organised by category. Each skill has a `SKILL.md` file that defines its trigger, behaviour, and output format.

To use a skill in another repo, symlink it into that repo's `.claude/skills/` directory.
