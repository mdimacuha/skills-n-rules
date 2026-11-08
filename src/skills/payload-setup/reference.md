# payload-setup — reference

Templates for Payload 3 inside Next.js App Router. Check them against the
installed version's exports (`node_modules/@payloadcms/next/package.json`
`exports`) before writing.

## app/(payload)/layout.tsx

```tsx
import config from "@payload-config";
import "@payloadcms/next/css";
import type { ServerFunctionClient } from "payload";
import { handleServerFunctions, RootLayout } from "@payloadcms/next/layouts";
import type React from "react";
import { importMap } from "./admin/importMap.js";

const serverFunction: ServerFunctionClient = async function (args) {
  "use server";
  return handleServerFunctions({ ...args, config, importMap });
};

export default function Layout({ children }: { children: React.ReactNode }) {
  return <RootLayout config={config} importMap={importMap} serverFunction={serverFunction}>{children}</RootLayout>;
}
```

## app/(payload)/admin/[[...segments]]/page.tsx (not-found.tsx: same with `NotFoundPage`)

```tsx
import type { Metadata } from "next";
import config from "@payload-config";
import { generatePageMetadata, RootPage } from "@payloadcms/next/views";
import { importMap } from "../importMap.js";

type Args = { params: Promise<{ segments: string[] }>; searchParams: Promise<{ [k: string]: string | string[] }> };
export const generateMetadata = ({ params, searchParams }: Args): Promise<Metadata> =>
  generatePageMetadata({ config, params, searchParams });
export default ({ params, searchParams }: Args) => RootPage({ config, params, searchParams, importMap });
```

## API routes

```ts
// app/(payload)/api/[...slug]/route.ts
import config from "@payload-config";
import "@payloadcms/next/css";
import { REST_DELETE, REST_GET, REST_OPTIONS, REST_PATCH, REST_POST, REST_PUT } from "@payloadcms/next/routes";
export const GET = REST_GET(config); export const POST = REST_POST(config);
export const DELETE = REST_DELETE(config); export const PATCH = REST_PATCH(config);
export const PUT = REST_PUT(config); export const OPTIONS = REST_OPTIONS(config);

// app/(payload)/api/graphql/route.ts
import { GRAPHQL_POST, REST_OPTIONS } from "@payloadcms/next/routes";
export const POST = GRAPHQL_POST(config); export const OPTIONS = REST_OPTIONS(config);

// app/(payload)/api/graphql-playground/route.ts
import { GRAPHQL_PLAYGROUND_GET } from "@payloadcms/next/routes";
export const GET = GRAPHQL_PLAYGROUND_GET(config);
```
`app/(payload)/admin/importMap.js` starts as `export const importMap = {};`,
then `payload generate:importmap` fills it.

## payload.config.ts (Postgres + optional Vercel Blob)

```ts
export default buildConfig({
  serverURL: process.env.NEXT_PUBLIC_SERVER_URL || "",
  secret: process.env.PAYLOAD_SECRET || "",
  admin: { user: Users.slug, importMap: { baseDir: dirname } },
  collections: [<Content>, Media, Users],
  editor: lexicalEditor(),
  db: postgresAdapter({
    pool: { connectionString: process.env.DATABASE_URL || "" },
    schemaName: "payload",
    prodMigrations: migrations,
  }),
  sharp,
  typescript: { outputFile: path.resolve(dirname, "payload-types.ts") },
  plugins: [vercelBlobStorage({ enabled: Boolean(process.env.BLOB_READ_WRITE_TOKEN),
    collections: { media: true }, token: process.env.BLOB_READ_WRITE_TOKEN || "" })],
});
```
`next.config.ts`: `export default withPayload(nextConfig, { devBundleServerPackages: false })`
and allow the storage host in `images.remotePatterns`.

## Scripts (CLI with --disable-transpile)

```json
"payload": "payload --disable-transpile",
"generate": "payload generate:importmap --disable-transpile && payload generate:types --disable-transpile",
"seed": "payload run scripts/seed.ts --disable-transpile"
```
A `MODULE_TYPELESS_PACKAGE_JSON` warning is harmless; don't add
`"type": "module"` if CommonJS configs (postcss, tailwind) exist.

## Fix a generated migration

```ts
import { sql } from '@payloadcms/db-postgres'
import type { MigrateDownArgs, MigrateUpArgs } from '@payloadcms/db-postgres'
// first statement inside up():  CREATE SCHEMA IF NOT EXISTS "payload";
```
and in `migrations/index.ts` import `./<name>.ts` (with extension).

## Seed from Markdown

```ts
import { convertMarkdownToLexical, editorConfigFactory } from "@payloadcms/richtext-lexical";
const payload = await getPayload({ config });
const editorConfig = await editorConfigFactory.default({ config: payload.config });
const body = convertMarkdownToLexical({ editorConfig, markdown });
// find by slug (draft: true) → update or create; pass draft: true for drafts
```
