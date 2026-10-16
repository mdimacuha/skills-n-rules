---
name: prototype
description: Build throwaway code that answers ONE design question fast — either a logic/state-model demo (single HTML file) or several radically different UI variants on one route. Use when the user says "prototype", "spike", "try a few options", "what should this look like", or "does this logic/flow feel right".
---

# Prototype

A prototype is disposable code that answers one question. The question picks
the shape. Learn fast, capture the verdict, then throw the code away.

Based on mattpocock/skills `prototype`.

## Step 1 — Name the question, pick the branch

Get the question from the user's prompt, the surrounding code, or ask.

| Question                                    | Branch | Output                          |
|---------------------------------------------|--------|---------------------------------|
| "Does this logic / state model feel right?" | Logic  | One self-contained HTML file    |
| "What should this look like?"               | UI     | 3-5 variants on one route       |

Wrong branch wastes the prototype. If ambiguous and the user is unavailable,
match the code: backend module -> Logic, page/component -> UI. State the
assumption at the top of the prototype.

For pure visual design exploration (faithful / divergent / wild), use the
`design-prototype` skill instead.

## Rules for both branches

1. **Throwaway and labelled.** Put it next to the module/page it explores.
   Include "prototype" in the file or route name. Follow the project's
   existing conventions; no new top-level structure.
2. **Trivial to run.** One command via the project's task runner, or a
   double-clickable HTML file. Write the command down.
3. **No persistence by default.** State in memory. If the question needs a
   database, use a scratch DB/file clearly named `PROTOTYPE-wipe-me`.
4. **Skip polish.** No tests, no error handling beyond keeping it runnable,
   no abstractions, no real mutations (stub them).
5. **Surface the state.** Show full relevant state after every action
   (Logic) or on every variant switch (UI).

## Logic branch

1. **State the question** in one visible paragraph at the top of the page:
   the state model and what it should prove.
2. **Isolate the logic** in a pure `<script>` module (reducer, state machine,
   pure functions, or small class). No DOM access. The page calls the logic,
   never the reverse, so the module can be lifted into real code later.
3. **Build one HTML file**: inline HTML/CSS/JS, no framework, bundler, or
   server. Use domain language a non-developer understands. Layout:
   - Title + one-line question.
   - Current-state panel with labelled fields, re-rendered after every
     click, highlighting what just changed.
   - Free-play buttons, one per action, always available.
   - Guided walkthrough tabs, each resetting to a known state, covering:
     happy path, a tricky edge case, and an attempted illegal action.
   - Plain styling: clean type, generous spacing, one accent, no animation.
4. **Hand it over.** The best feedback is "that shouldn't be possible" —
   add actions or scenarios as needed.

## UI branch

**Host:** prefer rendering variants on the existing page via `?variant=`,
keeping its data fetching, params, and auth; only the rendered subtree
changes. Create a new `prototype` route only if no page can host it — empty
routes hide real design problems.

1. **Plan:** default 3 variants, max 5. Write a one-line plan (question,
   variant names, param, route) at the top of the prototype.
2. **Draft radically different variants** as separate components
   (`VariantA`, `VariantB`, ...). They must differ in layout, information
   hierarchy, and primary interaction — not just color or copy. If two look
   alike, redo one and forbid the shared structure explicitly.
3. **Wire a switcher** that reads `variant` from search params (default A)
   and renders the matching component. Data fetching stays above it.
4. **Floating switcher bar** (one shared component), bottom-center, fixed:
   - `‹` previous · label `B (Sidebar layout)` · `›` next, wrapping around.
   - Updates the URL via the framework router (shareable, survives reload).
   - Left/right arrow keys cycle, except when an input, textarea, or
     contenteditable has focus.
   - Visually distinct from the design under review (high-contrast pill).
   - Hidden in production builds.
5. **Hand it over** with the URL and variant keys. Expect mix-and-match
   feedback ("header from B, sidebar from C").

Anti-patterns: color-only variants; shared layout code that prevents
structural differences (a shared header is fine); wiring real mutations.

## Step 2 — Capture the verdict and clean up

When the question is answered:
1. **Record the verdict** — the question, the answer, and why — and give it
   to the user to put in the issue, PR, or their commit message.
2. **Preserve the prototype:** suggest the user keep it on a throwaway
   branch (e.g. `prototype/<topic>`) and give them the commands. It is
   reference, not trash.
3. **Fold in only the decision.** Rewrite the winning logic/UI properly in
   production code with tests and error handling. Never ship prototype code
   as-is.
4. **Keep main clean:** remove losing variants, the switcher, and throwaway
   routes from the main line.

Follow `src/rules/git-guardrails.md`: Claude never creates branches,
commits, pushes, or opens PRs — it hands the user the exact commands.

## Report to the user

- The question being answered and the branch chosen.
- How to run it (one command or file path) and the URL/variant keys.
- What to look for, and what feedback would be most useful.
