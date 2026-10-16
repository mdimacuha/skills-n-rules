# CLAUDE.md

This repo is a library of reusable Claude Code skills, rules, and agents.
It is source, not a project: content here gets installed into other repos or
into `~/.claude/`.

## Layout
- `src/skills/<name>/SKILL.md` — skills (one folder each)
- `src/rules/` — standards that skills and agents must follow
- `src/agents/` — subagent definitions (Markdown + frontmatter)

## Ground rules
- **The user decides what skills exist.** Do not create, rename, or delete
  skills unless asked. Propose ideas; don't add them unprompted.
- Every skill must follow `src/rules/skill-authoring.md`:
  - 100-150 lines per `SKILL.md` (verify with `wc -l`).
  - Generalized: works on any repository, no project-specific assumptions.
- Any design/UI skill or output must follow `src/rules/design-anti-slop.md`.
- Git: follow `src/rules/git-guardrails.md`. Never commit, push, create
  branches, or create PRs; never run destructive git commands. Give the
  user the commands instead.
- More rules will be added to `src/rules/`; read that folder before writing
  or editing any skill.

## Agents
| Name                       | File                                   |
|----------------------------|----------------------------------------|
| Senior Software Engineer   | `src/agents/senior-software-engineer.md` |
| Senior UI/UX Engineer      | `src/agents/senior-ui-ux-engineer.md`  |
| Product Engineer           | `src/agents/product-engineer.md`       |
| Product Analyst            | `src/agents/product-analyst.md`        |

## agent-discuss
When the user says **"agent-discuss"** (or asks for a panel/debate), follow
`src/skills/agent-discuss/SKILL.md`: spin up all four agents in parallel,
run opening positions -> cross-examination -> conflict resolution, then
synthesize one product-first, shippable decision.
