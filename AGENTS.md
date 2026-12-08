# Repository Guidelines

This repository contains a bilingual React and TypeScript résumé site with a downloadable PDF. For content changes, start with the shared résumé data and verify both the page and the PDF.

## Project Structure & Module Organization

- `src/main.tsx` boots the app; `src/App.tsx` assembles the page.
- `src/components/` separates page sections (`sections/`), navigation and footer (`layout/`), shared UI (`ui/`), and PDF rendering and download (`pdf/`).
- `src/data/cvData.ts` holds English and Spanish résumé content and UI labels. `src/context/LanguageContext.tsx` exposes the selected language, and `src/types/cv.ts` defines the data types.
- `public/` holds static assets, including the favicon and profile photo.

## Build, Test, and Development Commands

- `npm ci` installs the locked dependencies; the GitHub Actions workflow uses Node.js 20.
- `npm run dev` starts the Vite development server.
- `npm test` runs the Vitest suite once.
- `npm run build` runs the TypeScript build check and bundles the site into `dist/`.
- `npm run preview` serves an existing production build locally.

## Coding Style & Naming Conventions

Follow nearby TypeScript and TSX: two-space indentation, single quotes, and semicolons. Use PascalCase for React components and their files (for example, `Navbar.tsx`), and camelCase for functions and variables. Reuse existing Tailwind utilities and shared UI components. Keep corresponding English and Spanish entries in sync.

## Testing Guidelines

Place `*.test.ts` or `*.test.tsx` files alongside the code they cover. Vitest uses jsdom and loads shared mocks and DOM matchers from `src/test/setup.ts`. Use React Testing Library for component behavior. Run a focused test with `npm test -- src/components/layout/Navbar.test.tsx`, then run the full suite and build before opening a PR for app changes. No coverage threshold is configured.

## Commit & Pull Request Guidelines

Use Conventional Commits, as in recent history: `docs: ...` or `refactor: ...`. In PRs, describe the change, link the related issue if one exists, and report the checks you ran. Include screenshots for visible changes or a PDF sample for export layout changes. The workflow deploys to Firebase Hosting after tests and build pass on pushes to `main`.
