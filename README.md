# Peak News Daily — Astro Site

A fast, content-focused entertainment blog built with Astro. Use this guide to run the project, publish posts, and deploy safely.

## Quickstart
- Prereqs: Node 18+ and npm.
- Install: `npm install`
- Develop: `npm run dev` (opens on `http://localhost:4321`)
- Build: `npm run build` (outputs to `dist/`)
- Preview build: `npm run preview`

## Posting Steps
- Scaffold via script: `npm run new:post` and follow prompts. The post is created under `src/content/blog/` with required frontmatter.
- Or add manually: create `src/content/blog/my-new-post.md` using:
  ```md
  ---
  title: "My New Post"
  description: "Short summary for cards and SEO"
  pubDatetime: 2025-01-01T09:00:00Z
  tags: [music, review]
  draft: false
  featured: false
  cover: "/assets/covers/my-new-post.jpg"
  ---
  ```
- Follow content schema in `src/content/config.ts`. Prefer `pubDatetime` or `publishDate`. Keep filenames kebab-case (e.g., `my-new-post.md`).

## Routes
- Core pages: `/`, `/music`, `/movies-tv`, `/celebrity`, `/top-10`
- Blog: `/blog/[...slug]` (e.g., `/blog/my-new-post`)
- Static assets: served from `public/` (e.g., `/assets/...`).

## Deploy Notes
- Configure site URL: set `site` in `astro.config.mjs` (e.g., `https://peaknewsdaily.com`). This ensures correct canonical URLs, sitemaps, and RSS.
- Build: `npm run build` generates `dist/`.
- Vercel/Netlify: deploy the repo, set build command `npm run build`, output dir `dist/`.
- GitHub Pages: build locally or in CI, publish `dist/` (e.g., via Actions). If hosted under a subpath, set `base` and `site` accordingly in `astro.config.mjs`.
- Secrets: not required; this is a static site. Keep tokens out of the repo.

## Project Notes
- Source: `src/pages/`, layouts in `src/layouts/`, components in `src/components/`.
- Content: Markdown lives in `src/content/blog/`.
- Formatting: 2-space indent; `PascalCase.astro` for pages/components/layouts; blog files use `kebab-case.md`.

