# AGENTS.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project

**Confessions of an English API Eater** (`coaeae`) — Derry Birkett's personal portfolio + blog. Based on the Vercel `portfolio-blog-starter` template. Deployed to Vercel at https://coaeae.vercel.app.

## Commands

The package manager is `pnpm` (per the README) but there is no lockfile pinning this — `npm` / `node_modules` is also present locally. Stick with `pnpm` for parity with Vercel.

- `pnpm dev` — run Next.js dev server on **port 4321** (not the default 3000)
- `pnpm build` — production build
- `pnpm start` — serve the production build

There are no lint, typecheck, or test scripts defined in `package.json`. To typecheck manually: `pnpm exec tsc --noEmit`.

## Architecture

Next.js 16 **App Router** (React 19) project with a single `app/` tree — no `src/`, no `pages/`.

### Content pipeline

Blog posts are MDX files in `app/blog/posts/*.mdx`, named `YYYY-MM-DD-slug.mdx`. They are read **synchronously from the filesystem at build/request time** by `app/blog/utils.ts`:

- `getBlogPosts()` reads the posts directory via `fs.readdirSync` and returns `{ metadata, slug, content }[]`.
- Frontmatter (`title`, `publishedAt`, `summary`, `image?`) is parsed by a hand-rolled regex in `parseFrontmatter` — not a library. Keep frontmatter shape consistent or extend the `Metadata` type together with the parser.
- The slug is derived from the filename (without extension), so the full `YYYY-MM-DD-...` prefix is part of the URL.

MDX is rendered by `next-mdx-remote/rsc` (React Server Component variant) via `app/components/mdx.tsx`, which maps HTML elements to custom components:
- Headings get auto-generated slug `id`s and anchor links.
- `code` is syntax-highlighted by `sugar-high` via `dangerouslySetInnerHTML`.
- `a` tags are routed through `CustomLink` — internal (`/`) uses `next/link`, hash links stay inline, external opens in a new tab.

### Routes

- `app/page.tsx` — home page
- `app/blog/page.tsx` — blog index
- `app/blog/[slug]/page.tsx` — post page; uses `generateStaticParams` + `generateMetadata` for SSG + per-post OG/Twitter metadata and JSON-LD `BlogPosting` schema
- `app/og/route.tsx` — dynamic Open Graph image endpoint
- `app/rss/route.ts` — RSS feed
- `app/sitemap.ts` — exports `baseUrl` (hardcoded to `https://coaeae.vercel.app`) and the sitemap; **this `baseUrl` is the single source of truth** imported by `layout.tsx` and the `[slug]` page — update it here if the domain changes
- `app/robots.ts` — robots.txt

### Styling

Tailwind **v4 alpha** (`4.0.0-alpha.13`) via `@tailwindcss/postcss`. Global styles and Tailwind directives live in `app/global.css`. Fonts are Geist Sans + Geist Mono from the `geist` package, wired as CSS variables in `app/layout.tsx`. Dark mode is class-based and toggled via `dark:` variants on `<html>`.

### TypeScript

`strict: false` but `strictNullChecks: true`. `baseUrl: "."` means imports like `import { ... } from 'app/...'` resolve from the repo root (see `app/blog/[slug]/page.tsx`). Prefer this `app/...` style over deep relative paths.

### Analytics

`@vercel/analytics` and `@vercel/speed-insights` are mounted in the root layout — no configuration needed, they activate on Vercel.

## Conventions when editing

- When adding a new post: drop an `.mdx` file into `app/blog/posts/` with the `YYYY-MM-DD-slug.mdx` pattern and the four frontmatter fields. The sitemap, RSS, OG metadata, and static params will pick it up automatically on next build.
- Prefer extending the existing MDX component map in `app/components/mdx.tsx` over creating parallel rendering paths.
- Keep `baseUrl` in `app/sitemap.ts` as the canonical site URL.
