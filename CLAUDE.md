# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## What this is

Arcade Vault: a platform to play games online and compete for the highest score. Next.js 16.4 (App Router) + React 19.3 + Tailwind 4 + TypeScript (strict). UI text, comments, docs and commit messages are in **Spanish**.

## Commands

```bash
npm run dev      # next dev (also re-writes the block in AGENTS.md; see that file)
npm run build
npm run start
npm run lint     # eslint (flat config: next core-web-vitals + typescript)
```

There is no test suite. Check changes by running `npm run dev` and opening the page.

## Next.js setup to know before writing code

- This Next.js version differs from training data: read the matching guide in `node_modules/next/dist/docs/` (`01-app/`, `03-architecture/`, …) before using any Next.js API.
- `next.config.ts` enables `cacheComponents`, `partialPrefetching` and `experimental.agentFeedback`, so caching/prerendering rules follow the Cache Components model (check the docs for `"use cache"` and dynamic APIs before fetching data in components).
- Tailwind is loaded through a Turbopack rule (`@tailwindcss/turbopack` on `*.css`), not PostCSS. `app/globals.css` starts with `@import "tailwindcss"` and maps CSS variables with `@theme inline`.
- Path alias `@/*` → project root.
- Layout props use the generated global types (`LayoutProps<"/">`, `PageProps<...>`).

## State of the code

`app/` is still the create-next-app starter (Geist fonts, placeholder `page.tsx`, `lang="en"`). The real UI has not been ported yet.

### Design reference: `templates/`

`templates/Arcade Vault.html` is a standalone prototype (React 18 UMD + Babel standalone, no build) and is the visual and functional spec for the app. Open it directly in a browser to see it. Pieces that span files:

- `data.jsx`: mock data shared via `window` globals: `GAMES` (id, title, short/long description, `cat`, `cover` CSS class, neon `color`, `best`, `plays`), `CATS` (category filter), `seededScores(seed)` (deterministic fake leaderboard).
- `app.jsx`: client-side router. A `route` object (`{ name, id? }`) serialized into `location.hash`. Routes: `biblioteca` (library) → `detalle` (game detail) → `player`; `auth`; `salon` (hall of fame). The session lives in `localStorage.av_user`; saved scores are appended to `localStorage.av_scores`.
- One screen per file: `biblioteca.jsx`, `detalle.jsx`, `reproductor.jsx` (player HUD with score/lives/level, pause/end, name entry and save on game over; the game itself is simulated), `auth.jsx`, `salon.jsx`, `nav.jsx` (top nav plus mobile drawer).
- `styles.css`: the whole theme. CSS variables in `:root` (`--bg*`, `--ink*`, `--cyan`, `--magenta`, `--yellow`, `--green`, `--gold/silver/bronze` for podium ranks, `--pixel` = Press Start 2P, `--mono` = JetBrains Mono), neon text classes (`.neon-*`), `.btn` variants, per-game cover classes (`.cover-*`), and the CRT/grid/scanline background (`.av-bg`, `.av-noise`).

When porting, map each prototype route to an App Router route, turn the `window` globals into typed modules, and carry the theme variables into `globals.css` / `@theme` rather than keeping the starter's Geist fonts and colors.

`references/` exists but is empty.

## Workflow

The project follows spec-driven development with the `/spec` and `/spec-impl` skills from `Klerith/fernando-skills` (`npx skills@latest add Klerith/fernando-skills`): write a spec first, then implement it.
