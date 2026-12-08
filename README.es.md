<div align="center">

<img src="public/favicon.svg" alt="Logotipo de Curriculum Vitae" width="80" />

# Curriculum Vitae

**Aplicación web bilingüe (EN/ES) de currículum en React y TypeScript con exportación a PDF ATS.**

![Versión 1.0.0](https://img.shields.io/badge/version-1.0.0-0062eb) ![Licencia MIT](https://img.shields.io/badge/license-MIT-0062eb) ![React 19](https://img.shields.io/badge/React-19-0284c7) ![TypeScript 5.7](https://img.shields.io/badge/TypeScript-5.7-0062eb) ![Vite 6](https://img.shields.io/badge/Vite-6-0284c7) ![Node.js 20+](https://img.shields.io/badge/Node.js-20%2B-0f172a)

[English](README.md) · [Español](README.es.md)

</div>

`curriculumvitae` es una aplicación web de página única (SPA) bilingüe (inglés y español) de currículum vitae y portafolio construida con React 19, TypeScript, Vite, Tailwind CSS y `@react-pdf/renderer`. Resuelve el problema de mantener sincronizados un currículum web interactivo y un PDF descargable compatible con sistemas ATS al alimentar ambas salidas desde un único módulo tipado de datos ([`src/data/cvData.ts`](src/data/cvData.ts)).

## Contenido

- [Arquitectura y stack tecnológico](#arquitectura-y-stack-tecnológico)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Prerrequisitos y configuración](#prerrequisitos-y-configuración)
- [Desarrollo local](#desarrollo-local)
- [Flujos clave](#flujos-clave)
- [Pruebas y despliegue](#pruebas-y-despliegue)
- [Contribuciones y soporte](#contribuciones-y-soporte)
- [Licencia](#licencia)

## Arquitectura y stack tecnológico

Todo el contenido del currículum y las etiquetas de la interfaz residen en [`src/data/cvData.ts`](src/data/cvData.ts), tipados mediante las interfaces de [`src/types/cv.ts`](src/types/cv.ts). [`LanguageProvider`](src/context/LanguageContext.tsx) detecta el idioma del navegador del visitante (persistiendo la preferencia en `localStorage` bajo `cv_language` y actualizando `document.documentElement.lang`) y suministra el idioma activo tanto a las secciones web como al generador de PDF bajo demanda.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#0062eb", "primaryTextColor": "#ffffff", "primaryBorderColor": "#0062eb", "lineColor": "#0284c7"}}}%%
flowchart LR
  Data["src/data/cvData.ts (EN y ES)"] --> Context["LanguageProvider (localStorage + idioma)"]
  Context --> Web["Secciones SPA Web (src/App.tsx)"]
  Context --> PdfBtn["PDFDownloadButton (@react-pdf/renderer)"]
  PdfBtn --> PdfDoc["ResumePDFDocument (CV_Nombre_LANG.pdf)"]
```

| Capa | Tecnología | Propósito |
| :--- | :--- | :--- |
| Framework de UI | React 19, TypeScript 5.7 | SPA basada en componentes y tipado estricto |
| Empaquetador | Vite 6 | Servidor de desarrollo local y build de producción (`dist/`) |
| Estilos e íconos | Tailwind CSS 3.4, `lucide-react` | Diseño responsivo, paleta de marca personalizada e íconos |
| Exportación PDF | `@react-pdf/renderer` 4.3 | Generación de PDF compatible con ATS en el cliente |
| Pruebas | Vitest 4, jsdom, React Testing Library | Pruebas unitarias y de componentes |
| Hosting y contenedor | Firebase Hosting, Docker (`node:22-alpine`, `nginx:alpine`) | Entrega estática SPA con caché inmutable de assets |

> [!NOTE]
> Esta aplicación se ejecuta completamente en el cliente. No cuenta con servidor backend, base de datos ni variables `.env` en tiempo de ejecución.

## Estructura del proyecto

```text
curriculumvitae/
├── .github/workflows/deploy.yml     # CI con pruebas, build y despliegue a Firebase Hosting en main
├── public/                          # Assets estáticos (favicon.svg, profile.jpg)
├── src/
│   ├── App.tsx                      # Composición raíz de la página
│   ├── main.tsx                     # Punto de entrada de React DOM
│   ├── index.css                    # Directivas de Tailwind y estilos base
│   ├── components/
│   │   ├── layout/                  # Navbar (con selector de idioma) y Footer
│   │   ├── pdf/                     # PDFDownloadButton y ResumePDFDocument
│   │   ├── sections/                # Hero, Summary, Skills, Experience, Education, Certifications, Contact
│   │   └── ui/                      # Componentes compartidos Badge, Card, Icons y SectionHeader
│   ├── context/LanguageContext.tsx  # Detección de idioma, persistencia y proveedor de contexto
│   ├── data/cvData.ts               # Contenido bilingüe del currículum y etiquetas de UI
│   ├── test/setup.ts                # Mocks de jsdom y matchers del DOM para Vitest
│   └── types/cv.ts                  # Interfaces TypeScript para datos y etiquetas del CV
├── Dockerfile                       # Imagen multietapa con Node 22 para build y Nginx en producción
├── docker-compose.yml               # Servicio de contenedor local mapeado al puerto 8080
├── firebase.json                    # Reglas de reescritura y cabeceras de caché en Firebase Hosting
├── nginx.conf                       # Configuración Nginx con gzip, fallback SPA y cabeceras de seguridad
├── package.json                     # Dependencias y scripts de npm
└── tailwind.config.js               # Paleta de colores brand, accent y navy
```

## Prerrequisitos y configuración

| Requisito | Versión / Detalles | Cuándo se necesita |
| :--- | :--- | :--- |
| Node.js y npm | Node.js 20+ (CI usa Node.js 20; Docker usa `node:22-alpine`) | Desarrollo local, pruebas y compilación |
| Docker y Docker Compose | Motor con CLI `docker compose` | Vista previa local opcional en contenedor |
| Firebase CLI / Autenticación | Ejecutado mediante `npx firebase-tools` | Despliegues manuales a Firebase Hosting |

### Secretos de CI/CD

La aplicación en el navegador no lee variables de entorno. Los despliegues automatizados en [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) utilizan el siguiente secreto de GitHub Actions para el proyecto de Firebase `curriculum-88377` (configurado en [`.firebaserc`](.firebaserc)):

| Secreto | Requerido | Propósito |
| :--- | :--- | :--- |
| `FIREBASE_SERVICE_ACCOUNT_CURRICULUM_88377` | Sí (o respaldo) | JSON de cuenta de servicio principal para Firebase Hosting |
| `FIREBASE_SERVICE_ACCOUNT` | Respaldo | JSON de cuenta de servicio alternativa si el secreto específico no está definido |

## Desarrollo local

Instala las dependencias fijadas e inicia el servidor de desarrollo de Vite:

```bash
npm ci
npm run dev
```

### Scripts disponibles

Todos los comandos siguientes están definidos en [`package.json`](package.json):

| Comando | Script subyacente | Descripción |
| :--- | :--- | :--- |
| `npm run dev` | `vite` | Inicia el servidor de desarrollo local de Vite con HMR |
| `npm run build` | `tsc -b && vite build` | Ejecuta la verificación de tipos de TypeScript y genera `dist/` |
| `npm run preview` | `vite preview` | Sirve localmente la compilación de producción en `dist/` |
| `npm test` | `vitest run` | Ejecuta la suite completa de pruebas de Vitest una vez |
| `npm run deploy` | `npm run build && npx firebase-tools deploy --only hosting` | Compila y despliega `dist/` a Firebase Hosting |

### Ejecución con Docker

Compila y sirve el paquete de producción a través de Nginx (configurado en [`Dockerfile`](Dockerfile), [`docker-compose.yml`](docker-compose.yml) y [`nginx.conf`](nginx.conf)) en `http://localhost:8080`:

```bash
docker compose up --build
```

## Flujos clave

### Actualización del contenido del currículum

1. Edita conjuntamente las entradas en inglés (`en`) y español (`es`) en [`src/data/cvData.ts`](src/data/cvData.ts) para mantener ambos idiomas sincronizados.
2. Reemplaza `public/profile.jpg` si necesitas actualizar la fotografía de perfil.
3. Verifica la página web renderizada (`npm run dev`), descarga el PDF generado en ambos idiomas (`CV_<Name>_EN.pdf` y `CV_<Name>_ES.pdf`) y ejecuta la suite de pruebas.

> [!TIP]
> El enlace de navegación de Certificaciones aparece automáticamente en [`Navbar.tsx`](src/components/layout/Navbar.tsx) siempre que `data.certifications` contenga al menos una entrada.

### Resolución y persistencia del idioma

[`LanguageContext.tsx`](src/context/LanguageContext.tsx) determina el idioma activo en este orden:

1. Preferencia guardada en `localStorage` bajo la clave `cv_language` (`es` o `en`).
2. Primer prefijo de idioma coincidente en `navigator.languages` o `navigator.language`.
3. Idioma predeterminado `en`.

### Generación de PDF en el cliente

Al pulsar el botón de descarga en [`PDFDownloadButton.tsx`](src/components/pdf/PDFDownloadButton.tsx), se renderiza [`ResumePDFDocument.tsx`](src/components/pdf/ResumePDFDocument.tsx) bajo demanda en el navegador con `@react-pdf/renderer`, generando un PDF compatible con ATS llamado `CV_<Name>_<LANG>.pdf` en el idioma seleccionado.

## Pruebas y despliegue

### Ejecución de pruebas

Ejecuta la suite completa de Vitest una vez:

```bash
npm test
```

Ejecuta un archivo de pruebas específico:

```bash
npm test -- src/components/layout/Navbar.test.tsx
```

Las pruebas se ubican junto al código que verifican:

- [`src/data/cvData.test.ts`](src/data/cvData.test.ts) — consistencia de datos bilingües y campos obligatorios
- [`src/context/contexts.test.tsx`](src/context/contexts.test.tsx) — detección de idioma del navegador y cambio de idioma
- [`src/components/layout/Navbar.test.tsx`](src/components/layout/Navbar.test.tsx) — navegación, menú móvil y selector de idioma
- [`src/components/sections/sections.test.tsx`](src/components/sections/sections.test.tsx) — renderizado de secciones e interacciones de contacto
- [`src/components/pdf/ResumePDFDocument.test.ts`](src/components/pdf/ResumePDFDocument.test.ts) — lógica de generación del documento PDF

### Compilación de producción y despliegue

Verifica la compilación de TypeScript y la generación del paquete antes de desplegar:

```bash
npm test && npm run build
```

- **CI/CD automatizado**: Un push a `main` ejecuta [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), que corre `npm ci`, `npm test`, `npm run build` y despliega `dist/` al canal `live` del proyecto de Firebase `curriculum-88377` según [`firebase.json`](firebase.json).
- **Despliegue manual**: Ejecuta `npm run deploy` tras autenticarte en Firebase CLI.

## Contribuciones y soporte

Mantenido por **Ronald Daniel Acuña Arias** ([@ronald32acunadev](https://github.com/ronald32acunadev)).

- **Incidencias y consultas**: Abre un issue en el [rastreador de issues de GitHub](https://github.com/ronald32acunadev/curriculumvitae/issues) o escribe a `ronald32acunadev@gmail.com`.
- **Pull requests**: Las contribuciones y mejoras son bienvenidas. Sigue Conventional Commits, mantén sincronizadas las entradas en inglés y español en [`src/data/cvData.ts`](src/data/cvData.ts) y verifica que `npm test` y `npm run build` pasen antes de abrir un pull request.

## Licencia

Licencia MIT — Copyright (c) 2026 Ronald Daniel Acuña Arias. Consulta [`LICENSE`](LICENSE) para más detalles.
