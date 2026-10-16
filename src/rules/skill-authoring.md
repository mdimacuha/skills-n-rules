# Skill Authoring Rules

Every skill in `src/skills/` must follow these rules. The user decides which
skills exist; Claude writes them to this standard.

## 1. Length: 100-150 lines
- `SKILL.md` must be between 100 and 150 lines, frontmatter included.
- Check with `wc -l src/skills/<name>/SKILL.md` before finishing.
- Under 100: the skill is probably too vague to change behavior. Add concrete
  steps, examples, or checklists.
- Over 150: cut. Move long reference material into a sibling file
  (e.g. `src/skills/<name>/reference.md`) and link to it from `SKILL.md`.

## 2. Generalized across repositories
- No hard-coded project names, paths, URLs, stacks, or team conventions.
- Tell Claude to discover context: read the README, package manifests,
  existing patterns, and config before acting.
- When stack-specific advice is needed, branch on what is detected
  ("if the repo uses X, do A; otherwise B") instead of assuming.
- Examples should use neutral placeholders (`<component>`, `<api-route>`).

## 3. Design skills: no AI slop
- Any skill that produces UI, visuals, or copy must follow
  `src/rules/design-anti-slop.md`.

## 4. Structure
- Location: `src/skills/<kebab-case-name>/SKILL.md`.
- Frontmatter: `name` (matches folder) and `description` (what it does AND
  when to trigger it; include phrases the user is likely to say).
- Body: purpose, step-by-step process, output format, rules/guardrails.
- Write in imperative voice. Prefer checklists and templates over prose.

## 5. More rules
- Reserved for rules the user adds later.
