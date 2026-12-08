<div align="center">

<img src="docs/banner.png" alt="Dark Feather Group" width="100%">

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
