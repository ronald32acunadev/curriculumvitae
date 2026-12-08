<div align="center">

<img src="public/favicon.svg" alt="curriculumvitae logo: white letter R on a blue rounded square" width="96" />

# curriculumvitae

*Bilingual (EN/ES) interactive Curriculum Vitae web app with single-source ATS-friendly PDF generation.*

[![Version 1.0.0](https://img.shields.io/badge/version-1.0.0-0062eb)](package.json)
[![License MIT](https://img.shields.io/badge/license-MIT-0062eb)](LICENSE)
[![React 19](https://img.shields.io/badge/React-19-0062eb)](package.json)
[![TypeScript 5.7](https://img.shields.io/badge/TypeScript-5.7-0062eb)](package.json)
[![Vite 6](https://img.shields.io/badge/Vite-6-0062eb)](package.json)
[![CI GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-0062eb)](.github/workflows/deploy.yml)

</div>

`curriculumvitae` is a client-side React and TypeScript single-page application that presents a professional resume and portfolio in English and Spanish while generating a matching ATS-friendly PDF directly in the browser. Both the interactive web sections and the downloadable PDF read from a single typed TypeScript data module, eliminating formatting drift between online and printable resume versions.

## Contents

- [Architecture and Tech Stack](#architecture-and-tech-stack)
- [Prerequisites and Environment](#prerequisites-and-environment)
- [Local Development](#local-development)
- [Key Workflows and Customization](#key-workflows-and-customization)
- [Testing and Deployment](#testing-and-deployment)
- [Troubleshooting](#troubleshooting)
- [Contributing and Support](#contributing-and-support)
- [License](#license)

## Architecture and Tech Stack

All profile data, localized UI labels, and PDF content share the schema defined in [src/types/cv.ts](src/types/cv.ts) and the bilingual dataset in [src/data/cvData.ts](src/data/cvData.ts). [src/context/LanguageContext.tsx](src/context/LanguageContext.tsx) resolves the active language from `localStorage` (`cv_language`) or the browser locale (`navigator.languages`, defaulting to `en`), synchronizes `document.documentElement.lang`, and supplies the active language slice to both the page sections and the PDF renderer.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#0062eb", "primaryTextColor": "#ffffff", "primaryBorderColor": "#0062eb", "lineColor": "#0284c7"}}}%%
flowchart LR
  Data["cvData.ts (en / es)"] --> Context["LanguageContext"]
  Locale["localStorage / Browser Locale"] --> Context
  Context --> Web["Web Sections (App.tsx)"]
  Context --> Button["PDFDownloadButton"]
  Button --> PDF["ResumePDFDocument (@react-pdf/renderer)"]
  PDF --> File["CV_Name_LANG.pdf"]
```

### Stack

| Layer | Technology | Source |
| :--- | :--- | :--- |
| UI Framework | React 19, TypeScript 5.7 | [package.json](package.json) |
| Build & Dev Server | Vite 6 (`@vitejs/plugin-react`) | [vite.config.ts](vite.config.ts) |
| Styling | Tailwind CSS 3.4, PostCSS, Autoprefixer, `lucide-react` | [tailwind.config.js](tailwind.config.js) |
| Client-Side PDF | `@react-pdf/renderer` 4.3 | [src/components/pdf/ResumePDFDocument.tsx](src/components/pdf/ResumePDFDocument.tsx) |
| Testing | Vitest 4, Testing Library, `jsdom` | [vite.config.ts](vite.config.ts) |
| Hosting & Container | Firebase Hosting, Nginx (Alpine), Docker | [firebase.json](firebase.json), [Dockerfile](Dockerfile) |

### Project Structure

```text
curriculumvitae/
├── .github/workflows/deploy.yml       # CI test, build, and Firebase Hosting deploy on main
├── public/
│   ├── favicon.svg                    # App favicon
│   └── profile.jpg                    # Profile photo rendered in Navbar and HeroSection
├── src/
│   ├── App.tsx                        # Main single-page layout composition
│   ├── main.tsx                       # React DOM entrypoint
│   ├── index.css                      # Tailwind directives and base styles
│   ├── context/LanguageContext.tsx    # Locale detection, toggle, and localStorage sync
│   ├── data/cvData.ts                 # Single source of truth for EN/ES CV data and UI labels
│   ├── types/cv.ts                    # TypeScript interfaces for CVContent and UILabels
│   ├── components/
│   │   ├── layout/                    # Navbar and Footer
│   │   ├── pdf/                       # PDFDownloadButton and ResumePDFDocument
│   │   ├── sections/                  # Hero, Summary, Skills, Experience, Education, Certifications, Contact
│   │   └── ui/                        # Reusable Badge, Card, Icons, and SectionHeader
│   └── test/setup.ts                  # Vitest setup
├── Dockerfile                         # Multi-stage Node 22 build + Nginx runtime
├── docker-compose.yml                 # Local container service mapped to port 8080
├── firebase.json                      # Firebase Hosting SPA rewrites and asset caching
├── nginx.conf                         # Gzip, SPA fallback, caching, and security headers
└── package.json                       # Scripts and dependency manifest
```

## Prerequisites and Environment

- **Node.js**: Node.js 20+ and npm (GitHub Actions runs on Node 20 in [.github/workflows/deploy.yml](.github/workflows/deploy.yml); the Docker builder stage uses `node:22-alpine` in [Dockerfile](Dockerfile)).
- **Docker** *(optional)*: Required only if you want to build and serve the production container locally via [docker-compose.yml](docker-compose.yml).

> [!NOTE]
> The application is strictly client-side and reads no runtime environment variables (`import.meta.env` / `process.env`). Secrets are required only for automated Firebase Hosting deployments in GitHub Actions.

### CI/CD Secrets

| Variable | Required | Used By | Purpose |
| :--- | :--- | :--- | :--- |
| `FIREBASE_SERVICE_ACCOUNT_CURRICULUM_88377` | Yes (or fallback below) | [.github/workflows/deploy.yml](.github/workflows/deploy.yml) | Firebase service account JSON for deploying to project `curriculum-88377` |
| `FIREBASE_SERVICE_ACCOUNT` | Fallback | [.github/workflows/deploy.yml](.github/workflows/deploy.yml) | Fallback Firebase service account secret if the project-scoped secret is unset |
| `GITHUB_TOKEN` | Provided by GitHub Actions | [.github/workflows/deploy.yml](.github/workflows/deploy.yml) | Passed to `FirebaseExtended/action-hosting-deploy@v0` |

## Local Development

Clone the repository, install locked dependencies, and start the Vite development server:

```bash
git clone https://github.com/ronald32acunadev/curriculumvitae.git
cd curriculumvitae
npm ci
npm run dev
```

### Available Scripts

| Command | Underlying Script | Purpose |
| :--- | :--- | :--- |
| `npm run dev` | `vite` | Start the local Vite development server with HMR |
| `npm run build` | `tsc -b && vite build` | Run TypeScript project checks and output the production bundle to `dist/` |
| `npm run preview` | `vite preview` | Preview the production `dist/` build locally |
| `npm test` | `vitest run` | Run the Vitest unit and component test suite once |
| `npm run deploy` | `npm run build && npx firebase-tools deploy --only hosting` | Build and deploy `dist/` to Firebase Hosting |

## Key Workflows and Customization

- **Updating CV content**: Edit `cvData` (`en` and `es` branches) and `uiLabels` in [src/data/cvData.ts](src/data/cvData.ts). Both the web layout and the generated PDF update automatically from the same structure.
- **Replacing visual assets**: Replace [public/profile.jpg](public/profile.jpg) for the avatar rendered in `Navbar` and `HeroSection`, or [public/favicon.svg](public/favicon.svg) for the browser icon.
- **Conditional sections**: [src/components/sections/CertificationsSection.tsx](src/components/sections/CertificationsSection.tsx) and its navigation link in [src/components/layout/Navbar.tsx](src/components/layout/Navbar.tsx) render only when `data.certifications` contains at least one entry.
- **Bilingual PDF export**: Clicking the download action in `Navbar` or `HeroSection` renders [src/components/pdf/ResumePDFDocument.tsx](src/components/pdf/ResumePDFDocument.tsx) in the active language via `@react-pdf/renderer` and downloads `CV_<Sanitized_Name>_<LANG>.pdf`.
- **Theme palette**: Custom `brand`, `accent`, and `navy` color scales live in [tailwind.config.js](tailwind.config.js).

> [!TIP]
> After editing [src/data/cvData.ts](src/data/cvData.ts), run `npm test` to verify bilingual data integrity and `npm run build` to catch TypeScript schema mismatches before deploying.

## Testing and Deployment

### Running Tests

The repository includes Vitest and Testing Library suites covering data integrity ([src/data/cvData.test.ts](src/data/cvData.test.ts)), language context ([src/context/contexts.test.tsx](src/context/contexts.test.tsx)), navigation ([src/components/layout/Navbar.test.tsx](src/components/layout/Navbar.test.tsx)), page sections ([src/components/sections/sections.test.tsx](src/components/sections/sections.test.tsx)), and PDF rendering ([src/components/pdf/ResumePDFDocument.test.ts](src/components/pdf/ResumePDFDocument.test.ts)).

```bash
npm test
npm run build
```

### Docker (Nginx)

Build and serve the production bundle locally with Nginx on port `8080`:

```bash
docker compose up --build
```

The container serves the SPA at `http://localhost:8080` using [nginx.conf](nginx.conf) (gzip compression, SPA route fallback, 1-year static asset caching, and security headers).

### Firebase Hosting

- **Automated CI/CD**: Pushing to `main` triggers [.github/workflows/deploy.yml](.github/workflows/deploy.yml), which runs `npm ci`, `npm test`, `npm run build`, and deploys `dist/` to Firebase Hosting (`curriculum-88377`, `live` channel).
- **Manual deploy**: After authenticating with Firebase CLI for the default project in [.firebaserc](.firebaserc), run:

```bash
npm run deploy
```

## Troubleshooting

- **Language resets or stays stuck on a previous selection**: `LanguageContext` persists the active language under the `cv_language` key in browser `localStorage`. Clear `localStorage.removeItem('cv_language')` to revert to automatic browser-locale detection (`navigator.languages`).
- **PDF download fails in the browser**: Ensure pop-ups or automatic downloads are allowed for the site; [src/components/pdf/PDFDownloadButton.tsx](src/components/pdf/PDFDownloadButton.tsx) generates a Blob URL client-side and triggers a synthetic `<a download>` click.
- **Type errors after editing CV data**: `npm run build` executes `tsc -b` before Vite bundling. Check that both `en` and `es` objects in [src/data/cvData.ts](src/data/cvData.ts) satisfy `CVContent` in [src/types/cv.ts](src/types/cv.ts).

## Contributing and Support

Maintained by **Ronald Daniel Acuña Arias** ([@ronald32acunadev](https://github.com/ronald32acunadev)).

- **Bug reports & questions**: Open an issue on the [GitHub issue tracker](https://github.com/ronald32acunadev/curriculumvitae/issues).
- **Pull requests**: Fork the repository, create a feature branch, and make sure both `npm test` and `npm run build` pass before opening a pull request.

## License

MIT License © 2026 Ronald Daniel Acuña Arias. See [LICENSE](LICENSE) for full terms.
