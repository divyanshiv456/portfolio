# Divyanshi Verma — Interactive Personal Portfolio

Built with **Next.js (App Router, TypeScript)**, **SCSS Modules**, **GSAP + ScrollTrigger**, **Anime.js**, **Three.js + custom GLSL shaders**, and **Lenis** smooth scrolling.

## Key Features
- **Theme**: *The Human Behind the Machine* — *"A mind in motion. A world of possibilities."*
- **5 Narrative Chapters**:
  1. `CH.01 // THE AWAKENING` — SSR-fast hero with custom GLSL neural core & Three.js particle field.
  2. `CH.02 // THE HUMAN BEHIND THE CODE` — Curated portrait gallery switcher, bio, interests, and strengths.
  3. `CH.03 // THE CREATION LAB` — 7 project showcases with domain filters and full case study modal.
  4. `CH.04 // THE EVOLUTION` — Scroll-driven timeline & interactive Technology Constellation map.
  5. `CH.05 // BEYOND THE SCREEN` — Internship availability, social links, and `/api/contact` form.
- **No Logo**: Clean minimal navigation without any brand logo or monogram.
- **AI / LLM & SEO Ready**:
  - `/llms.txt` and `/llms-full.txt` (plus `/profile.md`) served as structured `text/markdown`
  - JSON-LD (`Person`, `ProfilePage`, `CreativeWork`), `sitemap.xml`, and `robots.txt`

## Quick Customization
- **Email & Resume**: Update `links.email`, `links.displayEmail`, and `links.resume` in `src/data/profile.ts` (place your resume PDF in `public/resume.pdf` and set `resume: '/resume.pdf'`).
- **Projects & GitHub Links**: Update individual `githubUrl` / `liveUrl` fields in `src/data/projects.ts`.

## Local Development
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000).
# portfolio
