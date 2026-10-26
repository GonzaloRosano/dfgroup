<div align="center">

# Dark Feather Group

Website of Dark Feather Group, a creative collective and digital studio.

![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=three.js&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-F69220?style=flat-square&logo=pnpm&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)

[Live site](https://dfgroup-one.vercel.app) | English | [Español](README.es.md)

</div>

![Screenshot](https://raw.githubusercontent.com/GonzaloRosano/dfgroup/master/docs/screenshot.webp)

---

## About

Public website of **Dark Feather Group** (also Dark Feather / DF Group), a creative collective and digital studio covering design, development, art and production.

The site helps a visitor understand who the group is, judge the quality of its work and start a conversation or collaboration.

## Features

- Single-page home with five sections: hero, group, product lines, craft and contact.
- Four product lines: DF Hosting, DF Series, DF Atelier and DF Voices.
- Bilingual: Spanish (`/es/`) and English (`/en/`). The root `/` redirects to `/es/`.
- WebGL point cloud background (Three.js) that morphs between shapes, loaded as a React island.
- Reveal-on-scroll animations and a scroll progress bar. Reveals are skipped when the user prefers reduced motion.
- Privacy page (`/es/privacidad`, `/en/privacidad`).
- Contact by email, with no forms.

## Stack

| Area | Technology |
| --- | --- |
| Framework | Astro 5 |
| UI islands | React 19 |
| 3D / WebGL | Three.js |
| Language | TypeScript |
| Package manager | pnpm |

The build is intentionally unminified (readable HTML, JS and CSS, sourcemaps enabled). See `astro.config.mjs`.

## Development

Requires Node.js and pnpm.

```bash
pnpm install
pnpm dev        # dev server at http://localhost:4321
pnpm build      # production build
pnpm preview    # preview the production build
```

## Structure

```
src/
├─ components/    # Header, footer, scroll progress, WebGL background and home sections
├─ data/          # Product line definitions
├─ i18n/          # es/en translations
├─ layouts/       # Base layout
├─ lib/           # SVG-to-dots helpers for the WebGL background
├─ pages/         # Routes: / (redirect), /[locale]/, /[locale]/privacidad
└─ styles/        # Global styles
```

## Deploy

Published at [dfgroup-one.vercel.app](https://dfgroup-one.vercel.app).

## License

[MIT](LICENSE) - Gonzalo Rosano.
