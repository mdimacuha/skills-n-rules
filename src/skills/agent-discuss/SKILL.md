---
name: agent-discuss
description: Run a structured multi-agent debate between the Senior Software Engineer, Senior UI/UX Engineer, Product Engineer, and Product Analyst to reach a product-first, shippable decision. Use when the user says "agent-discuss", asks for a panel/debate/roundtable, or wants multiple expert perspectives before building something.
---

# Agent Discuss

Turn one question into a decision the team can ship. Four specialist agents
argue independently, challenge each other, and the orchestrator (you) closes
with one recommendation, not a menu of options.

## Panel

| Agent                    | `subagent_type`             | Owns                                    |
|--------------------------|-----------------------------|-----------------------------------------|
| Senior Software Engineer | `senior-software-engineer`  | Feasibility, architecture, risk, cost   |
| Senior UI/UX Engineer    | `senior-ui-ux-engineer`     | User flow, interaction, visual quality  |
| Product Engineer         | `product-engineer`          | Smallest shippable slice, sequencing    |
| Product Analyst          | `product-analyst`           | Problem evidence, metrics, success bar  |

If a panel agent type is not installed, spawn `general-purpose` and paste the
matching file from `src/agents/` as the first part of its prompt.

## Step 0 — Frame the question (orchestrator only)

Before spawning anyone, write a short brief. Ground it in the repo if one is
open: skim the README, the relevant code paths, and any existing UI.

```
TOPIC:        <one sentence: what are we deciding?>
CONTEXT:      <product, users, current state, relevant files/paths>
CONSTRAINTS:  <deadline, stack, team size, budget, non-negotiables>
OUT OF SCOPE: <what we are explicitly not deciding>
```

If the topic is too vague to frame (no user, no problem, no goal), ask the
user one clarifying question instead of running the debate on guesses.

## Step 1 — Opening positions (parallel)

Spawn all four agents in a single message so they run concurrently. Each gets
the same brief plus this instruction:

```
You are on a 4-person product panel. Give your OPENING POSITION on the brief.
Do not try to be balanced; argue from your role. Return, in under 300 words:
1. Recommendation: what we should build/do (be concrete).
2. Why: the 2-3 strongest reasons from your discipline.
3. Must-haves: what v1 cannot ship without.
4. Cuts: what you would explicitly NOT build in v1.
5. Biggest risk you see, and how you'd de-risk it.
6. Confidence: low/medium/high, and what evidence would change your mind.
```

Do not show agents each other's work in this round. Independent first takes
prevent anchoring.

## Step 2 — Cross-examination (parallel)

Continue each agent with `SendMessage` (keeps its context) or, if that is not
available, start a new agent with its opening position included. Give every
agent all four opening positions and ask:

```
Here are the other panelists' positions. In under 250 words:
1. Where do you AGREE? (name the panelist)
2. Where do you DISAGREE, and what specifically is wrong or missing?
   Attack the argument, not the role. Cite evidence or a concrete scenario.
3. What, if anything, changes in your recommendation now?
4. Your one non-negotiable for v1, and one thing you are willing to concede.
```

## Step 3 — Resolve conflicts (only if needed)

List the open disagreements. For each one that changes what ships:

- If it is a factual question (does X exist in the codebase, what does the
  data say), resolve it yourself by reading code or data. Facts beat opinions.
- If it is a judgment call, run one short targeted round with only the two or
  three disagreeing agents: "Propose a compromise that keeps your
  non-negotiable and respects theirs. Under 150 words."
- Cap the debate at this round. Remaining disagreement goes into Dissent.

## Step 4 — Synthesize the decision (orchestrator)

Weigh arguments by evidence and by impact on users, not by vote count. Apply
these tie-breakers in order:

1. **Product-first:** what solves the user's real problem best?
2. **Ship-worthy:** what can go out soonest without embarrassing us
   (broken flows, data loss, security holes, sloppy UI)?
3. **Reversible over perfect:** prefer choices that are cheap to undo.
4. **Measurable:** prefer the option where we will know if it worked.

## Output format

Deliver this to the user. Keep it under ~60 lines; no transcript dumps.

```
## Decision
<2-3 sentences: what we will build and why it wins.>

## v1 scope (ship this)
- <must-have, with owner discipline in brackets>

## Explicitly cut from v1
- <item> — <why, and when to revisit>

## Build plan
1. <ordered step, small enough to ship or test on its own>

## Success metrics
- <metric> — <target> — <how/when we measure>

## Risks & mitigations
- <risk> → <mitigation>

## Dissent
- <panelist>: <unresolved objection, in one line>

## Open questions for you
- <only decisions that genuinely need the user>
```

## Rules for the orchestrator

- Stay neutral during Steps 1-3; your opinion appears only in Step 4.
- Do not let the debate produce a "do everything" plan. If v1 scope has more
  than ~7 must-haves, cut until it does not.
- Quote or paraphrase panelists precisely; never invent a position they
  did not take.
- If all four agree immediately, say so, skip Step 3, and flag it: easy
  consensus can mean the brief was too narrow.
- Design outputs must respect `src/rules/design-anti-slop.md`.
- Do not start implementing. End with the decision and wait for the user,
  unless they asked you to proceed to build.

## Lightweight mode

If the user says "quick" or the topic is small (a naming choice, one
component), run Step 1 only, then synthesize. Note that it was a quick
panel without cross-examination.
