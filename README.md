# skills-n-rules

A personal library of Claude Code **skills**, **rules**, and **agents**,
written to be reused across any repository.

```
skills-n-rules/
├── src/
│   ├── skills/      # one folder per skill, each with SKILL.md (100-150 lines)
│   ├── rules/       # standards every skill/agent follows
│   └── agents/      # subagent definitions
├── CLAUDE.md        # instructions for Claude when working in this repo
├── README.md
└── .gitignore
```

## What's inside

**Agents** (`src/agents/`)
- `senior-software-engineer` — feasibility, architecture, risk, cost
- `senior-ui-ux-engineer` — flows, accessibility, non-generic visual design
- `product-engineer` — smallest shippable slice, sequencing, scope cuts
- `product-analyst` — problem evidence, success metrics, instrumentation

**Skills** (`src/skills/`)
- `agent-discuss` — runs the four agents as a debate panel and returns one
  product-first, shippable decision.
- `caveman` — explains things in simple caveman speech while staying
  technically exact. Turns on only with "go caveman" / "caveman mode" and
  off only with "stop caveman" / "talk normal".
- `handoff` — writes a redacted handoff doc to the OS temp dir so a fresh
  agent can continue the work (based on
  [mattpocock/skills handoff](https://www.skills.sh/mattpocock/skills/handoff)).
- `prototype` — throwaway code to answer one question: a logic/state demo in
  one HTML file, or 3-5 UI variants behind `?variant=` (based on
  [mattpocock/skills prototype](https://www.skills.sh/mattpocock/skills/prototype)).
- `design-prototype` — three designs for one screen: Faithful (to your
  design/Figma/Banani), Divergent (context-driven rethink), Wild (bold).
- `lighthouse-audit` — runs pinned Lighthouse (mobile + desktop) on an
  isolated production build, diagnoses every lost point (JS-gated LCP,
  mid-animation contrast, CLS), fixes at the source and re-runs to target.
- `payload-setup` — adds Payload CMS v3 inside a Next.js App Router app:
  route groups, collections with drafts, Postgres (local Supabase/Docker),
  production migrations, storage, Markdown seed and a data-access layer.

**Rules** (`src/rules/`)
- `skill-authoring.md` — 100-150 lines, generalized, structure
- `design-anti-slop.md` — avoid vibecoded design tells
  ([source](https://github.com/JCarterJohnson/vibecoded-design-tells))
- `git-guardrails.md` — Claude never commits, pushes, branches, or opens PRs,
  and never runs destructive git commands; includes a `settings.json` deny
  list to enforce it

## Install

Claude Code loads agents from `.claude/agents/` and skills from
`.claude/skills/`, either per project or globally under `~/.claude/`.

Global (all repos), from Git Bash:
```bash
mkdir -p ~/.claude/agents ~/.claude/skills
cp src/agents/*.md ~/.claude/agents/
cp -r src/skills/* ~/.claude/skills/
```

Per project: copy the same into `<repo>/.claude/agents/` and
`<repo>/.claude/skills/`. Copy `src/rules/` too if a skill references it,
or symlink the folders to keep a single source of truth.

## Usage

```
agent-discuss: should we add team workspaces before launch?
```

Claude spawns all four agents in parallel, has them argue and cross-examine,
then returns a decision with v1 scope, cut list, build plan, metrics, risks,
and dissent.

## Adding a skill

1. Decide the skill (the owner picks what goes in this repo).
2. Create `src/skills/<kebab-name>/SKILL.md` with `name` and `description`
   frontmatter.
3. Follow everything in `src/rules/`. Check length: `wc -l src/skills/*/SKILL.md`.
