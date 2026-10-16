---
name: handoff
description: Write a handoff document that captures the current session so a fresh agent (new conversation, subagent, or teammate's Claude) can continue the work without re-discovering context. Use when the user says "handoff", "hand this off", "write a handoff", "context is getting full", "continue in a new session", or before ending a long task mid-way.
---

# Handoff

Compress this session into one document a fresh agent can read cold and keep
working from. The reader has zero memory of this conversation. Write for them.

Inspired by mattpocock/skills `handoff`.

## Inputs

- Anything the user passes after the trigger (e.g. "handoff: finish the
  migration tests") is the **focus of the next session**. Tailor the whole
  document to that focus; drop context that does not serve it.
- No argument: focus is "continue the current task to completion".

## Step 1 — Gather facts (do not guess)

Before writing, collect ground truth rather than relying on memory:
- Repo state: current branch, `git status`, uncommitted changes, recent
  commits made this session (`git log --oneline -n 10`).
- Files created or modified this session, with paths.
- Commands that matter: how to build, test, run; last test result.
- Existing artifacts: specs, plans, ADRs, issues, PRs, tickets, docs.
- Open processes or state outside the repo (running servers, migrations
  applied, feature flags toggled, external services touched).

If a fact cannot be verified, mark it `(unverified)`.

## Step 2 — Write the document

Use this template. Omit sections that are empty; do not pad.

```markdown
# Handoff: <short title>
Date: <YYYY-MM-DD> · Repo: <name or path> · Branch: <branch>

## Next session focus
<1-3 sentences: what the next agent should accomplish.>

## Goal & context
<Why this work exists, who it is for, definition of done.>

## Current state
- Done: <completed items, with commit hashes or file paths>
- In progress: <partially done item and exactly where it stopped>
- Not started: <remaining items>

## Key decisions (and why)
- <decision> — <reason>; rejected: <alternative> because <reason>

## Gotchas & dead ends
- <what was tried and failed, so it is not retried>
- <surprising behavior, flaky test, environment quirk>

## Next steps
1. <concrete, ordered action — file, function, command>
2. ...

## How to verify
- <commands to build/test/run and expected result>

## References
- <path or URL> — <one line on what it contains>

## Suggested skills
- `<skill-name>` — <when the next agent should invoke it>

## Open questions for the user
- <only things that genuinely need a human decision>
```

## Writing rules

- **Reference, don't repeat.** Point to specs, plans, diffs, issues, and
  commits by path, hash, or URL. Do not paste their contents. Quote only the
  few lines that are essential and hard to find.
- **Be specific.** "Fix the bug" is useless. "`parseDate` in
  `src/utils/date.ts` returns UTC; callers in `src/report/` expect local
  time" is a handoff.
- **Capture the why.** Decisions without reasons get re-litigated.
- **Record dead ends.** The most expensive context to lose is what already
  failed.
- **Keep it short.** Aim for one screen to two screens. Prefer bullets.
- **Suggested skills:** list only skills that actually exist in this
  environment and fit the next steps. Skip the section if none apply.

## Redaction (non-negotiable)

Never include secrets or sensitive data, even if they appeared in the session:
- API keys, tokens, passwords, connection strings, private keys, cookies.
- Personally identifiable information (customer names, emails, phone
  numbers, addresses) and customer data samples.
Replace with placeholders like `<API_KEY from .env>` and say where the real
value lives.

## Step 3 — Save it

Save outside the workspace so it never gets committed:
- macOS/Linux: `$TMPDIR` if set, otherwise `/tmp`.
- Windows: `%TEMP%` (PowerShell: `$env:TEMP`).
- If the harness provides a scratchpad directory, that is fine too.

Filename: `handoff-<repo>-<short-topic>-<YYYYMMDD-HHMM>.md`.

Only save inside the repo if the user explicitly asks (e.g. a `docs/` path
they name).

## Step 4 — Report back

Tell the user, briefly:
- The full absolute path of the handoff file.
- A one-line summary of the next session focus.
- A ready-to-paste starter prompt, e.g.:
  `Read <absolute path> and continue from "Next steps". Verify state first.`

## Picking up a handoff

When a session starts from a handoff file:
1. Read it fully, then verify "Current state" against the repo (branch,
   status, tests). Trust the repo over the document if they disagree.
2. Mention any mismatch to the user before acting.
3. Continue from "Next steps"; invoke any "Suggested skills" when relevant.
