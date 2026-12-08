<div align="center">

<img src="public/favicon.svg" alt="Curriculum Vitae logo" width="80" />

# Curriculum Vitae

**Bilingual (EN/ES) React and TypeScript résumé web app with client-side ATS PDF export.**

![Version 1.0.0](https://img.shields.io/badge/version-1.0.0-0062eb) ![License MIT](https://img.shields.io/badge/license-MIT-0062eb) ![React 19](https://img.shields.io/badge/React-19-0284c7) ![TypeScript 5.7](https://img.shields.io/badge/TypeScript-5.7-0062eb) ![Vite 6](https://img.shields.io/badge/Vite-6-0284c7) ![Node.js 20+](https://img.shields.io/badge/Node.js-20%2B-0f172a)

[English](README.md) · [Español](README.es.md)

</div>

`curriculumvitae` is a client-side bilingual (English and Spanish) résumé and portfolio single-page application built with React 19, TypeScript, Vite, Tailwind CSS, and `@react-pdf/renderer`. It solves the problem of keeping an interactive web résumé and a downloadable ATS-friendly PDF synchronized by driving both outputs from one typed data module ([`src/data/cvData.ts`](src/data/cvData.ts)).

## Contents

- [Architecture and Tech Stack](#architecture-and-tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites and Configuration](#prerequisites-and-configuration)
- [Local Development](#local-development)
- [Key Workflows](#key-workflows)
- [Testing and Deployment](#testing-and-deployment)
- [Contributing and Support](#contributing-and-support)
- [License](#license)

## Architecture and Tech Stack

All résumé copy and UI labels live in [`src/data/cvData.ts`](src/data/cvData.ts), constrained by the interfaces in [`src/types/cv.ts`](src/types/cv.ts). [`LanguageProvider`](src/context/LanguageContext.tsx) detects the visitor's browser language (persisting overrides in `localStorage` under `cv_language` and updating `document.documentElement.lang`) and feeds the active locale to both the web page sections and the on-demand PDF renderer.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#0062eb", "primaryTextColor": "#ffffff", "primaryBorderColor": "#0062eb", "lineColor": "#0284c7"}}}%%
flowchart LR
  Data["src/data/cvData.ts (EN & ES)"] --> Context["LanguageProvider (localStorage + locale)"]
  Context --> Web["Web SPA Sections (src/App.tsx)"]
  Context --> PdfBtn["PDFDownloadButton (@react-pdf/renderer)"]
  PdfBtn --> PdfDoc["ResumePDFDocument (CV_Name_LANG.pdf)"]
```

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| UI Framework | React 19, TypeScript 5.7 | Component-based SPA and strict typing |
| Bundler | Vite 6 | Local dev server and production bundling (`dist/`) |
| Styling & Icons | Tailwind CSS 3.4, `lucide-react` | Responsive layout, custom brand palette, and icons |
| PDF Export | `@react-pdf/renderer` 4.3 | Client-side ATS-compatible PDF generation |
| Testing | Vitest 4, jsdom, React Testing Library | Unit and component tests |
| Hosting & Container | Firebase Hosting, Docker (`node:22-alpine`, `nginx:alpine`) | Static SPA delivery with immutable asset caching |

> [!NOTE]
> This application is strictly client-side. There is no backend server, database, or runtime `.env` requirement.

## Project Structure

```text
curriculumvitae/
├── .github/workflows/deploy.yml     # CI test, build, and Firebase Hosting deploy on main
├── public/                          # Static assets (favicon.svg, profile.jpg)
├── src/
│   ├── App.tsx                      # Root page composition
│   ├── main.tsx                     # React DOM entrypoint
│   ├── index.css                    # Tailwind directives and base styles
│   ├── components/
│   │   ├── layout/                  # Navbar (with language switcher) and Footer
│   │   ├── pdf/                     # PDFDownloadButton and ResumePDFDocument
│   │   ├── sections/                # Hero, Summary, Skills, Experience, Education, Certifications, Contact
│   │   └── ui/                      # Shared Badge, Card, Icons, and SectionHeader
│   ├── context/LanguageContext.tsx  # Language detection, persistence, and provider
│   ├── data/cvData.ts               # Bilingual résumé content and UI labels
│   ├── test/setup.ts                # Vitest jsdom mocks and DOM matchers
│   └── types/cv.ts                  # TypeScript interfaces for CV data and labels
├── Dockerfile                       # Multi-stage Node 22 build + Nginx runtime image
├── docker-compose.yml               # Local container service mapped to port 8080
├── firebase.json                    # Firebase Hosting rewrite and cache headers
├── nginx.conf                       # Nginx gzip, SPA fallback, and security headers
├── package.json                     # Dependencies and npm scripts
└── tailwind.config.js               # Brand, accent, and navy color palette
```

## Prerequisites and Configuration

| Requirement | Version / Details | When Needed |
| :--- | :--- | :--- |
| Node.js & npm | Node.js 20+ (CI uses Node.js 20; Docker uses `node:22-alpine`) | Local development, tests, and builds |
| Docker & Docker Compose | Engine with `docker compose` CLI | Optional local containerized preview |
| Firebase CLI / Auth | Executed via `npx firebase-tools` | Manual Firebase Hosting deploys |

### CI/CD Secrets

No runtime environment variables are read by the browser app. Automated deployments in [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) expect the following GitHub Actions secret for Firebase project `curriculum-88377` (configured in [`.firebaserc`](.firebaserc)):

| Secret | Required | Purpose |
| :--- | :--- | :--- |
| `FIREBASE_SERVICE_ACCOUNT_CURRICULUM_88377` | Yes (or fallback below) | Primary Firebase Hosting service account JSON |
| `FIREBASE_SERVICE_ACCOUNT` | Fallback | Fallback service account JSON if the project-specific secret is unset |

## Local Development

Install the locked dependencies and start the Vite development server:

```bash
npm ci
npm run dev
```

### Available Scripts

All commands below are defined in [`package.json`](package.json):

| Command | Underlying Script | Description |
| :--- | :--- | :--- |
| `npm run dev` | `vite` | Start the local Vite development server with HMR |
| `npm run build` | `tsc -b && vite build` | Run TypeScript type-checking and build `dist/` |
| `npm run preview` | `vite preview` | Serve the production build in `dist/` locally |
| `npm test` | `vitest run` | Run the full Vitest test suite once |
| `npm run deploy` | `npm run build && npx firebase-tools deploy --only hosting` | Build and deploy `dist/` to Firebase Hosting |

### Running with Docker

Build and serve the production bundle through Nginx (configured in [`Dockerfile`](Dockerfile), [`docker-compose.yml`](docker-compose.yml), and [`nginx.conf`](nginx.conf)) on `http://localhost:8080`:

```bash
docker compose up --build
```

## Key Workflows

### Updating Résumé Content

1. Edit the English (`en`) and Spanish (`es`) entries together in [`src/data/cvData.ts`](src/data/cvData.ts) so both languages stay in sync.
2. Replace `public/profile.jpg` if you need to update the profile photo.
3. Verify the rendered web page (`npm run dev`), download the generated PDF in both languages (`CV_<Name>_EN.pdf` and `CV_<Name>_ES.pdf`), and run the test suite.

> [!TIP]
> The Certifications navigation link appears automatically in [`Navbar.tsx`](src/components/layout/Navbar.tsx) whenever `data.certifications` contains at least one entry.

### Language Resolution and Persistence

[`LanguageContext.tsx`](src/context/LanguageContext.tsx) resolves the active language in this order:

1. Saved preference in `localStorage` under `cv_language` (`es` or `en`).
2. First matching language prefix in `navigator.languages` or `navigator.language`.
3. Default fallback to `en`.

### Client-Side PDF Generation

Clicking the download button in [`PDFDownloadButton.tsx`](src/components/pdf/PDFDownloadButton.tsx) renders [`ResumePDFDocument.tsx`](src/components/pdf/ResumePDFDocument.tsx) on demand in the browser using `@react-pdf/renderer`, producing an ATS-friendly PDF named `CV_<Name>_<LANG>.pdf` in the currently selected language.

## Testing and Deployment

### Running Tests

Run the full Vitest suite once:

```bash
npm test
```

Run a single focused test file:

```bash
npm test -- src/components/layout/Navbar.test.tsx
```

Test suites live alongside the code they cover:

- [`src/data/cvData.test.ts`](src/data/cvData.test.ts) — bilingual data consistency and required fields
- [`src/context/contexts.test.tsx`](src/context/contexts.test.tsx) — browser locale detection and language toggling
- [`src/components/layout/Navbar.test.tsx`](src/components/layout/Navbar.test.tsx) — navigation, mobile drawer, and language switcher
- [`src/components/sections/sections.test.tsx`](src/components/sections/sections.test.tsx) — page section rendering and contact interactions
- [`src/components/pdf/ResumePDFDocument.test.ts`](src/components/pdf/ResumePDFDocument.test.ts) — PDF document generation logic

### Production Build and Deployment

Verify TypeScript compilation and bundle generation before deploying:

```bash
npm test && npm run build
```

- **Automated CI/CD**: Pushing to `main` triggers [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which runs `npm ci`, `npm test`, `npm run build`, and deploys `dist/` to the `live` channel of Firebase project `curriculum-88377` using [`firebase.json`](firebase.json).
- **Manual deploy**: Run `npm run deploy` after authenticating with Firebase CLI.

## Contributing and Support

Maintained by **Ronald Daniel Acuña Arias** ([@ronald32acunadev](https://github.com/ronald32acunadev)).

- **Issues and questions**: Open an issue in the [GitHub issue tracker](https://github.com/ronald32acunadev/curriculumvitae/issues) or reach out via `ronald32acunadev@gmail.com`.
- **Pull requests**: Contributions and improvements are welcome. Follow Conventional Commits, keep English and Spanish entries in [`src/data/cvData.ts`](src/data/cvData.ts) synchronized, and verify that both `npm test` and `npm run build` pass before opening a pull request.

## License

MIT License — Copyright (c) 2026 Ronald Daniel Acuña Arias. See [`LICENSE`](LICENSE) for full details.
