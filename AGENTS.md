# Repository Guidelines

## Project Structure & Module Organization
- `src/pages/`: Route files (e.g., `index.astro`, `music.astro`, `blog/[...slug].astro`).
- `src/layouts/`: Shared layouts (`BaseLayout.astro`, `PostLayout.astro`).
- `src/components/`: Reusable UI (e.g., `Navbar.astro`).
- `src/content/`: Content collections and blog posts under `src/content/blog/`.
- `public/`: Static assets served at `/` (images, icons).
- `scripts/`: Utility scripts (e.g., `new-post.mjs`).

## Build, Test, and Development Commands
- `npm install`: Install dependencies.
- `npm run dev`: Start Astro dev server with HMR at `localhost`.
- `npm run build`: Production build to `dist/`.
- `npm run preview`: Serve the production build locally.
- `npm run new:post`: Scaffold a new blog post with frontmatter in `src/content/blog/`.

## Coding Style & Naming Conventions
- Indentation: 2 spaces; keep lines concise.
- Filenames: pages/components/layouts use `PascalCase.astro`; content uses `kebab-case.md` (e.g., `my-new-post.md`).
- Frontmatter: follow `src/content/config.ts` (Zod schema). Prefer `pubDatetime` or `publishDate`; include `tags`, `draft`, `featured`, `cover` when relevant.
- TypeScript/ESM: configured via `tsconfig.json` and `package.json` (`type: module`). No linter; use Prettier-style formatting.

## Testing Guidelines
- No automated tests configured. Validate by:
  - Running `npm run dev` and checking routes: `/`, `/music`, `/movies-tv`, `/celebrity`, `/top-10`, and blog pages.
  - Ensuring frontmatter matches `src/content/config.ts`.
  - Running `npm run build` and confirming no warnings/errors.

## Commit & Pull Request Guidelines
- Commits: clear, imperative messages (e.g., `feat: add Top-10 page layout`, `fix: correct blog slug routing`). Group related changes.
- PRs: include a short description, screenshots for UI changes, and verification steps (routes to visit). Reference related issues.

## Security & Configuration Tips
- Do not commit secrets. This is a static Astro site.
- Update `astro.config.mjs` (`site`, integrations) when deploying.
- Place static assets under `public/` (e.g., `/assets/...`).
- When adding content fields, update `src/content/config.ts` to keep the Zod schema in sync.

