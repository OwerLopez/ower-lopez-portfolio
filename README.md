<div align="center">

<img src=".github/assets/banner.svg" alt="Ower Lopez — portafolio de ingeniería" width="100%">

![Next.js](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?logo=tailwindcss&logoColor=white)
![Playwright](https://img.shields.io/badge/E2E-Playwright-2EAD33?logo=playwright&logoColor=white)

</div>

Portafolio personal bilingüe (español / inglés) enfocado en **backend, ingeniería de datos e IA**. Usa el App Router de Next.js 15 con rutas por idioma, contenido tipado, SEO técnico completo y pruebas end-to-end.

## Características

- **i18n por ruta:** `/es` y `/en`, con middleware que redirige `/` según el idioma. Los diccionarios `es.ts` y `en.ts` están tipados con la interfaz `PortfolioContent`, así TypeScript detecta si a un idioma le falta una clave.
- **SEO técnico:** `sitemap.ts`, `robots.ts`, `manifest.ts`, imágenes Open Graph generadas por ruta y datos estructurados JSON-LD.
- **Animación cuidada:** Framer Motion (reveal, contadores, botones magnéticos) y scroll suave con Lenis, diseñados para evitar *layout shift* y errores de hidratación.
- **Pruebas E2E:** Playwright en `web/tests/e2e`.

## Estructura

```
web/
├── src/
│   ├── app/[locale]/      # layout, página, OG image y 404 por idioma
│   ├── components/
│   │   ├── animations/    # Reveal, Counter, GridBackground, …
│   │   ├── layout/        # Navbar, Footer, LocaleSwitcher, SmoothScroll
│   │   ├── sections/      # Hero, About, Experience, Expertise, Work, Contact
│   │   └── ui/            # ProjectCard, TechTag, …
│   ├── content/           # diccionarios es / en
│   └── types/             # contrato PortfolioContent
├── public/assets/         # fotografía e imágenes de proyectos
└── tests/e2e/             # Playwright
```

## Ejecutar en local

```bash
cd web
npm install
npm run dev          # http://localhost:3000
npm run typecheck    # tsc --noEmit
npm run test:e2e     # Playwright
npm run build
```

Más detalle de arquitectura en [`web/README.md`](web/README.md).
