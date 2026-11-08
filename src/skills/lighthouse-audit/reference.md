# lighthouse-audit — reference

## Summarize a JSON report

```bash
python3 - ./lh/<page>-<mode>.json <<'EOF'
import json, sys
d = json.load(open(sys.argv[1])); c = d["categories"]; a = d["audits"]
print(" ".join(f"{k}={round(v['score']*100)}" for k, v in c.items()),
      "LCP=", a["largest-contentful-paint"]["displayValue"],
      "TBT=", a["total-blocking-time"]["displayValue"],
      "CLS=", a["cumulative-layout-shift"]["displayValue"])
for cat in c:
    for ref in c[cat]["auditRefs"]:
        au = a[ref["id"]]
        if au.get("score") is not None and au["score"] < 1 and ref["weight"] > 0:
            items = (au.get("details") or {}).get("items", [])[:3]
            ex = [((i.get("node") or {}).get("snippet") or str(i))[:140] for i in items]
            print(cat, ref["id"], "-", au["title"][:70], ex)
EOF
```

## Find the LCP element (Lighthouse 12+)

```bash
python3 -c "
import json; a=json.load(open('./lh/<page>-mobile.json'))['audits']
print(json.dumps(a['lcp-breakdown-insight']['details'])[:1500])"
```
Look for the `node` entry: `selector`, `snippet`, `nodeLabel`. The subparts
(TTFB, load delay, render delay) say whether the delay is server, resource,
or render (usually JS-gated animation).

## CSS reveal that runs before hydration

```css
@keyframes rise-in { from { opacity: 0; transform: translateY(.25em) } to { opacity: 1; transform: none } }
.rise-in { animation: rise-in .9s cubic-bezier(.16,1,.3,1) both; }
@media (prefers-reduced-motion: reduce) { .rise-in { animation: none } }
```
Stagger list items with inline `animation-delay`.

## Decorative text that contrast checks should skip

```html
<div aria-hidden="true" class="deco-word" data-word="brand name"></div>
<style>.deco-word::before { content: attr(data-word); }</style>
```

## Next.js: production build beside `next dev`

```ts
// next.config.ts
...(process.env.NEXT_DIST_DIR ? { distDir: process.env.NEXT_DIST_DIR } : {}),
```
```bash
NEXT_DIST_DIR=.next-prod pnpm build
NEXT_DIST_DIR=.next-prod pnpm start -p 3001 < /dev/null &
```
Next may add `.next-prod/types/**` to `tsconfig.json` `include`; harmless.

## Scratch Postgres for apps with migrations

```bash
docker exec <db-container> psql -U postgres -c "drop database if exists lhtest;" -c "create database lhtest;"
export DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:<port>/lhtest
NODE_ENV=production <run migrations>
NODE_ENV=production <run seed>
# ... build, start, audit ...
docker exec <db-container> psql -U postgres -c "drop database lhtest;"
```
