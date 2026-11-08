---
name: lighthouse-audit
description: Run Lighthouse against a production build of the current web app, read the scores and failing audits, fix what is real, and re-run until the target is met. Use when the user says "lighthouse", "run lighthouse", "audit performance", "check core web vitals", "LCP is slow", "accessibility score", "get to 95+", or before shipping a site or page.
---

# Lighthouse Audit

Measure the real build, find the cause behind every lost point, fix it at the
source, and prove the fix with a second run. Scores from `next dev` / `vite`
dev servers are meaningless; never report them.

## Inputs

- Target score (default: 95+ in every category) and the pages that matter.
  No list given: audit home, one listing page, one detail page and the 404.
- Form factors: mobile (Lighthouse default, throttled) and desktop.

## Step 1 — Discover the app (read, don't assume)

- Framework and scripts: `package.json` (`build`, `start`, `preview`).
- Does the build need a database, env vars or migrations to start?
- Is a dev server already running on the usual port? Don't kill it; the user
  may be watching it. Build somewhere else and serve on a free port.
- Chrome available? macOS: `/Applications/Google Chrome.app/...`;
  otherwise `which google-chrome chromium`.

## Step 2 — Build and serve production, isolated

- Separate output dir so the dev server keeps working. Next.js: make
  `distDir` configurable (`NEXT_DIST_DIR`) and build into `.next-prod`
  (gitignore it). Vite/others: `--outDir dist-audit`.
- App needs a DB? Create a throwaway database, run migrations in production
  mode, and seed it in production mode. Seeding in dev mode can "push" the
  schema and later block `start` on an interactive migration prompt.
- Missing `start` script? Add the framework's standard one (`next start`).
- Start the server in the background with stdin closed (`< /dev/null`) so a
  prompt fails fast instead of hanging. Wait until it returns 200.
- Check every target URL returns the expected status before auditing.

## Step 3 — Run Lighthouse (pinned, scripted)

```bash
export CHROME_PATH="<chrome binary>"
for page in "home:/" "<name>:<path>"; do
  n=${page%%:*}; u=${page#*:}
  for mode in mobile desktop; do
    extra=""; [ $mode = desktop ] && extra="--preset=desktop"
    npx -y lighthouse@<pinned-version> "http://localhost:<port>$u" $extra \
      --quiet --chrome-flags="--headless=new" \
      --output=json --output-path=./lh/$n-$mode.json
  done
done
```

Pin the version (`npm view lighthouse version`). Keep reports in a scratch
or temp folder, never in the repo. Summarize each report with a short script:
scores per category, LCP, TBT, CLS, then every audit with `score < 1` and
`weight > 0`, with up to three offending node snippets. See `reference.md`.

## Step 4 — Diagnose before fixing

For each failing audit, find the element and the cause:

| Symptom | Usual cause | Fix |
|---|---|---|
| Mobile LCP slow, desktop fine | LCP element starts at `opacity: 0` and waits for JS (scroll reveal, word reveal) | Animate the LCP candidate with a CSS keyframe that runs before hydration, or don't animate it |
| Contrast fails on text that looks fine | Measured mid-animation (element starts semi-transparent off-screen) | Animate transform only, not opacity, on large content blocks |
| Contrast fails on decorative text | `aria-hidden` text is still checked | Render it via CSS `content: attr(data-*)`, or as an image |
| CLS | Images/video without dimensions, late fonts, injected banners | Set `width`/`height`, `font-display: swap` with size-adjusted fallbacks, reserve space |
| TBT high | Large client bundles, heavy libs on first load | Dynamic-import after idle or in-view, split per route |
| Best practices: console errors | Real errors, or a 404 resource | Fix real ones; a 404 page logging its own 404 is expected |

Use `lcp-breakdown-insight` (or `largest-contentful-paint-element` on older
versions) to find the LCP node; fix that element, not a guess.

## Step 5 — Fix, rebuild, re-run

- Fix at the source component, keep behavior identical for users, and keep
  reduced-motion support.
- Rebuild, restart the isolated server, and re-run only the affected pages
  first, then the full matrix once.
- Repeat until the target is met or the remaining misses are expected.

## Expected misses (report, don't "fix")

- 404 page: SEO "unsuccessful HTTP status" and "blocked from indexing" are
  correct behavior. Best practices may flag the 404 response in the console.
- Third-party embeds the user chose (maps, video players) may cost points;
  report the cost and offer a facade/lazy-load, don't remove them silently.

## Step 6 — Clean up

- Stop the audit server (only the one you started), drop the scratch DB,
  delete the audit build dir. Leave the user's dev server running.

## Output

```
| Page | Perf | A11y | Best | SEO | Mobile LCP |
|------|------|------|------|-----|------------|
| /    | 100  | 100  | 100  | 100 | 1.1s       |
```
Then: what was fixed (cause → fix, one line each), expected misses with the
reason, and anything left for the user to decide.

## Guardrails

- Never report dev-server scores. Never edit Lighthouse config to hide audits.
- Don't trade accessibility or content for score (no removing real features).
- Follow `src/rules/git-guardrails.md`: no commits; list changed files.
