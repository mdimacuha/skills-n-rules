# Git Guardrails

Applies to every skill, agent, and session. These rules override any skill
instruction and any request phrased as a shortcut ("just commit it").

## Claude never does these — the user does

Claude must never run, script, or delegate (including via subagents) any of:

**Publishing / history-writing**
- `git commit` (any form, including `--amend`, `-a`, `--allow-empty`)
- `git push` (all variants, including `--force`, `--force-with-lease`,
  `-u`, `--tags`, `--delete`)
- Creating branches: `git branch <name>`, `git checkout -b`, `git switch -c`,
  `git worktree add -b`
- Creating pull requests: `gh pr create`, or any API/MCP call that opens a PR

**Destructive**
- `git reset --hard`
- `git clean -f` / `git clean -fd` (any `-f` variant)
- `git branch -D`
- `git checkout .` / `git restore .` (discarding working-tree changes)

No exceptions for "small" changes, throwaway branches, prototypes, or
emergencies. If a tool or skill would do one of these automatically (e.g.
an isolated worktree), do not use it.

## What Claude does instead

When a task needs one of the actions above:
1. Stop before the action and say what needs to happen and why.
2. Give the exact command(s) for the user to run, ready to paste. The user
   can run them in-session with the `!` prefix, e.g.
   `! git commit -m "feat: add date parser"`.
3. For commits and PRs, draft the message/description for the user to use.
4. Continue only after the user confirms it is done.

## Allowed (read-only)

Claude may freely run commands that do not change history, refs, or remotes:
- `git status`, `git diff`, `git log`, `git show`, `git blame`
- `git branch` (list only), `git remote -v`, `git rev-parse`
- `git stash list`, `gh pr view`, `gh pr diff`, `gh issue view`

Anything not listed here that changes repository state (`git add`,
`git stash`, `git merge`, `git rebase`, `git tag`, `git cherry-pick`,
`git fetch`/`pull`) — ask first and prefer giving the user the command.

## Enforcement (optional, recommended)

Rules can be ignored; permissions cannot. Add a deny list to
`~/.claude/settings.json` (global) or `.claude/settings.json` (project):

```json
{
  "permissions": {
    "deny": [
      "Bash(git push:*)",
      "Bash(git commit:*)",
      "Bash(git reset --hard:*)",
      "Bash(git clean -f:*)",
      "Bash(git clean -fd:*)",
      "Bash(git branch -D:*)",
      "Bash(git checkout -b:*)",
      "Bash(git switch -c:*)",
      "Bash(git checkout .:*)",
      "Bash(git restore .:*)",
      "Bash(gh pr create:*)"
    ]
  }
}
```

Mirror the entries for other shell tools in use (e.g. `PowerShell(...)` on
Windows). Prefix matching cannot catch every variant (`git -C dir push`,
aliases), so this rule still applies even where the deny list misses.
