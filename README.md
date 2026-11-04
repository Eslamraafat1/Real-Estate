<div align="center">

# Aqarat — Real Estate Website

### A bilingual (EN / AR) luxury real-estate site with GSAP scroll animations

A Next.js real-estate website for a fictional Egyptian agency called "Aqarat". It has a cinematic hero carousel, property listings with filters, detail pages with a mortgage calculator, and light/dark themes.

[![Next.js](https://img.shields.io/badge/Next.js-16.3-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19.2-149ECA?logo=react&logoColor=white)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![GSAP](https://img.shields.io/badge/GSAP-3.15-88CE02?logo=greensock&logoColor=black)](https://gsap.com)
[![Framer Motion](https://img.shields.io/badge/Framer_Motion-13-0055FF?logo=framer&logoColor=white)](https://motion.dev)
[![CSS Modules](https://img.shields.io/badge/CSS_Modules-styling-1572B6?logo=css3&logoColor=white)](https://github.com/css-modules/css-modules)
<br>
[![Deployed on Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?logo=vercel&logoColor=white)](https://real-estate-nu-mocha.vercel.app)

**[Live demo](https://real-estate-nu-mocha.vercel.app)** ·
**[Newer version: Atlas Estates](https://github.com/Eslamraafat1/New-Real-Estate)** ·
**[Portfolio](https://new-portfolio-ashy-xi.vercel.app/)** ·
**[LinkedIn](https://www.linkedin.com/in/eslamraafat-dev/)** ·
**[Email](mailto:eslamraafat736@gmail.com)**

<br>

<img src="docs/screenshots/desktop.jpg" alt="Aqarat home page on desktop: full-screen hero carousel with thumbnails and the navbar" width="100%">

</div>

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/mobile.jpg" alt="Aqarat home hero at a 390px mobile width"></td>
    <td width="67%"><img src="docs/screenshots/desktop-properties.jpg" alt="Properties page header: Explore Our Properties"></td>
  </tr>
  <tr>
    <td align="center"><sub>Mobile width (390px)</sub></td>
    <td align="center"><sub>Properties page</sub></td>
  </tr>
</table>

> **There is a newer version.** I rebuilt this idea as **Atlas Estates** ([repo](https://github.com/Eslamraafat1/New-Real-Estate) · [live](https://new-real-estate-jade.vercel.app)). It adds 3D scenes and a fuller bilingual setup. This repo stays up as the earlier version.

---

## Contents

- [Overview](#overview)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Pages](#pages)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Deployment](#deployment)
- [Author](#author)

## Overview

This is a **personal project**: a concept website for a made-up agency, "Aqarat" (Arabic for "real estate"). All listings, agents, statistics, testimonials and company history are **sample data** for the demo. The images come from Unsplash.

I built it to practise:

- the **Next.js App Router**, with dynamic routes (`/properties/[id]`) and a route handler (`/api/properties`),
- **GSAP ScrollTrigger** timelines (parallax, pinned horizontal scroll, staggered reveals) alongside **Framer Motion**,
- an English/Arabic UI from a single codebase,
- light/dark theming with CSS custom properties and **CSS Modules**.

## Features

### Browsing properties

- **6 sample listings**, each with a gallery, price, type, city, status, area, rooms, parking, year built, amenities and an agent card.
- **Filters** on the Properties page: type, city, status and minimum bedrooms. The grid re-animates every time the filters change.
- **Property detail page** with:
  - an image gallery,
  - a specs grid,
  - a features list,
  - a **mortgage calculator** (down-payment and loan-term sliders that compute a monthly payment),
  - agent contact buttons.

### Home page

- A full-screen **hero carousel** with thumbnails, arrows and a progress indicator.
- Animated statistics counters.
- A horizontal-scrolling category strip.
- Extra sections:
  - a property **bento grid**,
  - a **location explorer**,
  - a **luxury marquee**,
  - a **before/after slider** in the virtual-tour section.

### Site-wide

- **Loading screen** on first visit.
- **EN / AR language toggle.** Every UI string has an English and an Arabic version through a small `t(en, ar)` helper in a React context.
- **Light/dark theme toggle**, saved in `localStorage`.
- **Back-to-top** button.
- About page with a company timeline, values and team.
- Contact page with a contact form, an FAQ accordion and a newsletter form. The forms are UI only and are not connected to a backend.

### API route

`GET /api/properties` returns the sample listings as JSON. It accepts the filters `type`, `city`, `status`, `minPrice`, `maxPrice`, `bedrooms`, `featured` and `id`. The pages currently import the data directly, so the route is there as a ready-made endpoint.

## Tech stack

| Layer | Tools |
| --- | --- |
| Framework | Next.js 16.3 (App Router) |
| UI library | React 19.2 (with the React Compiler Babel plugin installed) |
| Language | TypeScript 5 |
| Styling | CSS Modules, CSS custom properties for theming |
| Animation | GSAP 3.15 (ScrollTrigger), Framer Motion 13 |
| Icons | lucide-react |
| Images | `next/image` with Unsplash as a remote pattern |
| Hosting | Vercel |

## Pages

| Route | Page |
| --- | --- |
| `/` | Home: hero carousel, stats, categories, bento grid, location explorer, marquee, virtual tour |
| `/properties` | All listings with filters |
| `/properties/[id]` | Property details and mortgage calculator |
| `/about` | Company story, timeline, values, team |
| `/contact` | Contact form, FAQ, newsletter |
| `/api/properties` | JSON endpoint with query filters |

## Project structure

```text
src/
├── app/
│   ├── layout.tsx              # metadata, language provider, loader, navbar, footer
│   ├── page.tsx                # home
│   ├── properties/             # listings + [id] detail page
│   ├── about/  contact/
│   └── api/properties/route.ts # filterable JSON endpoint
├── components/
│   ├── HeroCarousel/  LoadingScreen/  Navbar/  Footer/  ThemeToggle/  BackToTop/
│   └── HomeSections/           # bento, location explorer, marquee, virtual tour
├── context/LanguageContext.tsx # EN/AR state and t(en, ar) helper
├── data/properties.ts          # sample listings, team, testimonials, FAQs
└── types/property.ts
```

## Getting started

**Requirements:** Node.js 20.9 or newer (required by Next.js 16) and npm.

```bash
git clone https://github.com/Eslamraafat1/Real-Estate.git
cd Real-Estate
npm install
npm run dev        # http://localhost:3000
```

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Deployment

Deployed on **Vercel**: [real-estate-nu-mocha.vercel.app](https://real-estate-nu-mocha.vercel.app).

## Author

**Eslam Raafat** — Front-End Developer (React · Next.js · TypeScript)

- **Portfolio:** [new-portfolio-ashy-xi.vercel.app](https://new-portfolio-ashy-xi.vercel.app/)
- **LinkedIn:** [linkedin.com/in/eslamraafat-dev](https://www.linkedin.com/in/eslamraafat-dev/)
- **GitHub:** [@Eslamraafat1](https://github.com/Eslamraafat1)
- **Email:** [eslamraafat736@gmail.com](mailto:eslamraafat736@gmail.com)
