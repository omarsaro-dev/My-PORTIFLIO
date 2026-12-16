# Omar Saro: Personal Portfolio

An animated single-page portfolio built with Next.js, GSAP and Three.js.

![Next.js](https://img.shields.io/badge/Next.js_16-000000?logo=nextdotjs) ![React](https://img.shields.io/badge/React_19-20232A?logo=react) ![GSAP](https://img.shields.io/badge/GSAP-88CE02?logo=greensock&logoColor=black) ![Three.js](https://img.shields.io/badge/Three.js-000000?logo=threedotjs)

## Features
Scroll-driven sections, hero intro, custom cursor, magnetic elements, 3D scene and generated social images.

## Architecture
Static content in `src/lib/site.ts` feeds the section and motion components. There is no database.

## Tech stack
Next.js 16, React 19, TypeScript, Tailwind CSS 4, GSAP, Three.js.

## Project structure
```text
my-app/
  src/app/                 layout, page, social images
  src/components/sections/ page sections
  src/components/motion/   animations
  public/assets/           images
```

## Getting started
The app lives in **`my-app/`**, not the repository root.
```bash
cd my-app
npm install
npm run dev
```
No environment variables are required.

## Scripts and deployment
`npm run dev`, `build`, `start`, `lint`. No automated tests. On Vercel, set **Root Directory** to `my-app`.

## Known limitations
- The contact page is not built yet

## Author
**Omar Saro**, AI automation and full-stack developer, Egypt. [GitHub](https://github.com/omarsaro-dev)
