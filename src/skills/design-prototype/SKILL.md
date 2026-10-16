---
name: design-prototype
description: Produce exactly three design prototypes for a screen, page, or component — (1) Faithful to the user's existing design or Figma/Banani source, (2) Divergent, a context-driven rethink, (3) Wild, a bold direction meant to be loved. Use when the user says "design prototype", "give me design options", "3 designs", "explore the design", or shares a Figma/Banani link and wants variations.
---

# Design Prototype

Three designs, one switcher, one decision. Each design has a different job:

| # | Name       | Job                                                             |
|---|------------|-----------------------------------------------------------------|
| 1 | Faithful   | Match the source design precisely. Prove it can be built well.  |
| 2 | Divergent  | Rethink from the product context. Better, still believable.     |
| 3 | Wild       | Take a real creative risk. Make the user love it.               |

All three must follow `src/rules/design-anti-slop.md`. "Wild" means bold and
intentional, never a pile of AI-default effects.

## Step 1 — Find the source design

Look in this order and say which one you used:
1. **Figma:** a Figma link or file. Use a Figma MCP/Dev Mode tool if
   available to read frames, tokens, spacing, and assets; otherwise ask for
   exported frames/screenshots.
2. **Banani:** a Banani link, export, or generated code. Use its exported
   HTML/CSS or screenshots as the source of truth.
3. **The user's own design:** screenshots, mockups, or the existing UI and
   design system in the repo (tokens, theme files, components).
4. **None found:** ask once for a source. If there truly is none, Faithful
   follows the repo's current design system and conventions.

## Step 2 — Gather context

Before designing, write a short brief (show it to the user):
- **Product & audience:** what it is, who uses it, on what devices.
- **The screen's job:** primary task, primary action, key data shown.
- **Brand signals:** existing colors, type, voice, logo, imagery.
- **Constraints:** stack, component library, accessibility, deadlines.
- **Intended feel** in one sentence per design (Faithful / Divergent / Wild).

Use real or realistic content and data, never lorem ipsum.

## Step 3 — Build the three designs

### 1. Faithful
- Reproduce the source: layout, spacing, type scale, colors, radii, icons,
  copy. Measure, don't eyeball. Extract tokens instead of hard-coding values.
- Use the project's real components and stack where possible.
- Fill gaps the source leaves open (hover, focus, empty, loading, error,
  responsive breakpoints) in the source's own style; list each gap filled.
- Flag anything in the source that breaks accessibility, but keep it
  faithful and note the suggested fix separately.

### 2. Divergent
- Keep the brand and the screen's job; change the approach where context
  says the source is weak: hierarchy, flow, density, layout, interaction.
- Every change must trace to a reason in the brief ("power users scan 50
  rows, so table over cards"). List the 3-5 biggest changes with reasons.
- Must be shippable in the current stack without new heavy dependencies.

### 3. Wild
- Make a bold, opinionated design direction someone would remember: a strong
  typographic idea, an unexpected layout, a distinctive color stance, or a
  signature interaction. Pick one or two big ideas and commit; don't stack
  ten effects.
- Still usable: the primary task stays obvious and accessible (contrast,
  focus, keyboard, reduced motion).
- Derive it from the product's personality, not from trends. Banned as the
  "wild" idea: purple/aurora gradients, gradient text, neon glow,
  glassmorphism, bento for its own sake, emoji icons.
- Explain the concept in two sentences: what it is and why it fits.

The three must be clearly different from each other. If Divergent and Wild
look like siblings, push Wild further.

## Step 4 — Present them

- **In an app repo:** render all three on the real route (or a `prototype`
  route if none exists) behind `?design=faithful|divergent|wild`, with a
  floating bottom-center switcher (prev/next, label, arrow keys, hidden in
  production) — same pattern as the `prototype` skill's UI branch.
- **No app / quick exploration:** one self-contained HTML file (or an
  artifact) with tabs for the three designs, responsive, light and dark
  where relevant.
- Stub data and actions; no real mutations or persistence.

## Step 5 — Report

For each design, give:
- One-line concept and intended feel.
- What changed vs. the source (none for Faithful, except filled gaps).
- Trade-offs: what it is great at, what it costs.

Then:
- How to view it (command, URL, or file path).
- Your recommendation, and which parts could be mixed ("Divergent's table
  with Wild's typography").
- Ask the user to pick or mix. Do not fold anything into production until
  they choose.

## After the user chooses

- Rebuild the chosen design properly in production code (real components,
  tokens, states, tests where the project has them). Never ship prototype
  code as-is.
- Write up the decision and why, for the user to put in an issue, PR, or
  their commit message.
- Remove unchosen designs and the switcher from the code. If the user wants
  the full set kept, give them the commands for a `prototype/<topic>` branch.
- Follow `src/rules/git-guardrails.md`: never create branches, commit, push,
  or open PRs yourself.

## Self-check before presenting

- Is Faithful actually faithful when placed side by side with the source?
- Can every Divergent change be justified by the brief?
- Would the user remember Wild tomorrow — and could they still use it?
- Would anyone call any of them "AI-generated" at a glance? If yes, revise.
