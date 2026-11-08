---
name: payload-setup
description: Add Payload CMS (v3) to an existing Next.js App Router project, running inside the same app under /admin, with Postgres (local Supabase or plain Docker), media storage, migrations that work in production, and a typed data-access layer. Use when the user says "set up payload", "add payloadcms", "add a CMS", "move the blog to payload", "payload with supabase", or wants editable content in a Next.js site.
---

# Payload Setup

Install Payload into the existing Next.js app without breaking the site, and
leave it deployable: env documented, migrations committed, local DB in
Docker, one module that pages read content through.

## Step 0 — Check fit (stop if blocked)

- Next.js App Router? Read `package.json`, `next.config.*`, `app/`.
- Peer compatibility, before installing anything:
  `npm view @payloadcms/next@latest peerDependencies` → is the installed
  `next` version inside the range? If not, tell the user the options.
- Node version (`node -v`). Note it; see "CLI on new Node" below.

## Step 1 — Ask the decisions only the user can make

Ask in one batch (recommend a default for each):
1. Database: Postgres via Supabase/Neon (serverless-friendly), MongoDB, or
   SQLite (local only; not on read-only serverless filesystems).
2. Media storage: Vercel Blob, S3/R2/Supabase Storage, or local disk (dev only).
3. Content source: Payload only (seed once from existing Markdown) or both.
4. Approval to restructure: move site routes into `app/(site)`, add
   `app/(payload)`, wrap `next.config` with `withPayload`, add env vars.
   This touches deploy config; never do it without a yes.

## Step 2 — Install (pinned)

`payload`, `@payloadcms/next`, `@payloadcms/richtext-lexical`, the DB adapter,
the storage adapter, `graphql` (peer range), `sharp`. Use exact versions, all
`@payloadcms/*` on the same version. If the package manager blocks build
scripts (pnpm), verify `sharp` and `esbuild` still load before approving.

## Step 3 — Restructure the app

- Move the root `layout.tsx`, `page.tsx`, `globals.css` and site routes into
  `app/(site)/`. Payload needs its own root layout, so there is no
  `app/layout.tsx` afterwards. Metadata files (`icon.*`, `manifest.ts`) can
  stay in `app/`.
- Create `app/(payload)/` from the templates in `reference.md`: layout, admin
  page + not-found, REST and GraphQL routes, `admin/importMap.js`.
- 404 with two root layouts: add `app/(site)/[...missing]/page.tsx` that calls
  `notFound()` and an `app/(site)/not-found.tsx`. Static routes (`/admin`,
  `/api`) still win. Avoid experimental `global-not-found` unless asked.
- `payload.config.ts` at the repo root; `tsconfig` path
  `"@payload-config": ["./payload.config.ts"]`; `withPayload(nextConfig)`.
- Restart the dev server after `next.config`/env changes.

## Step 4 — Collections

- `users` (auth), `media` (upload, required `alt`, `read: () => true`,
  webp sizes), and the content collection (e.g. `posts`).
- Content collection: `slug` (unique, auto from title in `beforeValidate`),
  short `caption`/excerpt, `date`, `author`, `tags` (`hasMany` text),
  `cover` (upload), `body` (richText), computed `readingMinutes`
  (`beforeChange` hook counting words in the Lexical JSON).
- Drafts: use `versions: { drafts: true }`, not a boolean flag. Access:
  anonymous reads only `_status: published`.
- Select options derived from app data become DB enums: keep them in a
  dedicated, stable list so editing site copy never forces a migration.

## Step 5 — Database

- Local Supabase: `npx -y supabase@<pinned> init` then `start` (whole stack in
  Docker; Studio on :54323, Postgres on :54322). Offer to disable unused
  services in `supabase/config.toml`. Plain Postgres: a `docker-compose.yml`.
- Use `schemaName: "payload"` on shared databases (keeps `public` clean).
- Production: pooled connection string (Supabase transaction pooler :6543).
- Migrations: dev uses schema push; production needs files.
  `payload migrate:create initial`, then in the generated file: add
  `CREATE SCHEMA IF NOT EXISTS "<schema>";` first, and wire
  `prodMigrations: migrations` in the adapter so they run on start.
- Test migrations on a scratch database in production mode, never on the dev
  DB (dev push + migrate triggers an interactive data-loss prompt).

## Step 6 — CLI on new Node (tsx/undici crash)

If `payload generate:importmap` crashes with `Illegal constructor` in undici,
run the CLI with `--disable-transpile` (Node's own type stripping):
`.ts` extensions on relative imports in the config graph, `import type` for
type-only imports (incl. generated migrations), and
`"allowImportingTsExtensions": true`. Add package scripts: `payload`,
`generate` (importmap + types), `seed`. Details in `reference.md`.

## Step 7 — Data access and seed

- One module (e.g. `lib/<content>.ts`) using `getPayload({ config })` +
  React `cache`, returning plain view models. Pages never call Payload
  directly; this is the seam for swapping sources later.
- Render rich text with `RichText` from `@payloadcms/richtext-lexical/react`;
  style it under a wrapper class (it adds its own wrapper element).
- Seed from Markdown: `gray-matter` + `convertMarkdownToLexical`, upsert by
  slug, keep author-written posts as drafts until the user publishes.

## Step 8 — Verify and hand over

- `tsc --noEmit`; `/`, `/admin`, `/api/<collection>`, content pages and an
  unknown URL (404) respond correctly; types and import map generated.
- `.env.example` (DATABASE_URL, PAYLOAD_SECRET, NEXT_PUBLIC_SERVER_URL,
  storage token) with comments; real secrets only in `.env.local`.
- Tell the user: create the first admin at `/admin`, which env vars to set in
  hosting, and how to run local DB + dev. Follow `src/rules/git-guardrails.md`.
