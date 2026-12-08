# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-page bilingual (Spanish/English) curriculum vitae built with React 19, TypeScript, Vite 6, and Tailwind CSS 3. It also generates a downloadable PDF resume in the browser with `@react-pdf/renderer`. Deployed to Firebase Hosting (project `curriculum-88377`).

## Commands

```bash
npm run dev        # Vite dev server
npm run build      # tsc -b (type check) + vite build -> dist/
npm run preview    # serve the production build
npm test           # vitest run (jsdom, globals enabled)
npm run deploy     # build + firebase deploy --only hosting

npx vitest run src/data/cvData.test.ts     # single test file
npx vitest run -t "validates English"      # single test by name
```

There is no lint script. `npm run build` is the type check (`tsc -b`), so run it before considering a change done.

Docker alternative: `docker compose up --build` builds the app and serves `dist/` through Nginx on http://localhost:8080 (`nginx.conf`, SPA fallback).

## Architecture

- **All CV content lives in `src/data/cvData.ts`** as `cvData: BilingualCVData` (`{ es, en }`) plus `uiLabels` (`{ es, en }`) for UI strings. Components never hardcode CV text or labels. Shapes are defined in `src/types/cv.ts`.
- **Every content change must be made in both `es` and `en`.** `src/data/cvData.test.ts` checks that both datasets exist and are complete; adding a field to `CVContent` or `UILabels` means updating both languages and the types.
- **`src/context/LanguageContext.tsx`** is the single source of language state. `useLanguage()` returns `{ language, setLanguage, toggleLanguage, data, labels }`, where `data`/`labels` are already resolved for the active language. Initial language: `localStorage['cv_language']`, else browser language (`es*` → `es`, otherwise `en`). It also syncs `document.documentElement.lang`.
- **Page composition** is in `src/App.tsx`: `LanguageProvider` wraps `Navbar`, the section components in `src/components/sections/` (Hero, Summary, Skills, Experience, Education, Certifications, Contact), and `Footer`. Sections read from `useLanguage()`; reusable presentational pieces are in `src/components/ui/`.
- **PDF export** (`src/components/pdf/`): `PDFDownloadButton` renders `ResumePDFDocument` (react-pdf primitives, its own `StyleSheet`, not Tailwind) to a blob on click and downloads `CV_<Name>_<LANG>.pdf`. The PDF consumes the same `data` object as the web page, so content edits flow to both; layout/styling changes must be done separately in each.
- Tests sit next to their source (`*.test.ts(x)`); setup in `src/test/setup.ts` (jest-dom). Vitest config is inside `vite.config.ts`.

## Deployment

`.github/workflows/deploy.yml` runs on every push to `main`: `npm ci` → `npm test` → `npm run build` → Firebase Hosting deploy (live channel). A failing test or type error blocks the deploy, and pushing to `main` publishes the site.

## Other files

- `src/agents/verifyLibraries.agent.ts`: standalone Node script that prints dependencies and `npm outdated`; not part of the app bundle.
- `scripts/ask_local_llm.py`, `scripts/configure_ollama_models.sh`: local-LLM helper tooling, unrelated to the app. `ask_local_llm.py` reads `.agents/local-llm-prompt-rules.md`, which no longer exists in the repo.
- `skills/` and `docs/userstories/`: AI-agent workflow material, not application code.
