# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Kusina ni Marissa is a bilingual (Tagalog and English) recipe site. It is a fully prerendered static site built with brumate (`.brm` components) on Vite, deployed to Vercel from `dist/client`.

## Commands

Package manager is pnpm. There are no tests.

- `pnpm dev`: dev server on port 5173 (`server.ts`, Vite in middleware mode with SSR).
- `pnpm build`: client build to `dist/client`, then SSR build to `dist/server`. The brumate plugin prerenders every page to static HTML. This also validates every recipe file, so run it after adding or editing a recipe.
- `pnpm preview`: serves `dist/client` on port 4173 like a static host (`preview.ts`).
- `pnpm check`: brumate compiler check of `.brm` files.
- `pnpm typecheck`: `brumate-tsc --noEmit` (TypeScript including `.brm`).
- `pnpm lint` (oxlint), `pnpm format` / `pnpm format:check` (oxfmt).

## Architecture

- **Recipes are data, not code.** Each recipe is `src/recipes/<slug>.yml`; the file name is the URL slug. A custom Vite plugin in `vite.config.ts` parses each `.yml`, validates it against the valibot `RecipeSchema` in `src/lib/schema.ts`, and fails the build on invalid data. The schema file documents every field. `src/lib/recipes.ts` loads them all with `import.meta.glob`, sorts newest `addedOn` first, and builds the search index used by the home page.
- **`review` field.** A recipe's `review` list records open questions about the source. The plugin keeps it in dev and strips it from production builds, so it is visible only under `pnpm dev`.
- **Localized text.** Any text field is either a plain string or `{ tl, en }`. `text()` in `src/lib/i18n.ts` picks the reader's language and falls back to the other. UI strings live in the `en`/`tl` message objects in the same file.
- **Language routing.** Tagalog is the default at `/`; English pages mirror it under `/en/`. Routes in `src/routes/` exist twice (`recipe/[slug].brm` and `en/recipe/[slug].brm`), each a thin wrapper that passes `lang` to the shared page component in `src/pages/`. `src/lang-script.ts` is an inline head script that redirects to the visitor's saved or browser language before paint.
- **Prerendering.** The crawl starts at `/` and `/en/` and follows links, so a recipe page is generated only if something links to it.
- **Categories** are a fixed list in `src/lib/categories.ts`; a recipe's `category` must be one of those keys.
- **Images** go in `public/photos/` and are referenced from a recipe as `image: photos/<file>`.

Use the `brumate` skill (`.claude/skills/brumate/`) before writing or editing any `.brm` file; brumate's compiler rejects code that does not follow its forms (signals, attribute syntax, no in-place mutation).

## Recipe conventions

- Bilingual: keep the original text under its language (`tl` for Tagalog or Taglish, `en` for English) and add a translation for the other. Fix punctuation and obvious typos, but keep the original wording and steps.
- Ingredients: every entry uses `amount`, `unit`, `item`, `note` as applicable. Measure words go in `unit` (abbreviated, singular in English: `tsp`, `tbsp`, `cup`, `clove`); size words stay in `item`; amounts without a number ("konti", "to taste") go in `note`. Item names are lowercase. Amounts may be fractions (`1 1/2`) or ranges (`6-8`). Quote YAML flow values that contain commas.
- Always add short lowercase `tags`.
- Record anything guessed, corrected, translated by Claude, or possibly copied from another source in `review`.
- One commit per recipe, on `main`.
